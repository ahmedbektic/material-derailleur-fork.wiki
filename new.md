```
Confirmed — 7.0.0-31 has the identical bug, so this is a kernel major-version-7 issue, not a patch-level fluke. We need the 6.x kernel back. Can you run these two on oss04 and paste the output?

ls /var/cache/apt/archives/ | grep 6.17.0-19
apt-cache policy linux-image-6.17.0-19-generic
```