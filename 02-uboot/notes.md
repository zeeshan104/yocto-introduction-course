# Homework 02 — u-boot 

### 1.1. Clone uboot repo
```
git clone --depth 1 --branch v2026.10 https://source.denx.de/u-boot/u-boot.git
```
### 1.2. Build u-boot Binary and Install to SD Card

- **Configure For Rpi4**
    ```
    make rpi_4_defconfig
    ```
    or
    ```
    make rpi_arm64_defconfig
    ```

    ```
    ~/02_uboot/u-boot$ make rpi_4_defconfig
    LEX     scripts/kconfig/zconf.lex.c
    HOSTCC  scripts/kconfig/zconf.tab.o
    HOSTLD  scripts/kconfig/conf
    #
    # configuration written to .config
    #
    ```


    We can even tweak more settings using the menuconfig
    ```
    make menuconfig
    ```
- **Compile For Rpi4**
    
    We have already downloaded the bootlin toolchain in the First Homework. So we have to add the complier to the PATH variable.
    ```
    export PATH=path/to/aarch-linux-gcc/bin:$PATH
    ```
    Also export the compiler environment variable
    ```
    export CROSS_COMPILE=aarch64-linux- ARCH=arm64
    ```
     Finally Compile the bootloader
    ```
    make
    ```

- **Rpi Complied Firmware**

    clone the Rpi firmware repo
    ```
    git clone --depth=1 https://github.com/raspberrypi/firmware.git
    ```

    There is a boot folder in the Rpi firmware repo we have to copy files from this folder and the overlay folder within the boot folder.

- **u-boot Installation into SD Card** 

    We need to copy the Rpi Firmware files and the boot.bin u-boot compiled file into the SD Card boot partition. Follow the below commands to create the boot and rootfs partions. 

    ```
    sudo fdisk /dev/sdX
    ```
    now enter the command in the given sequence `o`, `n`, `p`, `1`, `Enter`, `+512M`, `t`, `c`, `n`, `p`, `2`, `Enter`, `Enter`, `w`

    This will Create Two partition in the SD Crad. One is for boot and other for rootfs. 

    Format the both partitions:
    ```
    sudo mkfs.vfat -F 32 -n BOOT /dev/sdeX
    ``` 
    ```
    sudo mkfs.ext4 -L ROOTFS /dev/sde2
    ```
    Check Partitions:
    ```
    lsblk -f /dev/sde
    ```
    Now make a boot directory and mount the boot partition:
    ```
    sudo mkdir -p /mnt/rpi-boot
    ```
    ```
    sudo mount /dev/sdeX /mnt/rpi-boot
    ```

    Copy the Rpi firmware binaries in this boot partition:
    ```
    sudo cp -a ~/firmware/boot/. /mnt/rpi-boot/
    ```
    Copy u-boot binary also:
    ```
    sudo cp u-boot.bin /mnt/rpi-boot/
    ```
    Create the config.txt file:
    ```
    sudo nano /mnt/rpi-boot/config.txt
    ```
    and write the file with the following contents
    ```
    arm_64bit=1
    enable_uart=1
    kernel=u-boot.bin
    ```

    Finally:
    ```
    sync
    sudo umount /mnt/rpi-boot
    ```

    Our SD Card is ready to use.

### 1.3. Hardware Connection

|   Rpi4     |   TTL    |
| --------   | -------- | 
| 8 (GPIO14) |    RX    | 
| 10(GPIO15) |    TX    |
| 6 (GND)    |    GND   |

### 1.4. u-boot boot logs

u-boot boot logs are store in the `uboot.log` file



