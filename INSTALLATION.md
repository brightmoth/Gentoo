we assume ethernet is used, and openRC minimal iso
(can use nmtui for wifi)
this is based for the installation specificly for my Thinkpad T14 Gen 1
## Get iso 
Navigate to: https://www.gentoo.org/downloads/
and download relevant iso

## Flash to iso using either dd, rufus or balena etcher
plugin usb and use relevant method to flash to USB

## Boot
After done, plug back in and restart machine, enter bios and boot from USB

## SSH
setfond -d

set password:
password root: enter password
/etc/init.d/sshd start

run ip a and use given ip to ssh from othert machine(this step is not nessecary, only makes it easier to replicate current)

# Partition Disk
uefi
we use cfdisk

lsblk to find disk

cfdisk /dev/sdx
1: 1G EFI System as type
2: swapsize liux swap type
3: remaining as btrfs pool

write - yes - quit
lsblk to confirm

