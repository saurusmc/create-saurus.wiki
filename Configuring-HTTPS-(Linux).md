- Install Certbot

      $ sudo apt install certbot

- Generate SSL certificates (preferably using DNS challenge)

      $ sudo certbot certonly --manual --preferred-challenges dns

- Try HTTPS with `ssltest.ts` (modify port and certificates location before)

      $ deno run --allow-net ssltest.ts