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
