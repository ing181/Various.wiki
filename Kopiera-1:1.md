Jag vill göra backup på mitt USB-minne och lägga backupen som en fil på datorn. OBS! Filen blir lika stor som USB-minnet. Kolla hur mycket utrymme du har med `df -h`<br>
`sudo fdisk -l` Listar dina diskar EX:<br>
`Disk /dev/sda: 119,2 GiB, 128035676160 bytes, 250069680 sectors`
`Units: sectors of 1 * 512 = 512 bytes`
`Sector size (logical/physical): 512 bytes / 4096 bytes`
`I/O size (minimum/optimal): 4096 bytes / 4096 bytes`
`Disklabel type: gpt`
`Disk identifier: 50D35C1D-77C9-4CE2-8072-5B14CA2518C8`

`Device       Start       End   Sectors   Size Type`
`/dev/sda1     2048   1050623   1048576   512M EFI System`
`/dev/sda2  1050624 250068991 249018368 118,8G Linux filesystem`


`Disk /dev/sdb: 7,5 GiB, 8002732032 bytes, 15630336 sectors`
`Units: sectors of 1 * 512 = 512 bytes`
`Sector size (logical/physical): 512 bytes / 512 bytes`
`I/O size (minimum/optimal): 512 bytes / 512 bytes`
`Disklabel type: dos`
`Disk identifier: 0x1b0d620b`

`Device     Boot Start      End  Sectors  Size Id Type`
`/dev/sdb1          32 15630335 15630304  7,5G  c W95 FAT32 (LBA)`

`/dev/sdb` måste vara USB-minnet.<br>

kör nu kommandot `dd if=/dev/sdb of=/home/ingemar/Downloads/backup.img`<br>

Du kan istället köra `ddrescue if=/dev/sdb of=/home/ingemar/Downloads/backup.img`<br>
Ger mer information under körningen.<br>
