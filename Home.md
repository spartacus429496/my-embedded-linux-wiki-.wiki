Welcome to the my-embedded-linux-wiki- wiki!
1.base on linux x86 64bit
	1.0 make ld 
	1.1 cross compiler to target arm cortex a9
		1.1.0 source
			gcc-4.6.2-glibc-2.13-linaro-multilib-2011.12.tar.bz2
		1.1.1 arm linux gcc gnu eabi
		1.1.2 arm linux gdb gnu eabi
		1.1.3 path PATH CROSS_COMPILE enviroment veriant 
			echo "export ARCH=arm" > ~/my-i.mx6/my-imx6-3035.conf
			cd ~/my-i.mx6/03_tools/gcc-4.6.2-glibc-2.13-linaro-multilib-2011.12/fsl-linaro-toolchain/bin/
			$ sed -i "\$a IMX6_TC_PATH=$PWD" ~/my-i.mx6/my-imx6-3035.conf
			$ sed -i "\$a export CROSS_COMPILE=\$IMX6_TC_PATH/arm-none-linux-gnueabi-" ~/my-i.mx6/my-imx6-3035.conf
			1.1.3.1 souce 
				source ~/MY-I.MX6/my-imx6-3035.conf
			1.1.3.2 view 
				export    :  could see ARCH 和 CROSS_COMPILE 
	
	1.3 patch 
		patch -p1 < ../xxx.patch
	1.4 tools
		安装 aptitude 包管理工具
		$ sudo apt-get –y install aptitude
		使用 aptitude 安装 ia32-libs
		sudo aptitude –y install ia32-libs
		sudo apt-get -y install uboot-mkimage
		make menuconfig 对其具有依赖性质

		$ sudo aptitude -y install ncurses-dev
	1.5 downloads
		1.5.1 from tftp nfs
		1.5.2 from usb  


2.target system
	2.1 bootloader
		2.1.1 source 
			uboot-imx-imx_v2009.08_3.0.35_4.1.0.tar.bz2   patch
		2.1.2 make
			make distclean 
			make mx6q_sabresd_config
			make -j4
			ls


	2.2 kernel  
		2.2.1 source 
			linux-2.6-imx-imx_3.0.35_4.1.0.tar.bz2 and patch
		
		2.2.2 make 
			cd ~/my-i.mx6/02_source/linux-2.6-imx-imx_3.0.35_4.1.0/
			source ~/my-i.mx6/my-imx6-3035.conf
		  	export 
			make distclean
			make imx6_defconfig
			make -j4 uImage (or make uImage LOADADDR 0x10008000)
			$ ls arch/arm/boot/uImage –la
			make -j4 (make modules)
			find ./ -name "*.ko
	2.3 filesystem 
		2.3.1 source 
			busybox 
		2.3.2 make
			config
			make menuconfig
			make
		2.3.2 add 

			$ mkdir ~/my-i.mx6/04_rootfs/ -p
			
			$ cd ~/my-i.mx6/04_rootfs/
			cp ~/my-i.mx6/myzr_hello app_test/
			sudo tar cjf ../rootfs.tar.bz2 *
			insmod xxx.ko
			


note:

1.
cat ~/my-i.mx6/my-imx6-3035.conf 
export ARCH=arm
IMX6_TC_PATH=/home/spirit/myrz/gcc-4.6.2-glibc-2.13-linaro-multilib-2011.12/fsl-linaro-toolchain/bin
export CROSS_COMPILE=$IMX6_TC_PATH/arm-none-linux-gnueabi-

