* Goal: make arch-versatile work as a new ARM machine.

task-uart works, bathos-mcuio on versatile can be run by qemu-system-arm. A new target (run_versatile) has
been added to the arch-arm Makefile:

`make clean

make versatile_defconfig

make ARCH=arm CROSS_COMPILE=/opt/gcc-arm-none-eabi-4_7-2013q2/bin/arm-none-eabi- TASK-y=task-uart.o  run_versatile

....

/opt/gcc-arm-none-eabi-4_7-2013q2/bin/arm-none-eabi-ld -r -T bigobj.lds main.o sys_timer.o periodic_scheduler.o pipe.o version_data.o interrupt_events.o arch-arm/cpu-arm926ej-s/vectable.o arch-arm/mach-versatile/irq.o arch-arm/mach-versatile/timer.o arch-arm/mach-versatile/versatile-pb.o arch-arm/mach-versatile/init.o arch-arm/cpu-arm926ej-s/boot.o arch-arm/cpu-arm926ej-s/idle.o  tasks/task-uart.o pp_printf/printf.o pp_printf/vsprintf-xint.o arch-arm/libarch.a drivers/libdrivers.a lib/libbathos.a -o bathos.o

/opt/gcc-arm-none-eabi-4_7-2013q2/bin/arm-none-eabi-gcc bathos.o -nostdlib -nostartfiles -Wl,--defsym -Wl,regs=0  -T arch-arm/mach-versatile/bathos.lds arch-arm/libarch.a drivers/libdrivers.a /opt/gcc-arm-none-eabi-4_7-2013q2/bin/../lib/gcc/arm-none-eabi/4.7.4/libgcc.a -o bathos
/opt/gcc-arm-none-eabi-4_7-2013q2/bin/arm-none-eabi-objcopy -O binary bathos bathos.bin

qemu-system-arm -M versatilepb -m 128M -kernel bathos.bin -nographic

system_timer_init

Hello, Bathos is speaking (000e910 built on Jun  8 2015)
.S

minute!

....S....S....S....S....S....S....S....S....S....S

....S....S....S....S....S..`

**WARNING**: interrupts are not working. Idle is still the default function (see main.c), which just fakes an hw timer event to let the periodic scheduler do its job.
