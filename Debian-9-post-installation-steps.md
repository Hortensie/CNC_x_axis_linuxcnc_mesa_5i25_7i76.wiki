<h4> how to isolate cpu to improve latency </h4>

`cd /etc/default`

`sudo nano grub`

<h5>modify below line (cpu=0 will take lead)</h5>

`GRUB_CMDLINE_LINUX_DEFAULT="quiet splash isolcpus=1,2,3"`

`sudo update-grub`

`sudo reboot`