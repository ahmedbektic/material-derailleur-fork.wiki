
'''
Good diagnostic data — a couple of things to untangle:

1. Swap probably wasn't the real blocker. stat -fc %T /sys/fs/cgroup returned cgroup2fs — oss04 is on cgroup v2, and the warning literally said "swap is supported for cgroup v2 only," meaning this combination should actually be fine. Doesn't hurt that you turned it off anyway (standard practice), but it's likely not what caused the timeout.
2. The real problem: that journalctl output is timestamped 14:46, a good 10+ minutes after the join attempt failed — meaning kubelet has been continuously crash-looping on the exact same two errors (missing bootstrap-kubelet.conf, missing kubelet-client-current.pem) ever since. The failed join left kubelet running in a half-written, broken state rather than cleanly stopping.

Clean it up and retry — same token, still fresh:
sudo kubeadm reset -f
sudo kubeadm join 10.60.63.1:6443 --token c6defr.znumca5hp508zm57 --discovery-token-ca-cert-hash sha256:0b54fa516bad51f8de14b4300b69f020212682576ecc601d357879afe3009143

If it times out again at the same kubelet-check step, that tells us something else is actually blocking kubelet from starting cleanly (not swap, not a missing-file race) — in that case, right after the failure, quickly run sudo journalctl -u kubelet --no-pager -n 15 again before it has time to loop further, so we catch the new first-failure reason rather than old crash-loop noise. Paste whatever you get either way.

'''