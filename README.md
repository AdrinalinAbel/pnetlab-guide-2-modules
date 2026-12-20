# pnetlab-guide-2-modules
краткий гайд для копирки
0. Развёртывание стенда и подготовка (НА ВСЕХ УСТРОЙСТВАХ)
Схема в PNETLab (все ВМ — Debian 13, 1 CPU, 1024 RAM):

Net: cloud_nat
ISP: 3 Ethernet (e0 → Net, e1 → HQ-RTR, e2 → BR-RTR)
HQ-RTR: 4 Ethernet (e0 → ISP, e1 → HQ-SRV, e2 → HQ-CLI, e3 → резерв VLAN 999)
BR-RTR: 2 Ethernet (e0 → ISP, e1 → BR-FW)
BR-FW: 2 Ethernet (e0 → BR-RTR, e1 → BR-SRV)
HQ-SRV, HQ-CLI, BR-SRV: по 1 Ethernet
Вход: root / Test123.

Зачем отключать CD-ROM: Debian по умолчанию пытается ставить пакеты с установочного диска (.iso), которого уже нет. Отключаем его, чтобы apt качал пакеты из интернета.

nano /etc/apt/sources.list
Поставь # в самом начале первой строки (#deb cdrom:...). Сохрани: Ctrl+X, y, Enter. Затем обнови списки пакетов:

apt update
(Если нет интернета на этапе подготовки, пропиши nameserver 8.8.8.8 в nano /etc/resolv.conf.)

МОДУЛЬ 1. НАСТРОЙКА СЕТЕВОЙ ИНФРАСТРУКТУРЫ
1.1. Полные доменные имена (FQDN)
Зачем: каждое устройство в корпоративной сети должно иметь уникальное полное доменное имя. exec bash сразу обновляет приглашение в терминале без перезагрузки.

# ISP
hostnamectl set-hostname isp.au-team.irpo; exec bash
# HQ-RTR
hostnamectl set-hostname hq-rtr.au-team.irpo; exec bash
# HQ-SRV
hostnamectl set-hostname hq-srv.au-team.irpo; exec bash
# HQ-CLI
hostnamectl set-hostname hq-cli.au-team.irpo; exec bash
# BR-RTR
hostnamectl set-hostname br-rtr.au-team.irpo; exec bash
# BR-FW
hostnamectl set-hostname br-fw.au-team.irpo; exec bash
# BR-SRV
hostnamectl set-hostname br-srv.au-team.irpo; exec bash
1.2. Таблица IP-адресации
Устройство	Интерфейс и IP-адрес	Шлюз	Назначение
ISP	ens3 (DHCP), ens4 (172.16.1.1/28), ens5 (172.16.2.1/28)	DHCP	Интернет / стыки с офисами
HQ-RTR	ens3 (172.16.1.2/28), vlan100 (192.168.100.1/27), vlan200 (192.168.200.1/28), vlan999 (192.168.99.1/29)	172.16.1.1	Роутер HQ (маски /27 ≤ 32, /28 ≤ 16, /29 ≤ 8)
HQ-SRV	ens3 (192.168.100.2/27)	192.168.100.1	Сервер HQ (VLAN 100)
HQ-CLI	ens3 (временно 192.168.200.2/28, затем DHCP → 192.168.200.5/28)	192.168.200.1	Клиент HQ (VLAN 200)
BR-RTR	ens3 (172.16.2.2/28), ens4 (172.16.10.1/30)	172.16.2.1	Роутер BR (маска /30 — минимальная)
BR-FW	ens3 (172.16.10.2/30), ens4 (172.16.20.1/28)	172.16.10.1	Межсетевой экран филиала
BR-SRV	ens3 (172.16.20.2/28)	172.16.20.1	Сервер BR
1.3. Форвардинг и динамический NAT (ISP, HQ-RTR, BR-RTR, BR-FW)
Зачем:

net.ipv4.ip_forward=1 разрешает Linux пересылать пакеты между своими сетевыми интерфейсами (без него маршрутизатор не работает).
nftables с правилом masquerade подменяет локальные IP на адрес внешнего интерфейса (выход в интернет), а meta l4proto { gre, ipip, ospf } counter return защищает туннель и OSPF от NAT.
Выполнить на ISP, HQ-RTR, BR-RTR и BR-FW:

