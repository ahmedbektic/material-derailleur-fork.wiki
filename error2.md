workernode3@oss04:~$ sudo rm -rf /etc/cni/net.d/*
workernode3@oss04:~$ sudo kubeadm reset -f
[preflight] Running pre-flight checks
W1019 14:30:58.594621  390185 removeetcdmember.go:106] [reset] No kubeadm config, using etcd pod spec to get data directory
[reset] Deleted contents of the etcd data directory: /var/lib/etcd
[reset] Stopping the kubelet service
[reset] Unmounting mounted directories in "/var/lib/kubelet"
W1019 14:31:48.628791  390185 cleanupnode.go:105] [reset] Failed to remove containers: [failed to stop running pod 58444f454901dc0578b9dd680123e1b3c97e6ed46a82b388f96c8ef13b1b5ee7: rpc error: code = DeadlineExceeded desc = stream terminated by RST_STREAM with error code: CANCEL, failed to stop running pod 453cecda59c5ab5878bd69eee4316bb17f7cac889738522d75186516152602ff: rpc error: code = DeadlineExceeded desc = stream terminated by RST_STREAM with error code: CANCEL, failed to stop running pod 11c21282c2f0d486917bcdabb02b03e62854f99f67ab83656a35f6181cc4e7a4: rpc error: code = DeadlineExceeded desc = context deadline exceeded, failed to stop running pod e8ec5473f487c13b1334d2f627aeffcef68c51d582b2efc4d04d186439d9b1f1: rpc error: code = DeadlineExceeded desc = context deadline exceeded, failed to stop running pod c94924e8ac344fd4241c40d4b1d5eaee220aca440d9d99e8c0136bf10a64e577: rpc error: code = DeadlineExceeded desc = stream terminated by RST_STREAM with error code: CANCEL]
[reset] Deleting contents of directories: [/etc/kubernetes/manifests /var/lib/kubelet /etc/kubernetes/pki]
[reset] Deleting files: [/etc/kubernetes/admin.conf /etc/kubernetes/super-admin.conf /etc/kubernetes/kubelet.conf /etc/kubernetes/bootstrap-kubelet.conf /etc/kubernetes/controller-manager.conf /etc/kubernetes/scheduler.conf]

The reset process does not clean CNI configuration. To do so, you must remove /etc/cni/net.d

The reset process does not reset or clean up iptables rules or IPVS tables.
If you wish to reset iptables, you must do so manually by using the "iptables" command.

If your cluster was setup to utilize IPVS, run ipvsadm --clear (or similar)
to reset your system's IPVS tables.

The reset process does not clean your kubeconfig files and you must remove them manually.
Please, check the contents of the $HOME/.kube/config file.
workernode3@oss04:~$ udo kubeadm join 10.60.63.1:6443 --token c6defr.znumca5hp508zm57 --discovery-token-ca-cert-hash sha256:0b54fa516bad51f8de14b4300b69f020212682576ecc601d357879afe3009143
Command 'udo' not found, but can be installed with:
sudo apt install udo
workernode3@oss04:~$ sudo kubeadm join 10.60.63.1:6443 --token c6defr.znumca5hp508zm57 --discovery-token-ca-cert-hash sha256:0b54fa516bad51f8de14b4300b69f020212682576ecc601d357879afe3009143
[preflight] Running pre-flight checks
	[WARNING Swap]: swap is supported for cgroup v2 only. The kubelet must be properly configured to use swap. Please refer to https://kubernetes.io/docs/concepts/architecture/nodes/#swap-memory, or disable swap on the node
[preflight] Reading configuration from the "kubeadm-config" ConfigMap in namespace "kube-system"...
[preflight] Use 'kubeadm init phase upload-config --config your-config.yaml' to re-upload it.
[kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/config.yaml"
[kubelet-start] Writing kubelet environment file with flags to file "/var/lib/kubelet/kubeadm-flags.env"
[kubelet-start] Starting the kubelet
[kubelet-check] Waiting for a healthy kubelet at http://127.0.0.1:10248/healthz. This can take up to 4m0s
[kubelet-check] The kubelet is not healthy after 4m0.000804426s

Unfortunately, an error has occurred:
	The HTTP call equal to 'curl -sSL http://127.0.0.1:10248/healthz' returned error: Get "http://127.0.0.1:10248/healthz": context deadline exceeded


This error is likely caused by:
	- The kubelet is not running
	- The kubelet is unhealthy due to a misconfiguration of the node in some way (required cgroups disabled)

If you are on a systemd-powered system, you can try to troubleshoot the error with the following commands:
	- 'systemctl status kubelet'
	- 'journalctl -xeu kubelet'
error execution phase kubelet-start: The HTTP call equal to 'curl -sSL http://127.0.0.1:10248/healthz' returned error: Get "http://127.0.0.1:10248/healthz": context deadline exceeded

To see the stack trace of this error execute with --v=5 or higher
