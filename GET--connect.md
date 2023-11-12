This command is used to connect a user to the server. It is formatted as follows

`GET /connect?username=username`

Username is an encoded string of the username that is being requested for assignment. If a user under this name already exists, the command will fail and the server will return `{"result": 0}`. If the username is available, it will be written into the users file with the default activity code of `0` and will return `{"result": 1}`. For security reasons, usernames that are more than 32 characters will be automatically truncated.