The message command is used to "upload" messages to the server. Messages are signed with a username along with the message payload. 
The structure is as follows:

`GET /message?username=username&message=message`

I do realize that messages can be pretty easily spoofed this way, but I don't really feel inclined to fix it. Maybe you will? 

If the upload "passed", the server will send `{"result": 1}`. If the server was unable to find a user or valid active room, it will send back `{"result": 0}` and will discard the message immediately. Please note that it is intended not to respond back with the message that it was sent. This behavior will be handled by the next `GET /keepalive` call instead to ensure that the message both uploaded and wrote correctly. 

***
**IN PRODUCTION - NOT CURRENTLY AVAILABLE FOR USE**
***

It occurred to me at a song-singing event today that a user might be able to send a very long string into GlitchChat and disable, or begin execution of arbitrary code on, my server. I will, in the near future or never, modify the server so as to only accept the first 256 UTF-8 characters sent in the message payload. For compatibility, it will accept the first 320 url-compliant encoded base64 characters, decode them to plaintext, then truncate the result to expected 256 characters. 

It was then brought to my attention that this would make the work of my front-end developers more difficult, so I will also be adding and optional parameter to the message request.

`GET /message?username=username&message=message&flag=0`

Flag is an optional flag, assumed to be 0. When writing the message, flag will be added in as a 8-bit integer value stored in base16. It will do nothing and be assumed 0 and not written if not specified. This will allow for message extensions to be processed by clients, or other fancy features text stylizing. This is the best compromise between both worlds of developers, so I'll make a proper page for this in the client section when this feature joins production

**THIS IS STILL JUST A THEORETICAL FEATURE**