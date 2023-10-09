ВМ создается через команду `cbsd bcreate`:

## ISO-based профили

ISO-based профили (см. https://github.com/cbsd/bhyve-qt/wiki/CLI-cmd:-%D1%81%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%BF%D1%80%D0%BE%D1%84%D0%B8%D0%BB%D0%B5%D0%B9-%D0%B2%D0%B8%D1%80%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D1%85-%D0%BC%D0%B0%D1%88%D0%B8%D0%BD ):
```
cbsd bcreate jname=vm1 vm_os_type=linux vm_os_profile=CentOS-7-x86_64 vm_ram=1g vm_cpus=1 imgsize=10g [runasap=1]
```

где:

jname= (системное) имя ВМ (имеет очень ограниченный regex/формат для записи), например: vm1, test53, this_is_test_name232 (рекомендуется использовать задаваемый или захардкоженный 'pattern' + sequence, например: vm1, vm2, vm3.  Должно сопоставлятся с именем ВМ, который вводит пользоваьель (более свободный формат) - те, нужна мапа/сопоставление при работе усера с данной ВМ между 'человеческим именем' и 'системным';

vm_os_type, vm_os_profile - выбранные из https://github.com/cbsd/bhyve-qt/wiki/CLI-cmd:-%D1%81%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%BF%D1%80%D0%BE%D1%84%D0%B8%D0%BB%D0%B5%D0%B9-%D0%B2%D0%B8%D1%80%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D1%85-%D0%BC%D0%B0%D1%88%D0%B8%D0%BD  тип/имя профиля;

флаворы ВМ:

vm_ram=   RAM в bytes или human-readable формате, например: '231244435', '2g', '512m';
vm_cpus=  Число виртуальных ядер (в дальнейшем, может быть заменена cpu_topology (sockets=,cores=,threads=)
imgsize=  Объем первого диска в bytes или human-readable формате, например: '231244435', '2g', '512m';

( в дальнейшем, может быть заменена на `flavor` - именованная логическая группа, описывающая vm_ram/vm_cpus/imgsize )

runasap=1 = параметр может регулировать автоматичский старт ВМ сразу при создании (не требуется отдельный вызов `cbsd bstart` https://github.com/cbsd/bhyve-qt/wiki/CLI-cmd:-%D1%81%D1%82%D0%B0%D1%80%D1%82-%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA-%D0%B2%D0%B8%D1%80%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%B9(%D1%8B%D1%85)-%D0%BC%D0%B0%D1%88%D0%B8%D0%BD )


## CLOUD-based профили

Помимо payload-а, характерного для ISO-based профилей ^^, добавляются:

```
 ci_gw4=            - <ipv4> (cloud-init profile only): set IPv4 gateway for VM.
 ci_interface_mtu=  - set MTU for NIC1, default: 1500.
 ci_ip4_addr=       - <ipv4> (cloud-init profile only): set IPv4 address for VM
 ci_user_pubkey     - full/relative path to authorized_keys or may contain pubkey
 ci_user_pw_user=   - set password for cloud-init user.
 ci_user_pw_root=   - set password for 'root' user.
```

Пример qtemu:
![test](/images/profile1.png)
![profile1](/images/profile1.png)

![profile2](/images/profile2.png)

![cpu-toplogy](/images/cpu-topology.png)

![cpu-toplogy](/images/cpu-topology.png)

![vm_ram](/images/vm_ram.png)

![imgsize](/images/imgsize.png)

![imgsize1](/images/imgsize1.png)

![summary](/images/summary.png)

Пример clonos с менеджментом authkey для cloud ВМ

![authkey1](/images/authkey1.png)

![authkey2](/images/authkey2.png)

![authkey3](/images/authkey3.png)

![authkey4](/images/authkey4.png)
