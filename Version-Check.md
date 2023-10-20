## Getting Started

So what is the verChk protocol? Let's have a look:

1. Install ILSpy from the following link:
- https://apps.microsoft.com/store/detail/ilspy/9MXFBKFVSQ13?hl=en-nz&gl=nz&rtc=1

2. Open the MQ -> game -> MQ_Data -> Managed folder as shown below.

3. Press control + A to select all games in the folder

4. Open ILSpy, delete everything in the "Assemblies" panel and drag the new assemblies into the application.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/83c3801b-dad3-4425-89a3-b4d784f2b168)

So, what are the functions of these assemblies? Let's have a rundown of the most important:
- For the game logic; Assembly-CSharp
- For the chat code; Crisp.AutoSuggest
- To handle incoming/outgoing game protocols; A2mCore
- For actually sending/receiving the packets to/from the server for A2mCore to handle (i.e. handing the socket connection); SmartFoxClient
- For specialised protocols like portals; Thrift

## Looking into what makes a protocol

If we look into ILSpy, we can see that this protocol, at least for "system" protocols, is sent through SmartFox. We can verify this by looking up "verChk" and switching the mode to "constant" (a string). Feel free to double-click this, and you'll exactly what goes into "building" this protocol:

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/e89af295-58d3-47f1-939e-d20caeede889)

As we want to respond to this 'verChk' protocol, which we can extrapolate is (likely) related to *checking the version of the game* (based on the majVersion etc variables in the code sending the protocol), what is the client looking to be returned by us to continue executing the game code? (i.e., so it isn't stuck on the loading screen). Well... let's look into look into the code!

First, how would the client process the protocol? Using the information we know about the assemblies, let's think about how these might work together to handle incoming data:
1. SmartFoxClient receives the protocol from the server and processes it, finding the name and type of the protocol
2. A2mCore is then handed the processed response, formatting incoming data specifically to that protocol's requirements
3. Assembly-CSharp finally handles this formatted data, which it runs the game logic for.

As I previously mentioned, this is a **system** protocol. We can see this, as the message (msg) type (t) is set to system (sys). A lot of reverse engineering is guessing what these variables might mean. In this context, these variable names make sense.

Typically, protocols in this XML format are system protocols.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/8ddf1c39-77c1-48f5-84fe-1e599abd46ff)

We can guess that SmartFox has something to do with handling this protocol. A couple of ways to find this mystery method to handle verChk's response can be found below:
- We could look through all the methods in SmartFox's assembly to find the method we might be after.
- In the search-mode "method", look for something in SmartFox relating to "XML" and "receive".
- A smarter way of doing this is to search for "msg t" in search mode "constant" (which are the arguments in the sent protocol), which the client might also look for as part of incoming protocols.

TLDR; There are countless ways to problem-solve your way to these methods! Doing so, we land on the method below:

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/69df060f-cf3b-49e0-ac69-6b30dd70525f)

From this, we can glean the following information:
- It first loads up the XML
- It gets the type of the protocol (sys for system, xt for external - we'll talk about this one later)
- It handles the message according to the type of protocol it is

If we look at the class, we can see a few other related methods. A protocol can either be in the format of:
- XML, likely if it's a system protocol, surrounded by '<' and '>'.
- JSON (unlikely), surrounded by '{' and '}'.
- STR, with each argument split by '%'.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/c2c11f9e-44e3-40da-9638-3e79c67df36b)

For example, if we click on MSG_STR in the above screenshot, we can see this information listed at the top of the class.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/47a1e153-866e-4f2c-b6ad-71b42e4afef8)

We can see where these are used by right-clicking, pressing "Analyse", and opening the "Used by" tab. Alternatively, we can also find where XML Received is called by, using the same method.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/432e80fa-05d2-4afc-8636-99c3ac4d62ac)

## Message Handlers

So, what are these messageHandlers? Let's click on it and take a look.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/eb1e2b18-bf51-4755-bbb4-ef375e4ce59c)

As it seems to be a table/list, there must be some code that adds to this list. By right-clicking and pressing "Analyse", we can see, as this is a variable, it is both read and assigned. Assigning the list is unlikely to have any interesting information, as it's simply where the variable is created. What looks more interesting, is the 'AddMessageHandler' method.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/f2e260bb-42b8-4d90-9cd8-538629f1841f)

If we open this up, we can see it takes a key and handler and adds it to this list.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/a10d0550-f081-443a-bab9-312ab52ba065)

Such, we might need to dig a layer deeper. By pressing the right arrow on your keyboard, or clicking the '+' button to the left, let's see where this method is called.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/7bd1bba2-1533-4c77-9f6c-e64cba019564)

From here, we can see that it's used by SetupMessageHandlers. This looks more like it! Taking a peek into the method, we can tell two "message handlers" are added - sysHandler (system, sys) and extHandler (external, xt).

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/2e3d1cf9-5bf4-4d13-8c74-a2d46e01310d)

From the above image, we can see these are both of type IMessageHandler. If we look into this interface, we can find it has that initial HandleMessage method from XMLReceived!

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/d2b1d914-f273-46d9-8863-2466591176a8)

Let's take a look at the HandleMessage from SysHandler. Here, we can see all the incoming system protocols. These are the most fundamental protocols for the game and are all in this one location. Often, the client will be expecting the same type of protocol to the server that it expects back. Taking a look at the list, what is the most likely protocol it wants received? 

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/d110de68-508f-4fa4-b4b5-93f311690046)

## The ApiOK Protocol

We can guess that, if it's running a version check where - if you've noticed - it contains a version 'v' of 154, it might be checking if the API version matches the game's.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/2cd0b784-7b4f-4908-b4a8-6b6aca3f30e0)

