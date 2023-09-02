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

As we want to respond to the 'verChk' protocol, which we can extrapolate is (likely) related to *checking the version of the game*, what is the client looking to be returned by us? Well, let's look into look into the code.

How would the client process the protocol? Using the information above, let's think about how these assemblies might work together to handle any information being sent:
1. SmartFoxClient receives the protocol from the server and processes it, finding the name and type of the protocol
2. A2mCore is then handed the processed response, formatting incoming data specifically to that protocol's requirements
3. Assembly-CSharp finally handles this formatted data, which it runs the game logic for.

So, let's take a look in SmartFox now: