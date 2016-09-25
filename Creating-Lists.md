To create a new list document, use the `new list` command (see [Command Mode](https://github.com/calculist/calculist/wiki/Command-Mode) for how to use commands). You must specify a title, and optionally a handle. 

```
new list "My New List"
```

The above command will create a new list with the title "My New List" and the handle "mynewlist". You can specify a different handle by passing it as the second argument.

```
new list "My New List", "myhandle"
```

After you execute the command, you will be redirected to the new list at `app.calculist.io/myusername/myhandle`.