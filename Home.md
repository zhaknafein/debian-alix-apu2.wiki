### This is my setup procedure for Debian on Alix APU2 hardware, YMMV!

Insert the SD or mSATA disk on the board.  
Burn a Debian netinstall image on a USB memory stick and insert it on the board.  
Boot from serial with a null-modem cable, use 115200 speed, no parity and 8 data bits.  
When booting, press `<F10>` and select the USB stick.  
From Debian Install menu, edit the default text install like:  
  `/install.amd/vmlinuz console=ttyS0,115200,n8 initrd=/install.amd/initrd.gz --- quiet`  
Now follow the standard setup procedure, I've choose to create a single partition with `ext4` filesystem, `noatime,nodiratime` options.  

After rebooting, you will notice that you can't see anything in the console, so the first thing that we need is to modify grub options.  
Edit `/etc/default/grub` to be like:  
```ini
# If you change this file, run 'update-grub' afterwards to update
# /boot/grub/grub.cfg.
# For full documentation of the options in this file, see:
#   info -f grub -n 'Simple configuration'

GRUB_DEFAULT=0
GRUB_TIMEOUT=5
GRUB_DISTRIBUTOR=`lsb_release -i -s 2> /dev/null || echo Debian`

#GRUB_CMDLINE_LINUX_DEFAULT="quiet"
#This line disables quiet output to have a more verbose console.
#In alix computers, if you experience IRQ troubles, add the irqpoll option if needed
GRUB_CMDLINE_LINUX_DEFAULT=""

#GRUB_CMDLINE_LINUX=""
#Alternate setup for serial console with 115200 8N1 setting
GRUB_CMDLINE_LINUX="console=tty1 console=ttyS0,115200n8"

# Uncomment to enable BadRAM filtering, modify to suit your needs
# This works with Linux (no patch required) and with any kernel that obtains
# the memory map information from GRUB (GNU Mach, kernel of FreeBSD ...)
#GRUB_BADRAM="0x01234567,0xfefefefe,0x89abcdef,0xefefefef"

# Uncomment to disable graphical terminal (grub-pc only)
#GRUB_TERMINAL=console

# The resolution used on graphical terminal
# note that you can use only modes which your graphic card supports via VBE
# you can see them in real GRUB with the command `vbeinfo'
#GRUB_GFXMODE=640x480

# Uncomment if you don't want GRUB to pass "root=UUID=xxx" parameter to Linux
GRUB_DISABLE_LINUX_UUID=true

# Uncomment to disable generation of recovery mode menu entries
#GRUB_DISABLE_RECOVERY="true"

# Uncomment to get a beep at grub start
GRUB_INIT_TUNE="480 440 1"
GRUB_TERMINAL="console serial"
GRUB_SERIAL_COMMAND="serial --unit=0 --speed=115200 --word=8 --parity=no --stop=1"
```
I have modified this options:
* `GRUB_CMDLINE_LINUX_DEFAULT`: remove the `quiet` option to get a verbose output
* `GRUB_CMDLINE_LINUX`: enable console on ttyS0 with 115200 speed, no parity and 8 data bits
* `GRUB_DISABLE_LINUX_UUID`: useful for cloning SD cards, use device name instead of UUID (e.g. `/dev/mmcblk0p1`)
* `GRUB_INIT_TUNE`: play a beep when booted
* `GRUB_TERMINAL`: redirect output to both console and serial
* `GRUB_SERIAL_COMMAND`: setup serial configuration

After this you can run `update-grub` command and reboot to verify that it's working correctly. Now you should see all the boot procedure also from the serial port.