## Образ Linux для RISC-V

https://ubuntu.com/download/risc-v

Выбираем `Ubuntu Server preinstalled image`

Там же есть инструкции по запуску

Распаковываем архив

## Установка QEMU

Для ubuntu нужны пакеты: opensbi qemu-system-misc u-boot-qemu

Для arch: https://wiki.archlinux.org/title/QEMU

u-boot-qemu есть только для apt, можно скачать пакет и распаковать архив. Нужен только 1 файл: `/usr/lib/u-boot/qemu-riscv64_smode/uboot.elf`

[Скачать (нужно убрать txt расширение)](https://github.com/ebukreev/jdk/files/12840783/uboot.elf.txt)

## Запуск QEMU

Для системы с установленным пакетом u-boot-qemu

```sh
qemu-system-riscv64 \
-machine virt -nographic -m 2048 -smp 4 \
-kernel /usr/lib/u-boot/qemu-riscv64_smode/uboot.elf \
-device virtio-net-device,netdev=eth0 -netdev user,id=eth0 \
-device virtio-rng-pci \
-drive file=ubuntu-22.04.3-preinstalled-server-riscv64+unmatched.img,format=raw,if=virtio
```

Иначе нужно указать другой путь к `uboot.elf`

```sh
-kernel /usr/lib/u-boot/qemu-riscv64_smode/uboot.elf
```

## Использование системы

Система попросит ввести логин и пароль `login: ubuntu` `password: ubuntu` и затем ввести новый пароль.

После этого можно пользоваться системой.

Чтобы завершить работу можно использовать команду `sudo shutdown now`