This makes sense, given the error message of ApiKO (KO, being the inverse of OK)

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/8261afea-5fd0-420a-be9e-e02dca4c8381)

Note, Nothing is done with the xml parameter in this method.

If we follow DispatchEvent (if we inspect/analyze runInQueueMode it's always false) to _DispatchEvent and search for that "OnConnection", we meet the following code.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/8f02b512-f635-40c1-a58e-76c3470bbc08)

We can further see if we analyze onConnection, it takes us to a delegate. Delegates are used to call code from other assemblies. 

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/4b28704d-49fa-4b3b-90f6-18df86ca5ed0)

Investigating OnConnectionDelegate, we can see it calls code in A2M core. Given what we know about the assembly, this makes sense.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/a492e3cd-e000-48c1-80ed-d29d97c85674)

If we were to follow this all the way down, it would take us to the next protocol that's sent. We'll see this once we program this response for 'verChk'!

## Programming verChk

Before we start, I want to preface the information mentioned above as something you'll get used to over time. It is this process of reverse engineering that we'll use to understand this project. Simply, we are: searching for related methods/variables, analyzing them, and following their code down to find what we want. Understanding the specific variables/functions is key, but the basic implementation of this problem-solving will help you get to where you want to go.

Now, onto the programming!

To create a response to a protocol, we attach it to a class. Where the class goes depends on which type of protocol it is. For system protocols, this is the "Protocols.System" project, in the "[xml] System" folder.

Right-click this folder -> Add -> New Item -> Class

The class' name follows a specific template, to ensure consistency. This can be seen as follows:

[protocolName] SentProtocolMethod

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/0fe2bafd-8664-4781-ae1b-c704fa60137b)

For instance, based on the verChk's method, we'd call it:

[verChk] HandleSocketConnection

We then format the class as follows to clean it up. We:

1. Change the class' name to what we set SentProtocolMethod to
2. Set the class to public
3. Remove unnecessary imports

As such, it goes from this:

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/907d1e8e-523d-4823-b2f6-fd1c97d90eb3)

To this:

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/5283b90f-8ba5-497c-aece-3de601632f63)

Much cleaner! Now we can write our protocol.

If this is a system protocol, we need to extend the class by SystemProtocol.
If this is an external protocol (xt), we extend it by ExternalProtocol.

In doing so, we see the class is now underlined in red. If we hover over it, we see it's missing some important methods I've written that are part of the class - similar to the HandleMessage method we saw earlier.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/c233c9ad-a362-459e-8a02-f2f07783ab03)

We can press the lightbulb icon and "Implement abstract class" to add what's missing.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/7d759a11-95c1-497b-9636-1be2d4cb3f38)

Here, we need to set the ProtocolName - "verChk" - and in Run, we can write the code replying to the protocol.

What we know we need to reply with, from our analysis of ApiOK/KO:
- We need to check the version given to us through the protocol
- Then send a system XML with apiOK/KO based on whether the client's version matches the server's

One way we could do this is to always reply with "apiOK", if we know we're only going to use the same version of the client. As XMLs are always used for SYS protocols, using the SendXML method (part of the BaseProtocol class that SysProtocol extends - if you control + click on the class in Visual Studio, you can follow it down to this method.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/b84628f1-1ba7-40bf-94c3-24318c851093)

Note: We saw above that the 'xml' passed into ApiOK isn't used anywhere, hence why 'message' is empty.

Let's run the game and see what happens next!

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/904fcedd-cc19-43d6-9d4c-2a857c1923ae)

Here we can see: 
- the incoming verChk protocol
- the outgoing apiOk protocol we just wrote
- a new protocol called rndK, also of type 'system'

As you might notice, this is new! Next, we'll look into how to implement this protocol.

#### However; think - are we done with this protocol?

No! We're given the version that we don't check, and it will never fail the version check as a result.

If we check how this is implemented on the 'main' branch, we see the following:

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/d00a6f5d-b85e-4676-ba3c-b85e0ea4d168)

What does this do?
- Gets the version from the xmlDoc. XmlDocument is a class as part of the internal C# library. I won't explain how the node query is written, as there are plenty of resources online. For example, https://zetcode.com/csharp/xmldocument/
- Sends the XML, with the protocol type as apiOK if version equals SmartFoxClient.GetVersion().Replace(..), else; apiKO

Any class you need can be injected into your protocol by:
- Setting the variable to public
- Adding 'getters' and 'setters' ( {get;set;} )

* Note, The class has to first be added to the "service provider". I recommend looking into dependency injection if you want to learn more. For example, https://discordnet.dev/guides/dependency_injection/basics.html, https://discordnet.dev/guides/dependency_injection/injection.html and https://github.com/FeroxFoxxo/MQReawakened/wiki/Dependency-Injection.

This class is injected in Server.Reawakened -> Reawakened.cs in the AddServices method.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/b1bfa71f-77c3-4142-b3ec-2392ce32fd19)

* The Server.Reawakened class is where the majority of the server's game logic is stored.

Why are we using GetVersion from the class?

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/863e61b0-2616-4483-9482-506a5cc9c67d)

If we see where the majVersion etc. variables from verChk's HandleSocketConnection are used, it's also found in GetVersion().

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/c518de47-1a46-4aa0-b328-f16b1b544a97)
![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/e3cd72c5-c0ee-4b7d-841a-c97b0a6ee8a7)

As these are very similar, if we remove the '.'s, the value of GetVersion will be the same as HandleSocketConnection. By checking against this, we can ensure that the SmartFoxClient and other dependencies of our server matches that of the game that's trying to connect.

Hopefully, that makes sense! Let's move on to the next protocol c:
