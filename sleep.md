workernode3@oss04:~$ sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
Created symlink /etc/systemd/system/sleep.target → /dev/null.
Created symlink /etc/systemd/system/suspend.target → /dev/null.
Created symlink /etc/systemd/system/hibernate.target → /dev/null.
Created symlink /etc/systemd/system/hybrid-sleep.target → /dev/null.
workernode3@oss04:~$ systemctl is-enabled sleep.target suspend.target hibernate.target hybrid-sleep.target
masked
masked
masked
masked
workernode3@oss04:~$ sudo cp /etc/systemd/logind.conf /etc/systemd/logind.conf.bak
workernode3@oss04:~$ printf 'HandlePowerKey=ignore\nHandleLidSwitch=ignore\nIdleAction=ignore\n' | sudo tee -a /etc/systemd/logind.conf
HandlePowerKey=ignore
HandleLidSwitch=ignore
IdleAction=ignore
