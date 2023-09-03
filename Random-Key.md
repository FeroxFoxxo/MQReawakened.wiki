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

Since we know this is the only thing required of HandleRandomKey, we could test it by writing some sample code.

Think, to make the class name:
- What is the protocol name?
- What is the protocol method that sends this?

Remember to write system protocol classes in the following format: [protocolName] SentProtocolMethod

Hint: What is 'GetRandomKey'? What is 'rndK'?