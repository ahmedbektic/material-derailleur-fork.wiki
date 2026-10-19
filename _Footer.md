sudo rm -rf /etc/cni/net.d/*
sudo kubeadm reset -f
sudo kubeadm join 10.60.63.1:6443 --token c6defr.znumca5hp508zm57 --discovery-token-ca-cert-hash sha256:0b54fa516bad51f8de14b4300b69f020212682576ecc601d357879afe3009143