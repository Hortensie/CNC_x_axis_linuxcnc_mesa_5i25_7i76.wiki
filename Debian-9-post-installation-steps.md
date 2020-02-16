<h4> 1. How to isolate cpu to improve latency </h4>

`cd /etc/default`

`sudo nano grub`

<h5>modify below line (cpu=0 will take lead)</h5>

`GRUB_CMDLINE_LINUX_DEFAULT="quiet splash isolcpus=1,2,3"`

`sudo update-grub`

`sudo reboot`

<h5> after reboot you can re-check allowed list

`cat/proc/$$/status/`

<h4> 2. How to check if mesa 5i25 is recognized, how to install mesaflash </h4>
`lspci | grep 5125`
`sudo apt-get update`
`sudo apt-get install mesaflash`
`sudo make install`

<h4> 3. How to check re-check if debian got real time kernel</h4>

`Open the Synaptic Package Manager`

`search for linux-image and install linux-image-4.9.0.6-rt (Version depends when you check this guide)`

`reboot the pc`

`in a terminal type uname -a it should report back PREEMT RT`

`Linux d9-uspace 4.9.0-6-rt-amd64 #1 SMP PREEMPT RT Debian 4.9.82-1+deb9u3 (2018-03-02) x86_64 GNU/Linux`
