docker run --rm -it \
        -v /etc/letsencrypt/:/etc/letsencrypt \
        certbot/certbot certonly \
        -d jitsi01.dokville.de \
        -m cert_blogs@goo1.de