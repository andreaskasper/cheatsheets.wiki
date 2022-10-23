* Get an authorization token
https://www.storj.io/host-a-node

*

https://docs.storj.io/node/dependencies/identity

```sh
docker run -it --rm \
--mount type=bind,source="/var/docker/storj/identity/hdfv01/",destination=/app/identity/ \
--mount type=bind,source="/var/docker/storj/data/",destination=/app/config/ \
debian

sudo apt-get update

sudo apt-get install -y curl zip

curl -L https://github.com/storj/storj/releases/latest/download/identity_linux_amd64.zip -o identity_linux_amd64.zip
unzip -o identity_linux_amd64.zip
chmod +x identity
sudo mv identity /usr/local/bin/identity

sudo identity create storagenode

cd /root/.local/share/storj/identity/storagenode/
```

```sh
identity authorize storagenode <email:characterstring>
```