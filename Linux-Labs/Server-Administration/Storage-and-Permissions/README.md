# Linux Storage and Permissions Management

## Objective

Configure additional storage on an Ubuntu server and develop practical experience managing filesystems, partitions, ownership, and permissions.

## Lab Environment

- Ubuntu Server
- Oracle VirtualBox
- Secondary 5 GB virtual disk
- ext4 filesystem

## Practical Exercises

- Added a secondary virtual disk to Ubuntu Server.
- Created a GPT partition table and disk partition.
- Formatted the partition using ext4.
- Created a mount point and mounted the filesystem.
- Verified disk capacity and filesystem usage.
- Created and verified files on the new storage.
- Resolved file ownership and permission issues.
- Unmounted and remounted the filesystem.
- Troubleshot a busy mount point error.
- Verified data remained intact after remounting.

## Commands Used

```bash
lsblk
lsblk -f
df -h
findmnt
sudo fdisk /dev/sdb
sudo mkfs.ext4 /dev/sdb1
sudo mkdir /mnt/storage
sudo mount /dev/sdb1 /mnt/storage
sudo chown -R blake:blake /mnt/storage/backups
sudo umount /mnt/storage
```

## Troubleshooting

### Permission Denied

Identified that the backup directory and its contents were owned by root. Changed ownership to the regular user without unnecessarily granting write permissions to everyone.

### Target Is Busy

Identified that the filesystem could not be unmounted while the terminal was accessing its mount point. Resolved the issue by leaving the directory before unmounting.

## Skills Developed

- Disk and partition management
- Filesystem configuration
- Storage usage analysis
- Linux ownership and permissions
- Storage troubleshooting
- Data persistence verification

## Outcome

Successfully configured and managed additional Linux storage while resolving filesystem and permission-related issues.

These skills will support future homelab storage configuration, server backups, and application deployment.
