* Get an authorization token
https://www.storj.io/host-a-node

*

https://docs.storj.io/node/dependencies/identity

```sh
docker run -it --rm \
--mount type=bind,source="/var/docker/storj/identity/",destination=/app/identity/ \
--mount type=bind,source="/var/docker/storj/data/",destination=/app/config/ \
debian
```

```sh
apt-get update && apt-get install -y curl zip
```

```sh
curl -L https://github.com/storj/storj/releases/latest/download/identity_linux_amd64.zip -o identity_linux_amd64.zip
```

```sh
unzip -o identity_linux_amd64.zip
```

```sh
chmod +x identity
```

```sh
mv identity /usr/local/bin/identity
```

```sh
identity create storagenode
```

```sh
cd /root/.local/share/storj/identity/storagenode/
```

Create a node:
https://www.storj.io/host-a-node

```sh
identity authorize storagenode <email:characterstring>
```