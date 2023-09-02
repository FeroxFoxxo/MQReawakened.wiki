So what is the verChk protocol? Let's have a look:

1. Install ILSpy from the following link:
- https://apps.microsoft.com/store/detail/ilspy/9MXFBKFVSQ13?hl=en-nz&gl=nz&rtc=1

2. Open the MQ -> game -> MQ_Data -> Managed folder as shown below.

3. Press control + A to select all games in the folder

4. Open ILSpy, delete everything in the "Assemblies" panel and drag the new assemblies into the application.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/83c3801b-dad3-4425-89a3-b4d784f2b168)

So, what are these assemblies? Let's have a rundown of the most important:
- For the game; Assembly-CSharp
- For the chat; Crisp.AutoSuggest
- To handle incoming/outgoing game protocols; A2mCore
- For actually sending/receiving the packets containing the protocols for A2mCore to handle; SmartFoxClient
- For specialised protocols like portals; Thrift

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
- It handles the message according to the type of protocol it is.

If we look at the class, we can see a few other related methods. A protocol can either be in the format of:
- XML, likely if it's a system protocol, surrounded by '<' and '>'.
- JSON (unlikely), surrounded by '{' and '}'.
- STR, with each argument split by '%'.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/c2c11f9e-44e3-40da-9638-3e79c67df36b)

For example, if we click on MSG_STR in the above screenshot, we can see this information listed at the top of the class.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/47a1e153-866e-4f2c-b6ad-71b42e4afef8)

We can see where these are used by right-clicking, pressing "Analyse", and opening the "Used by" tab. Alternatively, we can also find where XML Received is called by, using the same method.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/432e80fa-05d2-4afc-8636-99c3ac4d62ac)

So, what are these messageHandlers? Let's click on it and take a look.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/eb1e2b18-bf51-4755-bbb4-ef375e4ce59c)

As it seems to be a table/list, 
