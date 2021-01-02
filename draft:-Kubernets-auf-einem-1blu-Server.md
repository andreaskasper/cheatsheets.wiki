# Kubernetes Server

Nach der Zuteilung erst einmal über PUTTY (nicht WinSCP,...) mit dem Server verbinden, um ein neues Passwort zu erstellen.

`mkdir ~/.ssh`

`touch ~/.ssh/authorized_keys`

ändere die sshd_config

#Port 22   =>    Port 24
#PubkeyAuthentication yes  =>    PubkeyAuthentication yes
#PasswordAuthentication yes   =>  PasswordAuthentication no

`service ssh restart`

Neu verbinden

sudo apt-get update && sudo apt-get install -y apt-transport-https curl
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
cat <<EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

Installiere Docker

apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common

curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -

add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/debian \
   $(lsb_release -cs) \
   stable"

docker run -d \
  -p 8000:8000 -p 9000:9000 \
  --name=portainer --restart=always \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /var/docker/portainer/data:/data \
  portainer/portainer-ce

nano /etc/systemd/system/kubelet.service.d/10-kubeadm.conf
Zeile hinzufügen
Environment="cgroup-driver=systemd/cgroup-driver=cgroupfs"