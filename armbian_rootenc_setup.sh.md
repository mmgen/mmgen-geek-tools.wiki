      ARMBIAN_ROOTENC_SETUP.SH: Create an Armbian image with encrypted root filesystem
      USAGE:           armbian_rootenc_setup.sh [options] <SD card device name>
      OPTIONS:   '-h'  Print this help message
                 '-C'  Don't perform unmounts or clean up build directory at exit
                 '-d'  Produce tons of debugging output
                 '-f'  Force reconfiguration of target system
                 '-F'  Force a complete rebuild of target system
                 '-m'  Add all currently loaded modules to the initramfs (may help
                       fix blank screen on bootup issues)
                 '-p'  Partition and create filesystems only.  Do not copy data
                 '-s'  Use 'authorized_keys' file from working directory, if available
                 '-v'  Be more verbose
                 '-u'  Perform an 'apt upgrade' after each 'apt update'
                 '-z'  Erase boot sector and first partition of SD card before partitioning

      For non-interactive operation, set the following variables in your environment
      or on the command line:

          ROOTFS_NAME        - device mapper name of target root filesystem
          IP_ADDRESS         - IP address of target (set to 'dhcp' for dynamic IP
                               or 'none' to disable remote SSH unlocking support)
          BOOTPART_LABEL     - Boot partition label of target
          DISK_PASSWD        - Disk password of target root filesystem
          UNLOCKING_USERHOST - USER@HOST of remote unlocking host


                                INSTRUCTIONS FOR USE

      This script must be invoked as superuser on a running Armbian system.
      Packages will be installed using APT, so the system must be Internet-
      connected and its clock correctly set.

      If remote unlocking via SSH is desired, the unlocking host must be reachable.
      Alternatively, SSH public keys for the unlocking host or hosts may be placed
      in the file 'authorized_keys' in the current directory.

      Architecture of host and target (e.g. 64-bit or 32-bit ARM) must be the same.

      For best results, the host and target hardware should also be identical or
      similar.  Building on a host with more memory than the target, for example,
      may lead to disk unlocking failure on the target.  For most users, who’ll be
      building for the currently-running board, this point is a non-issue.

      1. Place an Armbian boot image file for the target system in the current
         directory.  For best results, the image file should match the Debian
         or Ubuntu release of the host system.

      2. Insert a USB card reader with a blank micro-SD card for the target
         system into the host’s USB port.

      3. Determine the SD card’s device name using 'dmesg' or 'lsblk'.

      4. Invoke the script with the device name as argument.  If any options
         are desired, they must precede the device name.

      If the board has an eMMC, it may be used as the target device instead of
      an SD card.
