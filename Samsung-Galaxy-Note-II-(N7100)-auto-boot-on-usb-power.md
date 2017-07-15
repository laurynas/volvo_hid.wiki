To enable Samsung Galaxy Note II auto booting on USB power, boot image has to be modified.

## Steps

- Download boot.img from Android device
- Unpack the boot.img
- Edit init.rc
- Repack the boot.img
- Replace the boot.img with new boot image

## Download boot.img

Go to Android shell as root

```
adb root
adb shell
```

List partitions by name

```
ls -l /dev/block/platform/dw_mmc/by-name/
```

In results look for `BOOT` partition:

```
lrwxrwxrwx 1 root root 20 2017-07-15 11:02 BOOT -> /dev/block/mmcblk0p8
```

Dump boot image

```
cat /dev/block/mmcblk0p8 > /data/local/tmp/boot.img
```

Download image

```
adb pull /data/local/tmp/boot.img .
```

## Unpack boot.img

## Modify init.rc

## Repack boot.img

## Upload boot.img


## Resources
 - http://k.japko.eu/boot-img-manipulation.html
 - http://davinci-michelangelo-os.com/2017/01/22/edit-init-rc-android/