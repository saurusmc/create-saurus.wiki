- Install Certbot

      $ sudo apt install certbot

- Generate SSL certificates (preferably using DNS challenge)

      $ sudo certbot certonly --manual --preferred-challenges dns

- Try HTTPS with `test/https.ts` (modify port and certificates location before)

      $ deno run --allow-net test/https.ts

- You can now modify your `start.ts` with the certificates location

    ```typescript
    const saurus = new Saurus({
      port: 8443,
      certFile: "/etc/letsencrypt/live/sunship.tk/fullchain.pem",
      keyFile: "/etc/letsencrypt/live/sunship.tk/privkey.pem",
    })
    ```