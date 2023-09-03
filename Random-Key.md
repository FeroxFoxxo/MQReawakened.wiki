## So, now what?

A new protocol has appeared! Let's break down what we know from this, based on what we've seen in verChk:

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/d986789d-c275-4248-a3fe-804945a9ac8e)

- It's a system protocol - as 't' (type) is set to 'sys'
- It's in an XML format, common to system protocols
- Its 'action', the protocol name, is 'rndK' - recall the 'version checking' protocol was 'verChk', what could 'rndK' mean?
- There is nothing between the <body> tags - unlike verChk, which had the version

So, where do we go from here?

If we open ILSpy and search for 'rndK', two results come up. Usually, searching for the protocol you've received is a good idea as it will, at least, give you added information from the function sending the data.

- Remember to set the search mode to 'Constant' - this will look for the value in any strings etc. The next common is 'Types and Members', which will look for the value in any method or class names.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/c64fbb7a-961f-44c5-9dff-c1e664fb99b4)

Here, we can see the function is called 'GetRandomKey' - indicating it may want one sent back from the server in return. If you hover over 'Send', the 'message' attribute is set to string.Empty - explaining why the body tags have nothing in them.

However; you've probably noticed there's one other method that comes up - in the 'HandleMessage' method of SysHandler!

Recall, what was the method in this class for?

- SysHandler is the IMessageHandler for system protocols
- HandleMessage is IMessageHandler's method that's called on data received

It is not uncommon to see the sent protocol from the client have the same name as what it expects in return! However; be careful:
- This is not always the case - we saw this with 'verChk' and 'apiOk/Ko'.
- The client may even want multiple protocols sent back in return, not just one.

### Where to go from here?

If we scroll down the list of system protocols, we can see what runs on 'rndK' being received.

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/2a3eae5f-4c70-4379-90e8-19f7078d1d5b)

We can see that HandleRandomKey runs on rndK, let's have a look at that method to understand what we need to send!

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/6f50e1b2-52a7-4d2d-af75-f5a0e569c88f)

### We can break this method into three parts:
- It gets the 'node' - the contents in between the tags - of 'k', which in turn is inside the 'body' tags. I.E., \<body>\<k>NODE\</k>\</body>
- It adds this 'node', a string, to a table with the ID of 'key'
- This table is then dispatched to the 'OnRandomKey' method.

Since we know this is the only thing required of HandleRandomKey, we could test it by writing some sample code. As we are the only person connecting, we can presume this key doesn't have to be unique. A good start could be to return a bunch of gibberish as the key and see what happens!

## Making the method

Think, to make the class name:
- What is the protocol name?
- What is the protocol method that sends this?

Remember to:
- Write system protocol classes in the following format: [protocolName] SentProtocolMethod
- Extend it by SystemProtocol
- Implement all the methods/variables that are auto-filled

Hint: What is 'GetRandomKey'? What is 'rndK'?

Remember when writing the method for this:
- There is no data sent, so we don't need to use the xmlDoc
- The SendXml method takes two parameters - the 'protocol name', and the 'protocol message'
- The XML consists of special characters like '<' and '>' - for whichever randomized key we write, we should avoid the use of these to prevent conflict

Note: MQR writes the 'protocol message' inside body tags already. Such, all we need to write is the XML found between the <body> tags.
- Stuck? Look at the breakdown above, particularly the format that it uses to get the 'node'.

If you run the game with the code you wrote, you should see a new protocol pop up! This is the 'login' protocol and the subject of the next tutorial!

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/f1c5a19a-8db2-4cf8-af35-494e946f529b)

If you are stuck, here's the code I wrote:

![image](https://github.com/FeroxFoxxo/MQReawakened/assets/51069105/6d687468-a22e-4cc2-8740-899a056d1a63)
