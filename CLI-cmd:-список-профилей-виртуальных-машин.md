Профили описываются в формате .json через `cbsd get-profiles`, при старте приложения это нужно сделать 1 раз, сохраняя вывод в файл или в структуру/память, чтобы использовать кешированные данные.

1) Список профилей, которые используют официальные/оригинальные ISO и 'классический' метод установки, пример:
<details>
  <summary>cbsd get-profiles src=iso json=1</summary>
  
  ```json
[
  {
    "name": "AlmaLinux: 9.2",
    "profile": "AlmaLinux-9-x86_64",
    "type": "linux",
    "default_jname": "alma",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "10g",
    "imgsize_min_bytes": 10737418240
  },
  {
    "name": "Alpine Linux: 3.18.2 extended",
    "profile": "Alpine-extended-3",
    "type": "linux",
    "default_jname": "alp",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Alpine Linux: 3.18.2 standard",
    "profile": "Alpine-standart-3",
    "type": "linux",
    "default_jname": "alp",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Arch Linux: 2023.06.01",
    "profile": "ArchLinux-x86-2023",
    "type": "linux",
    "default_jname": "arch",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "CentOS Stream: 8-x86_64-20230429.0",
    "profile": "CentOS-stream-8-x86_64",
    "type": "linux",
    "default_jname": "centos",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "CentOS Stream: 9-x86_66-20230508.0",
    "profile": "CentOS-stream-9-x86_64",
    "type": "linux",
    "default_jname": "centos",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "CentOS: 7.9.2009",
    "profile": "CentOS-7-x86_64",
    "type": "linux",
    "default_jname": "centos",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Clear Linux: 39050",
    "profile": "ClearLinux-Server-x86_64",
    "type": "linux",
    "default_jname": "clear",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Create VM via CBSD jail2iso script after bsdinstall(8) script",
    "profile": "FreeBSD-bsdinstall-jail",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Create VM via CBSD jail2iso script",
    "profile": "FreeBSD-from-jail",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Debian: 10.13.0",
    "profile": "Debian-x86-10",
    "type": "linux",
    "default_jname": "debian",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Debian: 11.7.0",
    "profile": "Debian-x86-11",
    "type": "linux",
    "default_jname": "debian",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Debian: 12.0.0",
    "profile": "Debian-x86-12",
    "type": "linux",
    "default_jname": "debian",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "3g",
    "imgsize_min_bytes": 3221225472
  },
  {
    "name": "Devuan: 5.0",
    "profile": "Devuan-x86-5",
    "type": "linux",
    "default_jname": "devuan",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "3g",
    "imgsize_min_bytes": 3221225472
  },
  {
    "name": "DragonFly BSD: 6.4.0",
    "profile": "x86-6",
    "type": "dflybsd",
    "default_jname": "dfly",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "EuroLinux: 9.2",
    "profile": "EuroLinux-9-x86_64",
    "type": "linux",
    "default_jname": "euro",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "10g",
    "imgsize_min_bytes": 10737418240
  },
  {
    "name": "Fedora Linux: 37 server",
    "profile": "fedora-server-37-x86_64",
    "type": "linux",
    "default_jname": "fedora",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Fedora Linux: 38 server",
    "profile": "fedora-server-38-x86_64",
    "type": "linux",
    "default_jname": "fedora",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  },
  {
    "name": "FreeBSD: 12.4-RELEASE",
    "profile": "FreeBSD-x64-12.4",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "FreeBSD: 13.1-RELEASE",
    "profile": "FreeBSD-x64-13.1",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "FreeBSD: 13.2-RELEASE riscv64",
    "profile": "FreeBSD-riscv64-13.2",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "FreeBSD: 13.2-RELEASE",
    "profile": "FreeBSD-aarch64-13.2",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "FreeBSD: 13.2-RELEASE",
    "profile": "FreeBSD-arm64-13.2",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "FreeBSD: 13.2-RELEASE",
    "profile": "FreeBSD-img-aarch64-13.2",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "FreeBSD: 13.2-RELEASE",
    "profile": "FreeBSD-img-aarch64-13.2",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "FreeBSD: 13.2-RELEASE",
    "profile": "FreeBSD-x64-13.2",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "FreeBSD: 13.2-RELEASE",
    "profile": "MyB",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "FreeBSD: 14.0-CURRENT",
    "profile": "FreeBSD-x64-14.0-LATEST",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "FreeBSD: 15.0-CURRENT",
    "profile": "FreeBSD-x64-15.0-LATEST",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "FreeBSD: FIO",
    "profile": "fio",
    "type": "freebsd",
    "default_jname": "fio",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "FreeDOS: FreeDOS",
    "profile": "FreeDOS",
    "type": "other",
    "default_jname": "dos",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "FreePBX: SNG7",
    "profile": "FreePBX-64bit-16",
    "type": "linux",
    "default_jname": "freepbx",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "GhostBSD: 23.06.01-RELEASE",
    "profile": "GhostBSD-x64-23",
    "type": "freebsd",
    "default_jname": "ghost",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Haiku: r1beta4",
    "profile": "Haiku-r1",
    "type": "other",
    "default_jname": "haiku",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "HardenedBSD: 13-CURRENT",
    "profile": "HardenedBSD-x64-13-STABLE",
    "type": "freebsd",
    "default_jname": "hbsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "HelloSystem: 13.2-experimental",
    "profile": "helloSystem-x64",
    "type": "freebsd",
    "default_jname": "hello",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Kali Linux: 2023.1",
    "profile": "Kali-2023-amd64",
    "type": "linux",
    "default_jname": "kali",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Kubuntu: 22.04.3 desktop",
    "profile": "kubuntu-desktop-amd64-22",
    "type": "linux",
    "default_jname": "kde",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Kubuntu: 23.04 desktop",
    "profile": "kubuntu-desktop-amd64-23",
    "type": "linux",
    "default_jname": "kde",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "16g",
    "imgsize_min_bytes": 17179869184
  },
  {
    "name": "Linux Android CM: 64-14.1-r5",
    "profile": "Android-x86",
    "type": "linux",
    "default_jname": "android",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Linux Mint: 21",
    "profile": "Mint-21",
    "type": "linux",
    "default_jname": "mint",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "MidnightBSD: 3.0.1-RELEASE",
    "profile": "MidnightBSD-x64-2",
    "type": "freebsd",
    "default_jname": "mnight",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Minoca: Minoca OS",
    "profile": "Minoca",
    "type": "other",
    "default_jname": "minoca",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "NetBSD: 9.3-RELEASE",
    "profile": "x86-9",
    "type": "netbsd",
    "default_jname": "netbsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "606m",
    "imgsize_min_bytes": 635036160
  },
  {
    "name": "NixOS: 22.11",
    "profile": "NixOS-22",
    "type": "linux",
    "default_jname": "nixos",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "OPNSense: 23.1-RELEASE",
    "profile": "OPNsense-23-RELEASE-amd64",
    "type": "freebsd",
    "default_jname": "opnsense",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "OmniOS: CE 2023",
    "profile": "omnios-2023",
    "type": "other",
    "default_jname": "omni",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "OpenBSD: 7.3-RELEASE",
    "profile": "x86-7",
    "type": "openbsd",
    "default_jname": "openbsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "2g",
    "imgsize_min_bytes": 2147483648
  },
  {
    "name": "OpenIndiana: Hipster 2023.04",
    "profile": "OpenIndiana-2022",
    "type": "other",
    "default_jname": "oi",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "OpenSUSE Leap: 15.5",
    "profile": "opensuse-leap-15-x86",
    "type": "linux",
    "default_jname": "opensuse",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Oracle Linux: R7-U9",
    "profile": "OracleLinux-7",
    "type": "linux",
    "default_jname": "oracle",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Oracle Linux: R8-U8",
    "profile": "OracleLinux-8",
    "type": "linux",
    "default_jname": "oracle",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Oracle Linux: R9-U2",
    "profile": "OracleLinux-9",
    "type": "linux",
    "default_jname": "oracle",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Parrot OS: 5.3",
    "profile": "Parrot-security-5-x64",
    "type": "linux",
    "default_jname": "parrot",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Plan9front: 9442",
    "profile": "plan9front",
    "type": "other",
    "default_jname": "plan",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "ReactOS: 0.4.14",
    "profile": "ReactOS",
    "type": "other",
    "default_jname": "reactos",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Redox: 0.7.0",
    "profile": "Redox-0.7",
    "type": "other",
    "default_jname": "redox",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Rocky Linux: 8.8",
    "profile": "Rocky-8-x86_64",
    "type": "linux",
    "default_jname": "rocky",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Rocky Linux: 9.2",
    "profile": "Rocky-9-x86_64",
    "type": "linux",
    "default_jname": "rocky",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Slackware: 15",
    "profile": "Slackware-x86-15",
    "type": "linux",
    "default_jname": "slack",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "SmartOS: latest",
    "profile": "SmartOS",
    "type": "other",
    "default_jname": "smartos",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "SpaceVM-dev-latest",
    "profile": "SpaceVM-x86-dev-latest",
    "type": "linux",
    "default_jname": "space",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "SpaceVM-stage-latest",
    "profile": "SpaceVM-x86-stage-latest",
    "type": "linux",
    "default_jname": "space",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Starface PBX: 8.0.0.11",
    "profile": "Starface-8",
    "type": "linux",
    "default_jname": "star",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Tails: 5.7",
    "profile": "Tails-5",
    "type": "linux",
    "default_jname": "tails",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "11g",
    "imgsize_min_bytes": 11811160064
  },
  {
    "name": "Tiny Core Linux: 14",
    "profile": "TinyCore-x86-14",
    "type": "linux",
    "default_jname": "tc",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "1g",
    "imgsize_min_bytes": 1073741824
  },
  {
    "name": "TrueNAS CORE: 13.0-U5",
    "profile": "TrueNAS-CORE-x64-13",
    "type": "freebsd",
    "default_jname": "truenas",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "TrueNAS Scale: 22.12.2",
    "profile": "TrueNAS-Scale-22",
    "type": "linux",
    "default_jname": "nascale",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "8g",
    "imgsize_min_bytes": 8589934592
  },
  {
    "name": "Ubuntu: 22.04.3 desktop",
    "profile": "ubuntu-desktop-amd64-22",
    "type": "linux",
    "default_jname": "ubuntu",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Ubuntu: 22.04.3 server",
    "profile": "ubuntuserver-amd64-22",
    "type": "linux",
    "default_jname": "ubuntu",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Ubuntu: 23.04 desktop",
    "profile": "ubuntu-desktop-amd64-23",
    "type": "linux",
    "default_jname": "ubuntu",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "18g",
    "imgsize_min_bytes": 19327352832
  },
  {
    "name": "Ubuntu: 23.04 server",
    "profile": "ubuntuserver-amd64-23",
    "type": "linux",
    "default_jname": "ubuntu",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "7g",
    "imgsize_min_bytes": 7516192768
  },
  {
    "name": "Void Linux: 202210",
    "profile": "VoidLinux-2022-x86_64",
    "type": "linux",
    "default_jname": "void",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "VyOS: 1.4 202305090912",
    "profile": "vyos-1.4",
    "type": "linux",
    "default_jname": "vyos",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Windows: Microsoft Windows 10",
    "profile": "10_86x_64x",
    "type": "windows",
    "default_jname": "windows",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Windows: Microsoft Windows 11",
    "profile": "11_86x_64x",
    "type": "windows",
    "default_jname": "windows",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "Windows: Microsoft Windows 7",
    "profile": "7_86x_64x",
    "type": "windows",
    "default_jname": "windows",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  },
  {
    "name": "XigmaNAS: 13.1.0.5-Beta",
    "profile": "XigmaNAS-13",
    "type": "freebsd",
    "default_jname": "xigma",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "2g",
    "imgsize_min_bytes": 2147483648
  },
  {
    "name": "pfSense: 2.6.0-RELEASE",
    "profile": "pfSense-2-RELEASE-amd64",
    "type": "freebsd",
    "default_jname": "pfsense",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "0",
    "imgsize_min_bytes": 0
  }
]
  ```
