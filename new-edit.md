workernode3@oss04:~$ ls /var/cache/apt/archives/ | grep 6.17.0-19
workernode3@oss04:~$ apt-cache policy linux-image-6.17.0-19-generic
linux-image-6.17.0-19-generic:
  Installed: (none)
  Candidate: 6.17.0-19.19~24.04.2
  Version table:
     6.17.0-19.19~24.04.2 500
        500 http://us.archive.ubuntu.com/ubuntu noble-updates/main amd64 Packages
        500 http://security.ubuntu.com/ubuntu noble-security/main amd64 Packages
        100 /var/lib/dpkg/status