nano /etc/sysctl.d/sysctl.conf
Вставить:

net.ipv4.ip_forward=1
Применить:

sysctl --system
Открыть конфиг межсетевого экрана:

nano /etc/nftables.conf
Привести к виду:

#!/usr/sbin/nft -f

flush ruleset

table ip nat {
    chain postrouting {
        type nat hook postrouting priority 100; policy accept;
        meta l4proto { gre, ipip, ospf } counter return
        masquerade
    }
}

table inet filter {
    chain input {
        type filter hook input priority filter;
    }
    chain forward {
        type filter hook forward priority filter;
    }
    chain output {
        type filter hook output priority filter;
    }
}
1.4. Настройка сети (/etc/network/interfaces)
Теория: auto включает интерфейс при старте; iface ... inet dhcp/static задаёт режим; gateway — адрес шлюза; post-up запускает команду сразу после поднятия сети (применяет nftables).

Открываем на каждом узле:

nano /etc/network/interfaces
ISP:

source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet dhcp

auto ens4
iface ens4 inet static
address 172.16.1.1/28

auto ens5
iface ens5 inet static
address 172.16.2.1/28

post-up nft -f /etc/nftables.conf || true
HQ-RTR (временно до настройки VLAN):

source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 172.16.1.2/28
gateway 172.16.1.1

auto ens4
iface ens4 inet static
address 192.168.100.1/27

auto ens5
iface ens5 inet static
address 192.168.200.1/28

auto ens6
iface ens6 inet static
address 192.168.99.1/29

post-up nft -f /etc/nftables.conf || true
HQ-SRV:

source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 192.168.100.2/27
gateway 192.168.100.1
HQ-CLI (временно статика до DHCP):

source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 192.168.200.2/28
gateway 192.168.200.1
BR-RTR:

source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 172.16.2.2/28
gateway 172.16.2.1

auto ens4
iface ens4 inet static
address 172.16.10.1/30

post-up nft -f /etc/nftables.conf || true
BR-FW:

source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 172.16.10.2/30
gateway 172.16.10.1

auto ens4
iface ens4 inet static
address 172.16.20.1/28

post-up nft -f /etc/nftables.conf || true
BR-SRV:

source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 172.16.20.2/28
gateway 172.16.20.1
Применить и проверить на каждом узле:

systemctl restart networking
ip -br a
ping -c 3 8.8.8.8
(Если адреса слетают: systemctl restart NetworkManager && systemctl restart networking или reboot.)

1.5. Локальные учётные записи и беспарольный sudo
Зачем: работа под root небезопасна; создаём админских пользователей с повышением прав без пароля (NOPASSWD:ALL). Если ошибся — удали через userdel <имя> и rm -r /home/<имя>.

На HQ-RTR и BR-RTR (пароль P@ssw0rd, остальные поля — Enter):

adduser net_admin
usermod -aG sudo net_admin
visudo
Добавить в конец файла:

net_admin ALL=(ALL:ALL) NOPASSWD:ALL
На HQ-SRV и BR-SRV (UID 2027, пароль P@ssw0rd):

adduser --uid 2027 sshuser
usermod -aG sudo sshuser
visudo
Добавить в конец файла:

sshuser ALL=(ALL:ALL) NOPASSWD:ALL
Проверка: su - sshuser → sudo -i (пароль не должен запрашиваться).

1.6. Коммутация VLAN на HQ-RTR (Open vSwitch)
Зачем: разделяем трафик серверов (VLAN 100), клиентов (VLAN 200) и управления (VLAN 999) на уровне L2 с помощью виртуального коммутатора hq-sw и внутренних L3-интерфейсов (type=internal).

# На HQ-RTR
apt install -y openvswitch-switch openssh-server
ovs-vsctl add-br hq-sw
ovs-vsctl add-port hq-sw ens4 tag=100
ovs-vsctl add-port hq-sw ens5 tag=200
ovs-vsctl add-port hq-sw ens6 tag=999
ovs-vsctl add-port hq-sw vlan100 tag=100 -- set interface vlan100 type=internal
ovs-vsctl add-port hq-sw vlan200 tag=200 -- set interface vlan200 type=internal
ovs-vsctl add-port hq-sw vlan999 tag=999 -- set interface vlan999 type=internal
Меняем физические интерфейсы ens4/5/6 на vlan100/200/999:

