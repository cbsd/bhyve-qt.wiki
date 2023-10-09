Активные ВМ можно остановить через команду `cbsd bstop`:

```
cbsd bstop <VMNAME>
```

Поддерживает останов нескольких ВМ за один вызов, где имена ВМ перечисляются через запятую, например:

```
cbsd bstop vm1 vm2 vm3 vm4
```

Если ВМ неактивная, errcode будет '1' и произвольный вывод в stdout, например:

```
Warning: unable to determine bhyve pid for: cbsdbuilder140
```

