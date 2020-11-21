### Create a new plugin

Once you get familiarized with the `start.ts` syntax, you can develop you own plugins in the `plugins` folder.

- [Use the template](https://github.com/saurusmc/create-saurus-plugin/generate)
- Add the plugin to your server

      $ saurus plugins add <url> <name>

### Add features

Saurus uses [Mutevents](https://github.com/hazae41/mutevents) for events propagation, it allows async, typed, cancellable, and promiseable events

For detailled explanation of events, you can read the [Mutevents documentation](https://github.com/hazae41/mutevents)

- [Using console commands](https://github.com/saurusmc/create-saurus/wiki/Using-console-commands)
- [Using Players](https://github.com/saurusmc/create-saurus/wiki/Using-Players)

### Publish your plugin

Once your plugin is ready, you can publish it

- Create a new issue [here](https://github.com/saurusmc/plugins/issues) with your plugin repository
- We'll quickly verify it and approve it
- We'll clone the repository on our [plugins database](https://github.com/saurusmc-plugins)
- You can then make pull requests when you want to update it
