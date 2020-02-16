<h3><b>My setup</b></h3>
<h4>Hardware:</h4>
<li>USB To RS485 Converter Module - 
<a href="https://banggood.app.link/KWcybRi3V3">Link to store</a></li>
<li>8 Channel DC 12V RS485 Relay Module Modbus RTU 485 Remote Control Switch - <a href="https://banggood.app.link/3IutgMm3V3"> Link to store</a></li> 

<h4>How to check if usb converter is recognized on debian:</h4>

`lsusb`

<h5>Sample console output:</h4>

`Bus 002 Device 004: ID 1a86:7523 QinHeng Electronics HL-340 USB-Serial adapter`

<h5>if you just plugged in USB device you can find path by using below command:</h4>

`sudo dmesg | awk '/tty/ && /USB/ {print "/dev/"$10}'|tail -1`

<h5>Then you can check details if it is conneted to USB0:</h4>

`udevadm info -a -p  $(udevadm info -q path -n /dev/ttyUSB0)`

<h5>Lastly in my case i was still facing communication problems and I needed to change permissions to my port:</h4>

` sudo chmod 777 /dev/ttyUSB0`

**NOTE: AFTER PC reboot above command might be disabled so you might set it permanently.**

<h5>Modbus communication setup, just example - works in my case. You might change speed or other params - depends on end device:</h5>
<a href="http://i.imgur.com/NyeLSRa.png">
  <img src="http://imgur.com/NyeLSRal.png" />
</a>
<h5>All other parameters are defined in eg custom.clp file, example </h5>

`MODBUS_MASTER_SERIAL_PORT=/dev/ttyUSB0`

`MODBUS_MASTER_SERIAL_SPEED=115200`

`MODBUS_MASTER_SERIAL_DATABITS=8`

`MODBUS_MASTER_SERIAL_STOPBITS=1`

`MODBUS_MASTER_SERIAL_PARITY=0`

`MODBUS_ELEMENT_OFFSET=0`

`MODBUS_MASTER_SERIAL_USE_RTS_TO_SEND=0`

<h5>Modbus I/O register setup, in below case relay is set with slave id =2 </h5>
<a href="http://i.imgur.com/Jlc958d.png">
  <img src="http://imgur.com/Jlc958dl.png" />
</a>

<h5>Sample ladder to test connection to first relay channel (1st Element). After 5 seconds we turn it on (%W0=256). After another 5 seconds we turn it off (%W0=512)</h5>
<a href="http://i.imgur.com/tzfDRGh.png">
  <img src="http://imgur.com/tzfDRGhl.png" />
</a>