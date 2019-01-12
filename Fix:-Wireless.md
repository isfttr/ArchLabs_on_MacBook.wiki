## Fixing `no wireless extensions` 

The network device is BCM4331 which means it needs the `b43-firmware` that can be installed via `yay -s`. When running `iwconfig` and getting the `no wireless extensions` response, the quickest fix was found in this [question](https://askubuntu.com/questions/470153/no-wireless-when-install-14-04-on-macbook-pro).  After installing the firmware, run the following commands `sudo modprobe -rv b43` and `sudo modprobe -v b43`. Test the `iwconfig` again. 

## Standing issues

The standing issues are being documented on a separate [issues page](https://github.com/isetfiretotherain/ArchLabs_on_MacBook/issues/1).