</details>



2) Список `cloud` профилей, которые используют cloud-init и готовы к работе сразу после создания, пример:

<details>
  <summary>cbsd get-profiles src=cloud json=1</summary>
  
  ```json
[
  {
    "name": "AlmaLinux: 9.2 (cloud)",
    "profile": "cloud-Alma-9-x86_64",
    "type": "linux",
    "default_jname": "alma",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "Arch Linux: 2022.09 (cloud)",
    "profile": "cloud-Arch-x86-2022",
    "type": "linux",
    "default_jname": "arch",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "CentOS Stream: 8 (cloud)",
    "profile": "cloud-CentOS-stream-8-x86_64",
    "type": "linux",
    "default_jname": "centos",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "CentOS Stream: 9 (cloud)",
    "profile": "cloud-CentOS-stream-9-x86_64",
    "type": "linux",
    "default_jname": "centos",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "CentOS: 7.9 (cloud)",
    "profile": "cloud-CentOS-7-x86_64",
    "type": "linux",
    "default_jname": "centos",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "Debian: 10.9.0 (cloud)",
    "profile": "cloud-Debian-x86-10",
    "type": "linux",
    "default_jname": "debian",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "Debian: 11.7.0 (cloud)",
    "profile": "cloud-Debian-x86-11",
    "type": "linux",
    "default_jname": "debian",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "Debian: 12.0.0 (cloud)",
    "profile": "cloud-Debian-x86-12",
    "type": "linux",
    "default_jname": "debian",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  },
  {
    "name": "Debian: 9.11.0 (cloud)",
    "profile": "cloud-Debian-x86-9",
    "type": "linux",
    "default_jname": "debian",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "Debian: Firestarter 11 (cloud)",
    "profile": "cloud-firestarter-debian-11",
    "type": "linux",
    "default_jname": "fire",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "Devuan: 5.0 (cloud)",
    "profile": "cloud-Devuan-x86-5",
    "type": "linux",
    "default_jname": "devuan",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  },
  {
    "name": "DragonFly BSD: 6.4.0 (HAMMERFS) (cloud)",
    "profile": "cloud-DragonflyBSD-hammer-x64-6",
    "type": "dflybsd",
    "default_jname": "dfly",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "10g",
    "imgsize_min_bytes": 10537271296
  },
  {
    "name": "EuroLinux: 9.2 (cloud)",
    "profile": "cloud-Euro-9-x86_64",
    "type": "linux",
    "default_jname": "euro",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "Fedora Linux: 36 server (cloud)",
    "profile": "cloud-Fedora-36-x86_64",
    "type": "linux",
    "default_jname": "fedora",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "Fedora Linux: 37 server (cloud)",
    "profile": "cloud-Fedora-37-x86_64",
    "type": "linux",
    "default_jname": "fedora",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5378709120
  },
  {
    "name": "Fedora Linux: 38 server (cloud)",
    "profile": "cloud-Fedora-38-x86_64",
    "type": "linux",
    "default_jname": "fedora",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  },
  {
    "name": "FreeBSD: 12.4-RELEASE (UFS) (cloud)",
    "profile": "cloud-FreeBSD-ufs-x64-12.4",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  },
  {
    "name": "FreeBSD: 12.4-RELEASE (ZFS) (cloud)",
    "profile": "cloud-FreeBSD-zfs-x64-12.4",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  },
  {
    "name": "FreeBSD: 13.0-RELEASE (UFS) (cloud)",
    "profile": "cloud-FreeBSD-ufs-x64-13.0",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  },
  {
    "name": "FreeBSD: 13.0-RELEASE (ZFS) (cloud)",
    "profile": "cloud-FreeBSD-zfs-x64-13.0",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  },
  {
    "name": "FreeBSD: 13.1-RELEASE (UFS) (cloud)",
    "profile": "cloud-FreeBSD-ufs-x64-13.1",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  },
  {
    "name": "FreeBSD: 13.1-RELEASE (ZFS) (cloud)",
    "profile": "cloud-FreeBSD-zfs-x64-13.1",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  },
  {
    "name": "FreeBSD: 13.2-RELEASE (UFS) (cloud)",
    "profile": "cloud-FreeBSD-ufs-x64-13.2",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  },
  {
    "name": "FreeBSD: 13.2-RELEASE (ZFS) (cloud)",
    "profile": "cloud-FreeBSD-zfs-x64-13.2",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  },
  {
    "name": "FreeBSD: 14-CURRENT (UFS) (cloud)",
    "profile": "cloud-FreeBSD-ufs-x64-14",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  },
  {
    "name": "FreeBSD: 14-CURRENT (ZFS) (cloud)",
    "profile": "cloud-FreeBSD-zfs-x64-14",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  },
  {
    "name": "FreeBSD: 15-CURRENT (UFS) (cloud)",
    "profile": "cloud-FreeBSD-ufs-x64-15",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  },
  {
    "name": "FreeBSD: 15-CURRENT (ZFS) (cloud)",
    "profile": "cloud-FreeBSD-zfs-x64-15",
    "type": "freebsd",
    "default_jname": "freebsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  },
  {
    "name": "FreeBSD: firestarter 14-CURRENT (UFS) (cloud)",
    "profile": "cloud-firestarter-ufs-x64-14",
    "type": "freebsd",
    "default_jname": "fire",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  },
  {
    "name": "FreePBX: SNG7 (cloud)",
    "profile": "cloud-FreePBX-16-x86_64",
    "type": "linux",
    "default_jname": "pbx",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "GhostBSD: 22.11.22-RELEASE (cloud)",
    "profile": "cloud-GhostBSD-ufs-x64-22",
    "type": "freebsd",
    "default_jname": "ghost",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  },
  {
    "name": "Home Assistant: 8 (cloud)",
    "profile": "cloud-HomeAssistant-8",
    "type": "linux",
    "default_jname": "homeass",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "Kali Linux: 2022 (cloud)",
    "profile": "cloud-Kali-2022-amd64",
    "type": "linux",
    "default_jname": "kali",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "12g",
    "imgsize_min_bytes": 12884901888
  },
  {
    "name": "Kubernetes: 27 (cloud)",
    "profile": "cloud-kubernetes-27",
    "type": "linux",
    "default_jname": "kube",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "2g",
    "imgsize_min_bytes": 2361393152
  },
  {
    "name": "NetBSD: 9.3-RELEASE (cloud)",
    "profile": "cloud-netbsd-x86-9",
    "type": "netbsd",
    "default_jname": "netbsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4096000000
  },
  {
    "name": "OPNSense: 22.7-RELEASE (cloud)",
    "profile": "cloud-OPNSense-22-RELEASE-amd64-22",
    "type": "freebsd",
    "default_jname": "opnsense",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  },
  {
    "name": "OpenBSD: 7.2-RELEASE (cloud)",
    "profile": "cloud-openbsd-x86-72",
    "type": "openbsd",
    "default_jname": "openbsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4096000000
  },
  {
    "name": "OpenBSD: 7.3-RELEASE (cloud)",
    "profile": "cloud-openbsd-x86-7",
    "type": "openbsd",
    "default_jname": "openbsd",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "Oracle Linux: 7.9 (cloud)",
    "profile": "cloud-Oracle-7-x86_64",
    "type": "linux",
    "default_jname": "oracle",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "Oracle Linux: 8.8 (cloud)",
    "profile": "cloud-Oracle-8-x86_64",
    "type": "linux",
    "default_jname": "oracle",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "Oracle Linux: 9.2 (cloud)",
    "profile": "cloud-Oracle-9-x86_64",
    "type": "linux",
    "default_jname": "oracle",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "Parrot OS: 5 (cloud)",
    "profile": "cloud-Parrot-5-amd64",
    "type": "linux",
    "default_jname": "parrot",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "12g",
    "imgsize_min_bytes": 12884901888
  },
  {
    "name": "Rocky Linux: 8.8 (cloud)",
    "profile": "cloud-Rocky-8-x86_64",
    "type": "linux",
    "default_jname": "rocky",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "Rocky Linux: 9.2 (cloud)",
    "profile": "cloud-Rocky-9-x86_64",
    "type": "linux",
    "default_jname": "rocky",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "Ubuntu: 22.04.2 desktop (cloud)",
    "profile": "cloud-ubuntudesktop-amd64-22.04",
    "type": "linux",
    "default_jname": "ubuntu",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "10g",
    "imgsize_min_bytes": 10737418240
  },
  {
    "name": "Ubuntu: 22.04.2 server (cloud)",
    "profile": "cloud-ubuntuserver-amd64-22.04",
    "type": "linux",
    "default_jname": "ubuntu",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "Ubuntu: 23.04 server (cloud)",
    "profile": "cloud-ubuntuserver-amd64-23.04",
    "type": "linux",
    "default_jname": "ubuntu",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "5g",
    "imgsize_min_bytes": 5368709120
  },
  {
    "name": "Windows: Microsoft Windows 10 (russian) (cloud)",
    "profile": "cloud-windows-ru-10_x86_64",
    "type": "windows",
    "default_jname": "windows",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "11g",
    "imgsize_min_bytes": 11811160064
  },
  {
    "name": "XigmaNAS: 13.1.0.5-Beta (cloud)",
    "profile": "cloud-XigmaNAS-13-amd64",
    "type": "freebsd",
    "default_jname": "xigma",
    "imgsize": "0",
    "imgsize_bytes": 0,
    "imgsize_min": "4g",
    "imgsize_min_bytes": 4294967296
  }
]
  ```
</details>