nano /etc/network/interfaces
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 172.16.1.2/28
gateway 172.16.1.1

auto vlan100
iface vlan100 inet static
address 192.168.100.1/27

auto vlan200
iface vlan200 inet static
address 192.168.200.1/28

auto vlan999
iface vlan999 inet static
address 192.168.99.1/29

post-up nft -f /etc/nftables.conf || true
post-up ip link set hq-sw up || true
Обязательно перезагружаем HQ-RTR, чтобы IP не задвоились на ens4/5/6:

reboot
Проверка после перезагрузки: ip -br a, ping -c 3 192.168.100.2, а с HQ-SRV: ssh net_admin@192.168.99.1.

1.7. Безопасный SSH (HQ-SRV и BR-SRV)
Зачем: переносим SSH со стандартного порта 22 на 2027, пускаем только sshuser, ограничиваем до 2 попыток и выводим предупреждающий баннер. В Debian 13 отключаем ssh.socket, иначе порт 2027 проигнорируется.

# Выполнить на HQ-SRV и BR-SRV
apt update && apt install -y openssh-server
nano /etc/ssh/sshd_config
Раскомментировать / добавить вверху файла:

Port 2027
AllowUsers sshuser
MaxAuthTries 2
Banner /etc/ssh_banner
Создать баннер:

nano /etc/ssh_banner
**************************
* Authorized access only *
**************************
Применить и проверить порт 2027:

systemctl disable --now ssh.socket 2>/dev/null || true
systemctl enable --now ssh.service
systemctl restart ssh
ss -tlnp | grep 2027
Проверка с HQ-CLI: ssh sshuser@192.168.100.2 -p 2027.

1.8. GRE-туннель (HQ-RTR и BR-RTR)
Зачем: GRE инкапсулирует локальные пакеты и OSPF поверх сети провайдера (ISP), соединяя два офиса в единую сеть 10.10.10.0/30. TTL=64 предотвращает зацикливание пакетов.

Запускаем на HQ-RTR и BR-RTR:

nmtui
Редактировать подключение → Добавить → Туннель IP:

HQ-RTR: Имя профиля gre, Устройство tun1, Режим GRE, Родительский ens3, Локальный 172.16.1.2, Удалённый 172.16.2.2, IPv4 (Вручную): 10.10.10.1/30.
BR-RTR: Имя профиля gre, Устройство tun1, Режим GRE, Родительский ens3, Локальный 172.16.2.2, Удалённый 172.16.1.2, IPv4 (Вручную): 10.10.10.2/30.
На обоих роутерах добавляем в конец nano /etc/network/interfaces:

post-up ip link set tun1 up || true
Фиксируем TTL и перезапускаем сеть:

nmcli connection modify gre ip-tunnel.ttl 64
systemctl restart networking
Проверка: с HQ-RTR ping -c 3 10.10.10.2, с BR-RTR ping -c 3 10.10.10.1.

1.9. Динамическая маршрутизация OSPF — FRR (HQ-RTR, BR-RTR, BR-FW)
Зачем: OSPF (протокол состояния канала) автоматически обменивается маршрутами между офисами HQ и BR через туннель tun1. Пароль P@ssw0rd защищается хешем MD5.

На всех трёх устройствах (HQ-RTR, BR-RTR, BR-FW):

apt install -y frr
nano /etc/frr/daemons
Изменить ospfd=no на ospfd=yes. Затем:

systemctl enable --now frr
systemctl restart frr
vtysh
Внутри vtysh на HQ-RTR:

conf t
int tun1
 ip ospf message-digest-key 1 md5 P@ssw0rd
 exit
router ospf
 router-id 1.1.1.1
 area 0 authentication message-digest
 network 10.10.10.0/30 area 0
 network 192.168.100.0/27 area 0
 network 192.168.200.0/28 area 0
 network 192.168.99.0/29 area 0
 exit
exit
wr
exit
Внутри vtysh на BR-RTR:

conf t
int tun1
 ip ospf message-digest-key 1 md5 P@ssw0rd
 exit
