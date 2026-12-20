# Tweaks for an `android-x86` VM instance

## Start GUI from command line in Android-x86

Boot into debug mode.

```shell script
mount -o remount,rw /mnt
vi /mnt/grub/menu.lst
```

Remove the `quiet` parameter 
and append into the first option 
(the first line starthing with `kernel`) 
`nomodeset xforcevesa UVESA_MODE=1280x720`

An example:

```text
default=0
timeout=6
splashimage=/grub/android-x86.xpm.gz
root (hd0,0)

title Android-x86 9.0-r2
	kernel /android-9.0-r2/kernel root=/dev/ram0 SRC=/android-9.0-r2 nomodeset xforcevesa UVESA_MODE=1280x720
	initrd /android-9.0-r2/initrd.img

title Android-x86 9.0-r2 (Debug mode)
	kernel /android-9.0-r2/kernel root=/dev/ram0 DEBUG=2 SRC=/android-9.0-r2
	initrd /android-9.0-r2/initrd.img

title Android-x86 9.0-r2 (Debug nomodeset)
	kernel /android-9.0-r2/kernel nomodeset root=/dev/ram0 DEBUG=2 SRC=/android-9.0-r2
	initrd /android-9.0-r2/initrd.img

title Android-x86 9.0-r2 (Debug video=LVDS-1:d)
	kernel /android-9.0-r2/kernel video=LVDS-1:d root=/dev/ram0 DEBUG=2 SRC=/android-9.0-r2
	initrd /android-9.0-r2/initrd.img
```

Then restart the VM.

## Enable screen orientation change

```shell script
vi etc/init.sh
```
```
has_sensors = true
```

## Change VM screen resolution

- Calculate the screen options to convert physical pixels to density-independent: `dp = px * (160 / dpi)`
- Enter Android GUI
- Open the terminal emulator

```shell script
su
wm size  # 1152x864
wm density  # 160x240

wm size reset
wm density reset

wm size 1152x864
wm density 240
wm overscan reset
```

# Disable screen shutdown while charging
