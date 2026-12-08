# Setting up mdadm

Make partitions via `gedit`

`mdadm --create --verbose --level=1 --raid-devices=2 /dev/md/archive /dev/sdb1 /dev/sdc1`

`mdadm --detail --scan >> /etc/mdadm.conf`

Wait for raid becomes ready via `cat /proc/mdstat`

Make filesystem (stripes are not needed for RAID1):
`mkfs.ext4 /dev/md/archive`

Make mount point: `mkdir ~/archive`

Get UUID from raid: `blkid /dev/md/archive`

Append `UUID=<UUID> <mounting point> ext4 defaults,nofail 0 2`

**nofail** prevents the system from dropping into an emergency shell if RAID fails. **0** disables dump backup, **2** enables fsck checking at boot.

Check that everything works:

`sudo systemctl deamon-reloaded
sudo mount -a`

Then go to mounting point and check via `df -h`
