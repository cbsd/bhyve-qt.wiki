|название параметра  | описание                             | учавствует при создании ВМ? | учавствует при редактировании ВМ  | примечание |
|--------------------|--------------------------------------|-----------------------------|-----------------------------------|------------|
|vm_os_type          |тип ОС: 'windows', 'linux', 'bsd' ..  |            y                |                                   |            |
|vm_os_profile        |профиль ОС: 'ubuntu','oracle'        |            y                |                                   |            |
|vm_package           |группированный vm_ram/vm_cpus/imgsize|            y                |                y                  |            |
|name                 |человеческое имя ВМ                  |            y                |                y                  |            |
|hostname             |гостевой hostname машины             |            y                |                                   |    cloud   |
|imgsize              |размер первого диска [int/string]    |            y                |                y                  |            |
|ip_addr              |IP адрес(а): гостевой машины [CIDR]  |            y                |                                   |    cloud   |
|gw                   |Gateway гостевой машины [IPv4|IPv6]  |            y                |                                   |    cloud   |
|authkey              |Publickey для cloudinit усера[string]|            y                |                                   |    cloud   |
|nameserver           |Nameserver гостевой ОС               |            y                |                                   |    cloud   |
|vm_ram               |объем RAM   VM    [int/string]       |            y                |                y                  |            |
|vm_cpus              |кол-во vCPU VM    [int]              |            y                |                y                  |            |
|vm_iso_path          |путь к ISO образу [strings]          |            y                |                y                  |            |
|astart               |запускать ВМ на старте? [boolean]    |            y                |                y                  |            |
|xhci                 | USB? [boolean]                      |                             |                y                  |            |
|tablet               | Tablet device [boolean]             |                             |                y                  |            |
|fbuf                 | Framebuffer device [boolean]        |                             |                y                  |            |
|interface            | Uplink interface [dropdown/list]    |            y                |                y                  |            |
|imgtype              | тип диска по-умолчанию [list](*2)   |            y                |                y                  |            |
|vm_cpu_topology      | топология CPU, вместо vm_cpus(*3)   |            y                |                y                  |            |
|audio_options        | Sound?                              |            y                |                y                  |            |
|generate_acpi        | Advanced bhyve options [boolean]    |                             |                y                  |            |
|wire_memory          | Advanced bhyve options [boolean]    |                             |                y                  |            |
|rts_keeps_uts        | Advanced bhyve options [boolean]    |                             |                y                  |            |
|force_msi_irq        | Advanced bhyve options [boolean]    |                             |                y                  |            |
|x2apic_mode          | Advanced bhyve options [boolean]    |                             |                y                  |            |
|mbtaple_gen          | Advanced bhyve options [boolean]    |                             |                y                  |            |
|ignore_msr_acc       | Advanced bhyve options [boolean]    |                             |                y                  |            |
|double_acpi          | Advanced bhyve options [boolean]    |                             |                y                  |            |
|virtio_rnd           | Advanced bhyve options [boolean]    |                             |                y                  |            |
|uuid                 | Advanced bhyve options [string]     |                             |                y                  |            |
|boot_delay           | Advanced bhyve options [string]     |                             |                y                  |            |
|bhyve_flags          | Advanced bhyve options [string]     |                             |                y                  |            |
|cd_boot_firmware     | Advanced bhyve options [string]     |                             |                y                  |            |
|hdd_boot_firmware    | Advanced bhyve options [string]     |                             |                y                  |            |



|  vnc_options |             описание                 |
|-----------   |--------------------------------------|
|vnc_resolution| разрешение VNC, [dropdown] *[1]      |
| vnc_tcp_bind | dropdown из [ '0.0.0.0', '127.0.0.1' |
| vm_vnc_port  | port VNC, [int]                      |
| vnc_password | пароль VNC [string]                  |

__
*[1] 
|возможные resolution|
|--------------------|
| 1920 x 1200        |
| 1920 x 1080        |
| 1600 x 1200        |
| 1600 x 900         |
| 1280 x 1024        |
| 1280 x 720         |
| 1024 x 768         |
| 800 x 600          |
| 640 x 480          |

*[2] возможные типы дисков:
```
[ 'zvol', 'raw', 'md' ]
```
*[3] топология сети регулирует три параметра:
```
sockets= [int]
cores= [int]
threads= [int]
```

Комментарий относительно поля:'**учавствует при создании ВМ?**' - дать править эти параметры все же можно при create, однако 
чтобы не переутруждать-насыщать flow для максимально быстрого создания, их лучше не выводить - каждый профиль имеет свой персональный
preset этих параметров, поэтому если усер хочет иметь отличные от 'заводских' параметры - пусть делает свой профиль (за рамками `app`)

Комментарий относительно '**cloud**' в примечании - опция характерна только для `cloud` профилей, для ISO она не играет никакой роли и не нужна