**Beware!** This tutorial is for developers who want to develop/modify Saurus. This should not be used for regular users.

Theses steps will allow you have a local folder of Saurus where you can hack on it, commit, and push to the official repo.

### Steps 

- Add Saurus as a submodule

      $ git submodule add https://github.com/saurusmc/saurus saurus

- Redirect the `saurus/` import in your `imports.json` to your local folder

    ```json
    "saurus/": "./saurus/",
    ```

- You can now hack on Saurus!