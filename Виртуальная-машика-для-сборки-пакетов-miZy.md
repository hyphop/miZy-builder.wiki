## Сборка пакетов 

1) Сборка образа виртуальной машины https://github.com/hyphop/miZy-builder
весь процесс сборки miZi можно протестировать на этой виртуалке, 
можно собирать и на рабочей машине, но тогда нет гарантии что на ней есть все необходимое
для нормальной сборки - это своего рода проверенная машина - эталон 

2) скачиваем 

```
mkdir /tmp/zero_builder
cd /tmp/zero_builder
git clone https://github.com/hyphop/miZy-builder
cd miZy-builder
```

3) собираем 

```
cat ~/.ssh/*.pub >> miZy_builder_vm_generate.pub
./miZy_builder_vm_generate yes
./miZy_builder_clean	# чистим если надо уже не нужные файлы
```

Имеем образ miZyBldr.squashfs -> miZyBldr.stable.squashfs

сборку можно использовать готовую! на данный момент именно она рабочая  - поэтому пропускаем пункт 3
    
* https://github.com/hyphop/miZy-builder/releases/download/vm1/miZyBldr.jessie.squashfs
    
```
wget https://github.com/hyphop/miZy-builder/releases/download/vm1/miZyBldr.jessie.squashfs
ln -sf miZyBldr.jessie.squashfs miZyBldr.squashfs 
```
4) Запуск виртуалки

создаем образ диск mizi.img 

    qemu-img create -f qcow2 mizi.img 8G

запуск проверка

    password=pass ./miZy_builder_vm start disk=mizi.img

заходим на виртуалку - паблик кей уже есть или вводим пароль если был указа при запуске

    ssh root@192.168.1.1

выключение

    root@miZyBldr:~# poweroff

рабочий запуск в фоне, после чего можно приступить к работе

    console=no ./miZy_builder_vm start disk=mizi.img
    # 
    ssh root@192.168.1.1

