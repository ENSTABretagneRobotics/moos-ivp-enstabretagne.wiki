http://hintshop.ludvig.co.nz/show/persistent-names-usb-serial-devices/

```
lsusb
udevadm info -a -n /dev/ttyUSB1 | grep '{serial}' | head -n1
```

In /etc/udev/rules.d, Create a new file called 99-usb-serial.rules
```
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="A6008isP", SYMLINK+="arduino"
```