int ens4
 ip ospf message-digest-key 1 md5 P@ssw0rd
 exit
router ospf
 router-id 2.2.2.2
 area 0 authentication message-digest
 network 10.10.10.0/30 area 0
 network 172.16.10.0/30 area 0
 exit
exit
wr
exit
Внутри vtysh на BR-FW:

conf t
int ens3
 ip ospf message-digest-key 1 md5 P@ssw0rd
 exit
router ospf
 router-id 3.3.3.3
 area 0 authentication message-digest
 network 172.16.10.0/30 area 0
 network 172.16.20.0/28 area 0
 exit
exit
wr
exit
Перезагружаем все три устройства (reboot) и проверяем соседство (должен быть статус Full):

vtysh -c "show ip ospf neighbor"
(Если OSPF не поднялся: systemctl restart NetworkManager && sleep 3 && systemctl restart frr.)

1.10. DHCP-сервер (HQ-RTR) и клиент (HQ-CLI)
Зачем: автоматическая выдача IP, шлюза и DNS для HQ-CLI с резервацией постоянного адреса 192.168.200.5 по dhcp-client-identifier.

На HQ-RTR:

apt install -y isc-dhcp-server
nano /etc/default/isc-dhcp-server
Прописать: INTERFACESv4="vlan200".

Открыть конфиг DHCP:

nano /etc/dhcp/dhcpd.conf
Задать домен/DNS, раскомментировать authoritative; и добавить в конец:

option domain-name "au-team.irpo";
option domain-name-servers 192.168.100.2;
authoritative;

subnet 192.168.200.0 netmask 255.255.255.240 {
  range 192.168.200.2 192.168.200.14;
  option routers 192.168.200.1;
}

host hq-cli {
  option dhcp-client-identifier "hq-cli";
  fixed-address 192.168.200.5;
}
Перезапустить: systemctl restart isc-dhcp-server.

На HQ-CLI:

apt install -y isc-dhcp-client
nano /etc/network/interfaces
Заменить статику на:

auto ens3
iface ens3 inet dhcp
Задать идентификатор клиента:

nano /etc/dhcp/dhclient.conf
Добавить строку:

send dhcp-client-identifier "hq-cli";
Перезапустить сеть: systemctl restart networking (если получит 2 IP — удали проводное подключение в nmtui).

1.11. DNS-сервер dnsmasq (HQ-SRV)
Зачем: сопоставляет имена узлов и IP-адреса (A и PTR записи), пересылает внешние запросы на 8.8.8.8, а SRV-запросы Active Directory — на контроллер домена BR-SRV (172.16.20.2).

# На HQ-SRV
apt install -y dnsmasq
nano /etc/dnsmasq.conf
Вставить:

interface=ens3
domain=au-team.irpo
server=8.8.8.8
listen-address=192.168.100.2
no-resolv
no-hosts
server=/au-team.irpo/172.16.20.2

address=/hq-rtr.au-team.irpo/192.168.100.1
address=/hq-srv.au-team.irpo/192.168.100.2
address=/hq-cli.au-team.irpo/192.168.200.5
address=/br-rtr.au-team.irpo/172.16.10.1
address=/br-fw.au-team.irpo/172.16.20.1
address=/br-srv.au-team.irpo/172.16.20.2
address=/docker.au-team.irpo/172.16.2.1
address=/web.au-team.irpo/172.16.1.1

ptr-record=2.100.168.192.in-addr.arpa,hq-srv.au-team.irpo
ptr-record=2.20.16.172.in-addr.arpa,br-srv.au-team.irpo
На HQ-SRV в nano /etc/resolv.conf поставить nameserver 127.0.0.1 и перезапустить:

systemctl restart dnsmasq
На HQ-RTR, HQ-CLI, BR-RTR, BR-FW, BR-SRV в nano /etc/resolv.conf указать:

nameserver 192.168.100.2
Проверка: ping -c 2 hq-srv.au-team.irpo.

