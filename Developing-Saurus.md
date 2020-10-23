- Add Saurus as a submodule

      $ git submodule add https://github.com/saurusmc/saurus saurus

- Redirect the `saurus/` import in your `imports.json` to your local folder

    ```json
    "saurus/": "./saurus/",
    ```

- You can now hack on Saurus!