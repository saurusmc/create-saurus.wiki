You can use the Saurus object to listen for commands

There are two events: "command" and "help"

- "command" is for executing commands
- "help" is executed when you type "help <args>"

```typescript
export class MyPlugin {
  constructor(
    readonly saurus: Saurus,
  ) {
    saurus.console.on(["command"],
      this.oncommand.bind(this))

    saurus.console.on(["help"],
      this.onhelp.bind(this))
  }

  private async oncommand(command: string){
    // ...
  }

  private async onhelp(help: Help){
    // ...
  }
}
```

Commands are given "as is", you can do any parsing you want

The most basic parsing is splitting the command by spaces:
- the first element being the label
- and the others elements being the arguments

```typescript
private async oncommand(command: string){
  const [label, ...args] = command.split(" ")
  if (label !== "myplugin") return;
  console.log("Intercepted command")
}
```

Once you're done, you have to cancel the event by throwing a Cancelled object, usually with an explanation of why it has been cancelled

```typescript
private async oncommand(command: string){
  const [label, ...args] = command.split(" ")
  if (label !== "myplugin") return;
  console.log("Intercepted command")
  throw new Cancelled("MyPlugin")
}
```

With the `help` event, you can use the given Help object and fill it with explanations of your commands
- `help.map` is the help map, you can add your commands and their explanation
- `help.prefix` is the arguments given after the `help` command, so for example `help remote` gives `remote`
- `help.prefix` can be empty if no argument is given after the `help` command

For example, in the RemoteCMD plugin:

```typescript
private async onhelp(help: Help) {
  // When you type "help"
  if (!help.prefix) {
    help.map.set("remote", "Execute remote commands")
  }

  // When you type "help remote"
  if (help.prefix === "remote") {
    help.map.set("remote", "Show available servers")
    help.map.set("remote <name>", "Execute remote commands on <name>")
    help.map.set("remote <name> <command>", "Execute <command> on <name>")
  }
}
```