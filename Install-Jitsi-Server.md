```sh
docker run --rm -it -p 80:80 -p 443:443  \
        -v /etc/letsencrypt/:/etc/letsencrypt \
        certbot/certbot certonly \
        -d jitsi01.dokville.de \
        -m cert_blogs@goo1.de
```