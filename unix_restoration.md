* Goal: make bathos-mcuio build for unix again.

Works, at least with task-uart:

`make clean

make unix_defconfig

make

...

....
ld -r -T bigobj.lds main.o sys_timer.o periodic_scheduler.o pipe.o version_data.o  arch-unix/idle.o arch-unix/pipe.o arch-unix/boot.o arch-unix/io.o tasks/task-uart.o pp_printf/printf.o pp_printf/vsprintf-xint.o arch-unix/libarch.a drivers/libdrivers.a lib/libbathos.a -o bathos.o
gcc bathos.o -lrt -lpthread -lc  arch-unix/libarch.a drivers/libdrivers.a /usr/lib/gcc/x86_64-linux-gnu/4.7/libgcc.a -o bathos

/usr/bin/ld.bfd.real: error in bathos.o(.eh_frame); no .eh_frame_hdr table will be created.

objcopy -O binary bathos bathos.bin
objcopy -O ihex bathos bathos.hex

ciminaghi@dello:/home/develop/yun/riordino-git/bathos-mcuio$ ./bathos

system_timer_init

Hello, Bathos is speaking (000e910 built on Jun  8 2015)

.S
minute!

....S....S..^C
`

The versatile_restoration branch comes from unix_restoration, so you can checkout versatile_restoration
for testing both unix and versatile.
