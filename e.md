```
Now oss04's new issue. Let's diagnose it directly rather than guess — the [WARNING Swap] line is the strongest lead.

I don't have SSH access to oss04 yet (never set up), so please run this there and paste the output:

swapon --show
cat /proc/sys/kernel/cgroup_v2 2>&1; stat -fc %T /sys/fs/cgroup
systemctl status kubelet --no-pager -l | head -20
sudo journalctl -u kubelet --no-pager -n 15

My leading theory: the [WARNING Swap] line means swap is currently on on oss04, and kubelet failed its health check because of it — unlike the other nodes, where swap was already off or got disabled during their fixes. Kubelet on cgroup v1 generally won't run correctly with swap enabled. If that's confirmed, the fix is:

sudo swapoff -a
sudo sed -i.bak '/swap/s/^/#/' /etc/fstab

Then retry the join:
sudo kubeadm reset -f
sudo kubeadm join 10.60.63.1:6443 --token c6defr.znumca5hp508zm57 --discovery-token-ca-cert-hash sha256:0b54fa516bad51f8de14b4300b69f020212682576ecc601d357879afe3009143

(Reset again first since the previous join attempt partially wrote kubelet state before failing — cleaner to start that part over.) Paste the diagnostic output first though, in case it's something else entirely.
```