После запуска ВМ, система генерирует ASCII файл 'vnc_port' в структуре каталогов: $cbsd_workdir/jails-system/<vmname>/ , в которой указан порт для VNC консоли.

Те, при необходимости вызвать VNC консоль для ВМ с именем 'vm1' и имея рабочий каталог в /usr/jails, читаем 1 строчку в файле /usr/jails/jails-system/vm1/vnc_port, пример содержимого:

```
% cat /usr/jails/jails-system/vm1/vnc_port
5900
```

Генерируем вызов external утилиты (vnc viewer) с использованием 127.0.0.1 (хардкод) + порт:

env VNC_PASSWORD=cbsd vncviewer 127.0.0.1:5900