1.12. Часовой пояс (НА ВСЕХ УСТРОЙСТВАХ)
timedatectl set-timezone Asia/Krasnoyarsk
timedatectl
МОДУЛЬ 2. ОРГАНИЗАЦИЯ СЕТЕВОГО АДМИНИСТРИРОВАНИЯ
2.1. Контроллер домена Samba AD DC (BR-SRV) и ввод HQ-CLI
Зачем: централизованное управление пользователями, паролями и правами через Active Directory. Пакет samba-ad-provision обязателен в Debian 13 (содержит схему AD). Домен разворачиваем неинтерактивной командой с явным --realm=AU-TEAM.IRPO, чтобы не ловить ошибку No realm set! при вставке.

На BR-SRV (убедись, что в /etc/resolv.conf стоит nameserver 192.168.100.2!):

# Ставим пакеты (DEBIAN_FRONTEND=noninteractive пропускает синие окна Kerberos):
DEBIAN_FRONTEND=noninteractive apt install -y samba smbclient winbind libnss-winbind krb5-user net-tools samba-ad-provision

# Останавливаем службы, удаляем дефолтный smb.conf и разворачиваем домен:
systemctl stop smbd nmbd winbind samba-ad-dc 2>/dev/null || true
rm -f /etc/samba/smb.conf
samba-tool domain provision --use-rfc2307 --realm=AU-TEAM.IRPO --domain=AU-TEAM --server-role=dc --dns-backend=SAMBA_INTERNAL --option="dns forwarder = 192.168.100.2" --adminpass='P@ssw0rd'

# Копируем сгенерированный конфиг Kerberos и запускаем службы контроллера домена:
cp -f /var/lib/samba/private/krb5.conf /etc/krb5.conf
systemctl unmask samba-ad-dc 2>/dev/null || true
systemctl enable --now samba-ad-dc
systemctl restart smbd nmbd winbind samba-ad-dc
Политика паролей (мин. 8 символов, блокировка после 5 попыток, сброс счётчика через 30 мин), создание группы hq и 5 пользователей:

samba-tool domain passwordsettings set --min-pwd-length=8 --account-lockout-threshold=5 --account-lockout-duration=0 --reset-account-lockout-after=30
samba-tool group add hq
for i in 1 2 3 4 5; do
  samba-tool user create hquser$i 'P@ssw0rd'
  samba-tool group addmembers hq hquser$i
done
# Проверка:
samba-tool group listmembers hq
На HQ-CLI (ввод машины в домен, автосоздание /home и ограниченный sudo для группы hq):

DEBIAN_FRONTEND=noninteractive apt install -y realmd sssd sssd-tools libnss-sss libpam-sss adcli packagekit krb5-user samba-common
echo 'P@ssw0rd' | realm join -U administrator au-team.irpo
pam-auth-update --enable mkhomedir
realm permit --all
nano /etc/sudoers.d/hq-users
Вставить в файл (знак % в начале обязателен для группы!):

%hq@au-team.irpo ALL=(ALL) /usr/bin/cat, /usr/bin/grep, /usr/bin/id
Выставить правильные права на файл sudoers и проверить вход:

chmod 440 /etc/sudoers.d/hq-users
su - hquser1@au-team.irpo
# Внутри выполнить: sudo id
2.2. Служба сетевого времени Chrony
Зачем: синхронизация часов всех узлов (критично для Kerberos и логов). ISP раздаёт время со стратумом 5.

Устанавливаем apt install -y chrony на ISP, HQ-SRV, HQ-CLI, BR-RTR, BR-SRV. Везде открываем nano /etc/chrony/chrony.conf, комментируем #pool ... и добавляем в конец:

ISP:
server ntp1.vniiftri.ru iburst prefer minstratum 5
local stratum 5
allow 0.0.0.0/0
HQ-SRV и HQ-CLI: server 172.16.1.1 iburst
BR-RTR и BR-SRV: server 172.16.2.1 iburst
Везде перезапускаем и проверяем (^* означает активную синхронизацию):

systemctl restart chronyd
chronyc sources
2.3. Ansible (BR-SRV)
Зачем: централизованное управление и автоматизация без агентов по SSH.

Предварительно поставь openssh-server на HQ-CLI, BR-FW, BR-RTR и создай sshuser с sudo на HQ-CLI и BR-FW.

На BR-SRV:

apt install -y ansible sshpass
mkdir -p /etc/ansible
nano /etc/ansible/ansible.cfg
Вставить:

[defaults]
host_key_checking=False
Создать инвентарь:

