oss04: still shows NotReady — likely needs the same kubelet fix as oss02

Check this first, on oss04's console:
systemctl is-active kubelet
sudo journalctl -u kubelet --no-pager -n 20
If it shows the same /var/lib/kubelet/config.yaml: no such file error oss02 had, run the same fix (reusing the still-valid token from earlier):
sudo rm -rf /etc/cni/net.d/*
sudo kubeadm reset -f
sudo kubeadm join 10.60.63.1:6443 --token z98plg.awo9oq7wbehtwj1q --discovery-token-ca-cert-hash sha256:0b54fa516bad51f8de14b4300b69f020212682576ecc601d357879afe3009143
(kubeadm reset can take several minutes if there are old stuck containers to clean up — that's normal, let it finish.)

Note: NotReady and the SchedulingDisabled cordon are two separate things — fixing kubelet resolves NotReady, but it'll still be cordoned afterward (deliberately, since April) until someone runs kubectl uncordon oss04. I'd hold off on uncordoning until you're ready to actually use it, your call on timing.

Sleep/suspend hardening — same commands as oss05, run on both oss02 and oss04

sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
systemctl is-enabled sleep.target suspend.target hibernate.target hybrid-sleep.target

sudo cp /etc/systemd/logind.conf /etc/systemd/logind.conf.bak
printf 'HandlePowerKey=ignore\nHandleLidSwitch=ignore\nIdleAction=ignore\n' | sudo tee -a /etc/systemd/logind.conf
sudo systemctl restart systemd-logind
Same caveat as before: that last restart can briefly disrupt an active GUI session if one's logged in there right now — if that matters, skip the restart and it'll take effect on the next natural reboot/logout instead. The mask commands are the actual fix and take effect immediately regardless.