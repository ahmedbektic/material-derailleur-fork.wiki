workernode3@oss04:~$ swapon --show
NAME      TYPE SIZE USED PRIO
/swap.img file   8G   0B   -1
workernode3@oss04:~$ cat /proc/sys/kernel/cgroup_v2 2>&1; stat -fc %T /sys/fs/cgroup
cat: /proc/sys/kernel/cgroup_v2: No such file or directory
cgroup2fs
workernode3@oss04:~$ systemctl status kubelet --no-pager -l | head -20
● kubelet.service - kubelet: The Kubernetes Node Agent
     Loaded: loaded (/usr/lib/systemd/system/kubelet.service; enabled; preset: enabled)
    Drop-In: /usr/lib/systemd/system/kubelet.service.d
             └─10-kubeadm.conf
     Active: activating (auto-restart) (Result: exit-code) since Mon 2026-10-19 14:46:20 CDT; 4s ago
       Docs: https://kubernetes.io/docs/
    Process: 392065 ExecStart=/usr/bin/kubelet $KUBELET_KUBECONFIG_ARGS $KUBELET_CONFIG_ARGS $KUBELET_KUBEADM_ARGS $KUBELET_EXTRA_ARGS (code=exited, status=1/FAILURE)
   Main PID: 392065 (code=exited, status=1/FAILURE)
        CPU: 77ms
workernode3@oss04:~$ sudo journalctl -u kubelet --no-pager -n 15
Oct 19 14:46:20 oss04 kubelet[392065]: E1019 14:46:20.483318  392065 run.go:72] "command failed" err="failed to run Kubelet: unable to load bootstrap kubeconfig: stat /etc/kubernetes/bootstrap-kubelet.conf: no such file or directory"
Oct 19 14:46:20 oss04 systemd[1]: kubelet.service: Main process exited, code=exited, status=1/FAILURE
Oct 19 14:46:20 oss04 systemd[1]: kubelet.service: Failed with result 'exit-code'.
Oct 19 14:46:30 oss04 systemd[1]: kubelet.service: Scheduled restart job, restart counter is at 24308.
Oct 19 14:46:30 oss04 systemd[1]: Started kubelet.service - kubelet: The Kubernetes Node Agent.
Oct 19 14:46:30 oss04 kubelet[392082]: Flag --container-runtime-endpoint has been deprecated, This parameter should be set via the config file specified by the Kubelet's --config flag. See https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/ for more information.
Oct 19 14:46:30 oss04 kubelet[392082]: Flag --pod-infra-container-image has been deprecated, will be removed in 1.35. Image garbage collector will get sandbox image information from CRI.
Oct 19 14:46:30 oss04 kubelet[392082]: I1019 14:46:30.701861  392082 server.go:215] "--pod-infra-container-image will not be pruned by the image garbage collector in kubelet and should also be set in the remote runtime"
Oct 19 14:46:30 oss04 kubelet[392082]: I1019 14:46:30.705208  392082 server.go:520] "Kubelet version" kubeletVersion="v1.32.13"
Oct 19 14:46:30 oss04 kubelet[392082]: I1019 14:46:30.705219  392082 server.go:522] "Golang settings" GOGC="" GOMAXPROCS="" GOTRACEBACK=""
Oct 19 14:46:30 oss04 kubelet[392082]: I1019 14:46:30.705374  392082 server.go:954] "Client rotation is on, will bootstrap in background"
Oct 19 14:46:30 oss04 kubelet[392082]: E1019 14:46:30.705702  392082 bootstrap.go:241] "Unhandled Error" err="unable to read existing bootstrap client config from /etc/kubernetes/kubelet.conf: invalid configuration: [unable to read client-cert /var/lib/kubelet/pki/kubelet-client-current.pem for default-auth due to open /var/lib/kubelet/pki/kubelet-client-current.pem: no such file or directory, unable to read client-key /var/lib/kubelet/pki/kubelet-client-current.pem for default-auth due to open /var/lib/kubelet/pki/kubelet-client-current.pem: no such file or directory]" logger="UnhandledError"
Oct 19 14:46:30 oss04 kubelet[392082]: E1019 14:46:30.706837  392082 run.go:72] "command failed" err="failed to run Kubelet: unable to load bootstrap kubeconfig: stat /etc/kubernetes/bootstrap-kubelet.conf: no such file or directory"
Oct 19 14:46:30 oss04 systemd[1]: kubelet.service: Main process exited, code=exited, status=1/FAILURE
Oct 19 14:46:30 oss04 systemd[1]: kubelet.service: Failed with result 'exit-code'.
workernode3@oss04:~$ sudo swapoff -a
workernode3@oss04:~$ sudo sed -i.bak '/swap/s/^/#/' /etc/fstab
