
Hetzner

Boot into rescue system and type `installimage`. Select Ubuntu.
 * change `HOSTNAME`
 * remove line `PART swap ...` (See [swap-on-raid is bad](https://unthought.net/Software-RAID.HOWTO/Software-RAID.HOWTO-2.html#ss2.3))
 * change line `PART /` to `PART / ext4 8G`

REBOOT.

Continue reading [Preparing the SSC](https://github.com/hackerschoice/segfault/wiki/Preparing-the-SSC).

```
fdisk /dev/nvme0n1
# n -> +64G
# t -> swap
# n -> +512M  - new partition (for /sf/config)
# t -> 29     - type to 'Linux RAID'
# n
# t -> 29
```
repeat for `/dev/nvme1n1` and `/dev/nvme2n1`. Verify with `fdisk -l` that all look the same.

```
addswap /dev/nvme0n1p4
addswap /dev/nvme1n1p4
addswap /dev/nvme2n1p4
swapon -a
swapon -s
```

```
mdadm --create /dev/md/5 --level=5 --raid-devices=3 /dev/nvme0n1p5 /dev/nvme1n1p5 /dev/nvme2n1p5
mdadm --detail --scan  --verbose /dev/md/5 | head -n1 | tee -a /etc/mdadm/mdadm.conf

mdadm --create /dev/md/6 --level=5 --raid-devices=3 /dev/nvme0n1p6 /dev/nvme1n1p6 /dev/nvme2n1p6
mdadm --detail --scan  --verbose /dev/md/6 | head -n1 | tee -a /etc/mdadm/mdadm.conf

# update-initramfs -u
# Wait until the rebuild has finished.
cat /proc/mdstat
```

```
addsf /dev/md6

echo LUKSPASSWORD=$(head -c 1024 /dev/urandom | tr -dc '[:alpha:]' | head -c 22)
cryptsetup luksFormat /dev/md/5
cryptsetup luksOpen /dev/md/5 sfluks
mkfs -t xfs /dev/mapper/sfluks
mount -o nofail,noatime /dev/mapper/sfluks /sec

mkdir /sec/config
rmdir /sf/config
ln -sf /sec/config /sf/config
```

After each reboot you need to:
```
cryptsetup luksOpen /dev/md/5 sfluks
mount -o nofail,noatime /dev/mapper/sfluks /sec
```

Continue reading [Installing the SSC](https://github.com/hackerschoice/segfault/wiki/Install-Segfault-Sever-Centre).
