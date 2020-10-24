### Curl

    $ sudo apt install curl

### Git

    $ sudo apt install git

### Deno

- Install [Deno](https://deno.land)

      $ curl -fsSL https://deno.land/x/install/install.sh | sh

- Add Deno to your PATH in `.bashrc`

      $ echo "export DENO_INSTALL=\"\$HOME/.deno\"" >> ~/.bashrc
      $ echo "export PATH=\"\$DENO_INSTALL/bin:\$PATH\"" >> ~/.bashrc