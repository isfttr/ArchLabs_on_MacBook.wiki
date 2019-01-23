## Fixing `no wireless extensions` 

The network device is BCM4331 which means it needs the `b43-firmware` that can be installed via `yay -s`. When running `iwconfig` and getting the `no wireless extensions` response, the quickest fix was found in this [question](https://askubuntu.com/questions/470153/no-wireless-when-install-14-04-on-macbook-pro).  After installing the firmware, run the following commands:

```
sudo modprobe -rv b43
sudo modprobe -v b43
```

Reboot. Test the `iwconfig` again.

**Note**: maybe download `b43-fwcutter` too, when I was trying to get 5GHz working, I noticed that when using only `b43-firmware`, `iwconfig` would not list the wifi.