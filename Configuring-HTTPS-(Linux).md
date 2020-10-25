- Install Certbot

      $ sudo apt install certbot

- Generate certificates

      $ sudo certbot certonly --standalone

- Follow instructions: enter your email, your domain name, say yes

```
IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/sunship.tk/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/sunship.tk/privkey.pem
```

- Try HTTPS with `test/https.ts`: modify the port and certificates location (don't forget to open the port!)

      $ deno run --allow-net test/https.ts

- You can now modify your `start.ts` with the certificates location

    ```typescript
    // Example
    const saurus = new Saurus({
      port: 8443,
      certFile: "/etc/letsencrypt/live/sunship.tk/fullchain.pem",
      keyFile: "/etc/letsencrypt/live/sunship.tk/privkey.pem",
    })
    ```