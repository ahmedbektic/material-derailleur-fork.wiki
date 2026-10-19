workernode3@oss04:~$ sudo journalctl -u kubelet --no-pager -n 20
Oct 19 14:22:02 oss04 kubelet[389303]: I1019 14:22:02.452134  389303 server.go:215] "--pod-infra-container-image will not be pruned by the image garbage collector in kubelet and should also be set in the remote runtime"
Oct 19 14:22:02 oss04 kubelet[389303]: I1019 14:22:02.456319  389303 server.go:520] "Kubelet version" kubeletVersion="v1.32.13"
Oct 19 14:22:02 oss04 kubelet[389303]: I1019 14:22:02.456333  389303 server.go:522] "Golang settings" GOGC="" GOMAXPROCS="" GOTRACEBACK=""
Oct 19 14:22:02 oss04 kubelet[389303]: I1019 14:22:02.456499  389303 server.go:954] "Client rotation is on, will bootstrap in background"
Oct 19 14:22:02 oss04 kubelet[389303]: E1019 14:22:02.456877  389303 bootstrap.go:241] "Unhandled Error" err="unable to read existing bootstrap client config from /etc/kubernetes/kubelet.conf: invalid configuration: [unable to read client-cert /var/lib/kubelet/pki/kubelet-client-current.pem for default-auth due to open /var/lib/kubelet/pki/kubelet-client-current.pem: no such file or directory, unable to read client-key /var/lib/kubelet/pki/kubelet-client-current.pem for default-auth due to open /var/lib/kubelet/pki/kubelet-client-current.pem: no such file or directory]" logger="UnhandledError"
Oct 19 14:22:02 oss04 kubelet[389303]: E1019 14:22:02.458020  389303 run.go:72] "command failed" err="failed to run Kubelet: unable to load bootstrap kubeconfig: stat /etc/kubernetes/bootstrap-kubelet.conf: no such file or directory"
Oct 19 14:22:02 oss04 systemd[1]: kubelet.service: Main process exited, code=exited, status=1/FAILURE
Oct 19 14:22:02 oss04 systemd[1]: kubelet.service: Failed with result 'exit-code'.
Oct 19 14:22:12 oss04 systemd[1]: kubelet.service: Scheduled restart job, restart counter is at 24195.
Oct 19 14:22:12 oss04 systemd[1]: Started kubelet.service - kubelet: The Kubernetes Node Agent.
Oct 19 14:22:12 oss04 kubelet[389321]: Flag --container-runtime-endpoint has been deprecated, This parameter should be set via the config file specified by the Kubelet's --config flag. See https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/ for more information.
Oct 19 14:22:12 oss04 kubelet[389321]: Flag --pod-infra-container-image has been deprecated, will be removed in 1.35. Image garbage collector will get sandbox image information from CRI.
Oct 19 14:22:12 oss04 kubelet[389321]: I1019 14:22:12.698098  389321 server.go:215] "--pod-infra-container-image will not be pruned by the image garbage collector in kubelet and should also be set in the remote runtime"
Oct 19 14:22:12 oss04 kubelet[389321]: I1019 14:22:12.701707  389321 server.go:520] "Kubelet version" kubeletVersion="v1.32.13"
Oct 19 14:22:12 oss04 kubelet[389321]: I1019 14:22:12.701719  389321 server.go:522] "Golang settings" GOGC="" GOMAXPROCS="" GOTRACEBACK=""
Oct 19 14:22:12 oss04 kubelet[389321]: I1019 14:22:12.701860  389321 server.go:954] "Client rotation is on, will bootstrap in background"
Oct 19 14:22:12 oss04 kubelet[389321]: E1019 14:22:12.702144  389321 bootstrap.go:241] "Unhandled Error" err="unable to read existing bootstrap client config from /etc/kubernetes/kubelet.conf: invalid configuration: [unable to read client-cert /var/lib/kubelet/pki/kubelet-client-current.pem for default-auth due to open /var/lib/kubelet/pki/kubelet-client-current.pem: no such file or directory, unable to read client-key /var/lib/kubelet/pki/kubelet-client-current.pem for default-auth due to open /var/lib/kubelet/pki/kubelet-client-current.pem: no such file or directory]" logger="UnhandledError"
Oct 19 14:22:12 oss04 kubelet[389321]: E1019 14:22:12.703410  389321 run.go:72] "command failed" err="failed to run Kubelet: unable to load bootstrap kubeconfig: stat /etc/kubernetes/bootstrap-kubelet.conf: no such file or directory"
Oct 19 14:22:12 oss04 systemd[1]: kubelet.service: Main process exited, code=exited, status=1/FAILURE
Oct 19 14:22:12 oss04 systemd[1]: kubelet.service: Failed with result 'exit-code'.