nano /etc/ansible/hosts
[all]
hq-rtr ansible_host=192.168.100.1 ansible_user=net_admin ansible_password=P@ssw0rd
hq-srv ansible_host=192.168.100.2 ansible_user=sshuser ansible_password=P@ssw0rd ansible_port=2027
hq-cli ansible_host=192.168.200.5 ansible_user=sshuser ansible_password=P@ssw0rd
br-rtr ansible_host=172.16.10.1 ansible_user=net_admin ansible_password=P@ssw0rd
br-fw ansible_host=172.16.10.2 ansible_user=sshuser ansible_password=P@ssw0rd

[all:vars]
ansible_python_interpreter=/usr/bin/python3.13
ansible_become_password=P@ssw0rd
Проверка: ansible all -m ping.

2.4. Веб-приложение в Docker (BR-SRV)
Зачем: запуск изолированного стека (сайт + MariaDB) из готовых локальных образов на порту 8080.

# На BR-SRV
apt install -y docker.io docker-compose
wget http://192.168.227.92:8081/Additional.iso
# Извлечь Additional.iso в /root/Additional (через Xarchiver)
docker image load -i /root/Additional/docker/site_latest.tar
docker image load -i /root/Additional/docker/mariadb_latest.tar
docker images
mkdir -p /root/testapp && cd /root/testapp
cp /root/Additional/compose.yaml /root/testapp/
docker compose up -d
docker ps
Проверка с HQ-CLI в браузере: http://172.16.20.2:8080.

2.5. Веб-приложение Apache + MariaDB + PHP (HQ-SRV)
Зачем: классический LAMP-стек (Apache отдаёт PHP-страницу, MariaDB хранит таблицу сотрудников).

# На HQ-SRV
apt install -y apache2 mariadb-server mariadb-client php8.4 php8.4-mysqli
wget [http://192.168.227.92:8081/Additional.iso](http://192.168.227.92:8081/Additional.iso)
# Извлечь Additional.iso в /root/Additional
cp /root/Additional/web/dump.sql /tmp/
mysql -u root
Внутри консоли MariaDB:

CREATE DATABASE webdb;
CREATE USER 'web'@'localhost' IDENTIFIED BY 'P@ssw0rd';
GRANT ALL PRIVILEGES ON webdb.* TO 'web'@'localhost';
FLUSH PRIVILEGES;
EXIT;
Импорт дампа и копирование сайта:

mysql -u root webdb < /tmp/dump.sql
mkdir -p /var/www/html
cp /root/Additional/web/index.php /root/Additional/web/logo.png /var/www/html/
chown -R www-data:www-data /var/www/html
chmod -R 755 /var/www/html
rm -f /var/www/html/index.html
nano /var/www/html/index.php
Указать параметры БД: $servername = "localhost";, $username = "web";, $password = "P@ssw0rd";, $dbname = "webdb";.

systemctl restart apache2
Проверка с HQ-CLI: http://192.168.100.2/.

2.6. Статический проброс портов DNAT (HQ-RTR и BR-RTR)
Зачем: открываем доступ извне (со стороны ISP) к внутренним веб-приложениям (порт 8080) и SSH серверов (порт 2027).

Открываем nano /etc/nftables.conf и добавляем chain prerouting внутрь table ip nat { ... }:

HQ-RTR:
    chain prerouting {
        type nat hook prerouting priority 0; policy accept;
        iifname "ens3" tcp dport 8080 dnat to 192.168.100.2:80
        iifname "ens3" tcp dport 2027 dnat to 192.168.100.2:2027
    }
BR-RTR:
    chain prerouting {
        type nat hook prerouting priority 0; policy accept;
        iifname "ens3" tcp dport 8080 dnat to 172.16.20.2:8080
        iifname "ens3" tcp dport 2027 dnat to 172.16.20.2:2027
    }
На обоих роутерах: systemctl restart nftables.
Проверка с ISP: ssh sshuser@172.16.1.2 -p 2027 и ssh sshuser@172.16.2.2 -p 2027.

2.7. Яндекс Браузер (HQ-CLI)
Скачать Yandex.deb в /root:

apt install -y ./Yandex.deb
yandex-browser-stable --no-sandbox
