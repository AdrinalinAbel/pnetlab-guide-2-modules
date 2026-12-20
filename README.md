# pnetlab-guide-2-modules
краткий гайд для копирки
## МОДУЛЬ 1

### 1.1. Hostname (FQDN)
```bash
# ISP
hostnamectl set-hostname isp.au-team.irpo; exec bash
```
```bash
# HQ-RTR
hostnamectl set-hostname hq-rtr.au-team.irpo; exec bash
```
```bash
# HQ-SRV
hostnamectl set-hostname hq-srv.au-team.irpo; exec bash
```
```bash
# HQ-CLI
hostnamectl set-hostname hq-cli.au-team.irpo; exec bash
```
```bash
# BR-RTR
hostnamectl set-hostname br-rtr.au-team.irpo; exec bash
```
```bash
# BR-FW
hostnamectl set-hostname br-fw.au-team.irpo; exec bash
```
```bash
# BR-SRV
hostnamectl set-hostname br-srv.au-team.irpo; exec bash
```

### 1.2. IP Forward + NAT (НА ISP, HQ-RTR, BR-RTR, BR-FW)
```bash
nano /etc/sysctl.d/sysctl.conf
net.ipv4.ip_forward=1
sysctl --system

затем
nano /etc/nftables.conf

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
    chain input { type filter hook input priority filter; }
    chain forward { type filter hook forward priority filter; }
    chain output { type filter hook output priority filter; }
}
EOF
```

### 1.3. Сеть (`/etc/network/interfaces`)

**ISP:**
```bash
nano /etc/network/interfaces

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

post-up nft -f /etc/nftables.conf 

```
### выходим из интерфейсов и пишем:
```bash
systemctl restart networking
```

**HQ-RTR:**
```bash
nano /etc/network/interfaces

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

post-up nft -f /etc/nftables.conf 

systemctl restart networking 
```

**HQ-SRV:**
```bash
nano /etc/network/interfaces

source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 192.168.100.2/27
gateway 192.168.100.1
EOF

systemctl restart networking 
```

**HQ-CLI (временно статика):**
```bash
nano /etc/network/interfaces
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 192.168.200.2/28
gateway 192.168.200.1
EOF

systemctl restart networking 
```

**BR-RTR:**
```bash
nano /etc/network/interfaces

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

post-up nft -f /etc/nftables.conf 

systemctl restart networking 
```

**BR-FW:**
```bash
nano /etc/network/interfaces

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

post-up nft -f /etc/nftables.conf 

systemctl restart networking 
```

**BR-SRV:**
```bash
nano /etc/network/interfaces

source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 172.16.20.2/28
gateway 172.16.20.1
EOF

systemctl restart networking 
```

### 1.4. Пользователи и `sudo`
**HQ-RTR и BR-RTR:**
```bash
adduser net_admin
echo 'net_admin:P@ssw0rd
usermod -aG sudo net_admin
visudo (в конце файла) 
net_admin ALL=(ALL:ALL)    NOPASSWD:ALL
```
**HQ-SRV и BR-SRV:**
```bash
adduser --uid 2027 --disabled-password --gecos "" sshuser
echo 'sshuser:P@ssw0rd
usermod -aG sudo sshuser
visudo (в конце файла) 
sshuser ALL=(ALL:ALL) NOPASSWD:ALL
```

### 1.5. VLAN / OVS (HQ-RTR)
Сначала установим вланы:
```bash
apt install -y openvswitch-switch openssh-server
```
### Далее пишем:
```bash
ovs-vsctl add-br hq-sw
ovs-vsctl add-port hq-sw ens4 tag=100
ovs-vsctl add-port hq-sw ens5 tag=200
ovs-vsctl add-port hq-sw ens6 tag=999
ovs-vsctl add-port hq-sw vlan100 tag=100 -- set interface vlan100 type=internal
ovs-vsctl add-port hq-sw vlan200 tag=200 -- set interface vlan200 type=internal
ovs-vsctl add-port hq-sw vlan999 tag=999 -- set interface vlan999 type=internal
```
переходим в интерфейсы и меняем энсы на вланы добавляя в конце ещё строчку ( с 4 по 6):
```bash
cat << 'EOF' > /etc/network/interfaces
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

post-up nft -f /etc/nftables.conf
post-up ip link set hq-sw up 
```
после чего выходим и рестарт и ребут:
```bash
reboot
```

### 1.6. SSH:2027 (HQ-SRV и BR-SRV)
Установим SSH на обоих устройствах:
```bash
apt update && apt install -y openssh-server
```
Далее переходим в конфиг на обоих устройствах:
```bash
nano /etc/ssh/sshd_config
```
```bash
Port 2027
AllowUsers sshuser
MaxAuthTries 2
Banner /etc/ssh_banner
```
далее пишем:
```bash
nano /etc/ssh_banner

**************************
* Authorized access only *
**************************
```
применить и проверить порт:
```bash
systemctl disable --now ssh.socket 2>/dev/null || true
systemctl enable --now ssh.service && systemctl restart ssh
ss -tlnp | grep 2027
```

### 1.7. GRE-туннель (HQ-RTR и BR-RTR)
Заходим в "nmtui":
**HQ-RTR:**
```bash
nmcli connection add type ip-tunnel con-name gre mode gre ifname tun1 parent ens3 ip-tunnel.local 172.16.1.2 ip-tunnel.remote 172.16.2.2 ip-tunnel.ttl 64 ipv4.method manual ipv4.addresses 10.10.10.1/30
nmcli connection up gre
echo "post-up ip link set tun1 up || true" >> /etc/network/interfaces
systemctl restart networking
```
**BR-RTR:**
```bash
nmcli connection add type ip-tunnel con-name gre mode gre ifname tun1 parent ens3 ip-tunnel.local 172.16.2.2 ip-tunnel.remote 172.16.1.2 ip-tunnel.ttl 64 ipv4.method manual ipv4.addresses 10.10.10.2/30
nmcli connection up gre
echo "post-up ip link set tun1 up || true" >> /etc/network/interfaces
systemctl restart networking
```

### 1.8. OSPF / FRR (HQ-RTR, BR-RTR, BR-FW)
**На всех трёх:**
```bash
apt install -y frr
nano /etc/frr/daemons
sed -i 's/ospfd=no/ospfd=yes 
systemctl enable --now frr && systemctl restart frr
```
**HQ-RTR:**
```bash
vtysh 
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
reboot
```
**BR-RTR:**
```bash
vtysh 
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
reboot
```
**BR-FW:**
```bash
vtysh 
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
reboot
```

### 1.9. DHCP (HQ-RTR → HQ-CLI)
**HQ-RTR:**
установим:
```bash
apt install -y isc-dhcp-server
```
```bash
nano /etc/default/isc-dhcp-server
sed -i 's/^INTERFACESv4=.*/INTERFACESv4="vlan200"/' 
```
далее:
```bash
nano /etc/dhcp/dhcpd.conf

option domain-name "au-team.irpo";
option domain-name-servers 192.168.100.2;
default-lease-time 600;
max-lease-time 7200;
ddns-update-style none;
authoritative;

subnet 192.168.200.0 netmask 255.255.255.240 {
  range 192.168.200.2 192.168.200.14;
  option routers 192.168.200.1;
}

host hq-cli {
  option dhcp-client-identifier "hq-cli";
  fixed-address 192.168.200.5;
}
```
выходим и рестарт:
```bash
systemctl restart isc-dhcp-server
```

**HQ-CLI:**
на него установим клиента:
```bash
apt install -y isc-dhcp-client
```
после переходим в интерфейс:
```bash
/etc/network/interfaces
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback
auto ens3
iface ens3 inet dhcp
```
Выходим и перевзодим в /etc/dhcp/dhclient.conf и разкомендим строчку:
```bash
nano /etc/dhcp/dhclient.conf
echo 'send dhcp-client-identifier "hq-cli";
```
выход и рестарт:
```bash
systemctl restart networking && ip -br a
```

### 1.10. DNS `dnsmasq` (HQ-SRV) + Часовой пояс
**HQ-SRV:**
Устанавливаем dnsmasq:
```bash
apt install -y dnsmasq
```
далее переходим в конфиг:
```bash
nano /etc/dnsmasq.conf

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
```
В nano /etc/resolv.conf на HQ-SRV сменить nameserver на 127.0.0.1
```bash
nano /etc/resolv.conf
nameserver 127.0.0.1" 

systemctl restart dnsmasq
```
На всех устройствах, кроме ISP и HQ-SRV, в nano /etc/resolv.conf указать
nameserver 192.168.100.2:

```bash
nano /etc/resolv.conf
nameserver 192.168.100.2
```
Проверить ping hq-srv.au-team.irpo со всех узлов

**НА ВСЕХ УСТРОЙСТВАХ (Часовой пояс):**
```bash
timedatectl set-timezone Asia/Krasnoyarsk
```

---

## МОДУЛЬ 2

### 2.1. Samba AD DC (BR-SRV) и ввод HQ-CLI
**BR-SRV:**
Качаем samba samba-ad-provision:
```bash
apt install -y samba smbclient winbind libnss-winbind krb5-user net-tools samba-ad-provision
```
При установке krb5-user нужно будет ответить на следующие запросы:

<img width="970" height="694" alt="image" src="https://github.com/user-attachments/assets/ee607633-3443-4ac5-9c6d-12a800deafd7" />

Удаляем конфигурацию samba по умолчанию
```bash
mv /etc/samba/smb.conf /etc/samba/smb.conf.bak
```

Останавливаем службы перед созданием домена:
```bash
systemctl stop smbd nmbd winbind
systemctl stop samba-ad-dc
```

Создаем домен. Везде нажимаем [ENTER] до пункта Administrator. Пароль
P@ssw0rd:
```bash
samba-tool domain provision --use-rfc2307 --interactive
```

Настройка политик паролей (мин. длина 8, блокировка после 5 попыток, сброс
счетчика через 30 мин):
```bash
samba-tool domain passwordsettings set --min-pwd-length=8 --account-lockout-threshold=5 --account-lockout-duration=0 --reset-account-lockout-after=30
```

Запуск служб Samba:
```bash
systemctl start smbd nmbd winbind
systemctl start samba-ad-dc
```

Копирование сгенерированного конфига Kerberos:
```bash
cp /var/lib/samba/private/krb5.conf /etc/krb5.conf
```
Создаем группу hq:

```bash
samba-tool group add hq
```

Создаем пользователей:
```bash
 samba-tool user create hquseri P@ssw0rd
 samba-tool user create hquser2 P@ssw0rd
 samba-tool user create hquser3 P@ssw0rd
 samba-tool user create hquser4 P@ssw0rd
 samba-tool user create hquser5 P@ssw0rd
 ```
 
 Добавляем их в группу hq:
 ```bash
 samba-tool group addmembers hq hquser1
 samba-tool group addmembers hq hquser2
 samba-tool group addmembers hq hquser3
 samba-tool group addmembers hq hquser4
 samba-tool group addmembers hq hquser5
```

**HQ-CLI:**
```bash
DEBIAN_FRONTEND=noninteractive apt install -y realmd sssd sssd-tools libnss-sss libpam-sss adcli packagekit krb5-user samba-common
```

Присоединяем машину к домену:
```bash
realm join -U administrator au-team.irpo
P@ssw0rd
```

Включаем автоматическое создание домашних каталогов:
```bash
pam-auth-update --enable mkhomedir
```

Разрешаем вход всем пользователям по умолчанию:
```bash
realm permit --all
```
Настраиваем права sudo для пользователей группы hq:
```bash
nano /etc/sudoers.d/hq-users
%hq@au-team.irpo    ALL=(ALL)    /usr/bin/cat, /usr/bin/grep, /usr/bin/id 
```

Проверяем вход под пользователем домена и работу прав sudo:
```bash
su - hquser1@au-team.irpo
sudo id
пароль P@ssw0rd
```

### 2.2. Chrony
установим Chrony на ISP, HQ-SRV, HQ-CLI, BR-RTR, BR-SRV:
```bash
apt install -y chrony
```

**ISP:**
Закомментируем pool, чтобы chrony не обращался к лишним серверам:
```bash
nano /etc/chrony/chrony.conf
#pool 2.debian.pool.ntp.org iburst
```

В конце файла напишем:
```bash
server ntp1.vniiftri.ru iburst prefer minstratum 5
local stratum 5
allow 0.0.0.0/0
```

Перезагружаем chrony:
```bash
systemctl restart chronyd
```

Проверка 
```bash
chronyc sources
```

**HQ-SRV и HQ-CLI:**
```bash
nano /etc/chrony/chrony.conf
```

Закомментировать pool
В конце файла написать: 
```bash
server 172.16.1.1 iburst
```
выход:
```bash
systemctl restart chronydf
chronyc sources
```

**BR-RTR и BR-SRV:**
```bash
nano /etc/chrony/chrony.conf
```
Закомментировать pool
В конце файла написать:
```bash
server 172.16.2.1 iburst
```
выход:
```bash
systemctl restart chronyd 
chronyc sources
```

### 2.3. Ansible (BR-SRV)

**На HQ-CLI, BR-FW и BR-RTR установите openssh-server:**
```bash
apt install -y openssh-server
```

На HQ-CLI и BR-FW создайте пользователя sshuser, выдайте права sudo
```bash
adduser --uid 2027 sshuser
usermod -aG sudo sshuser
visudo
sshuser ALL=(ALL:ALL) NOPASSWD:ALL
```

**На BR-SRV:**
```bash
apt install -y ansible sshpass
```

Создаем рабочий каталог ansible:
```bash
mkdir -p /etc/ansible
```

Выключаем запрос на подтверждение подключения по SSH:
```bash
nano /etc/ansible/ansible.cfg
[defaults]
host_key_checking=False
```

Создаем файл инвентаря:
```bash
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
```

Выходим из файла, проврека:
```bash
ansible all -m ping
```

### 2.4. Docker (BR-SRV)
качаем:
```bash
apt install -y docker.io docker-compose
```

Скачиваем образ Additional.iso и извлекаем его в /root с помощью Xarchiver:
```bash
wget http://192.168.227.92:8081/Additional.iso
(http://192.168.227.92:8081/Additional.iso) -O /root/Additional.is
# Извлечь Additional.iso в /root/Additional
```

Загружаем локальные Docker-образы из tar-архивов в хранилище Docker:
```bash
docker image load -i /root/Additional/docker/site_latest.tar
docker image load -i /root/Additional/docker/mariadb_latest.tar
```
Проверяем, что образы успешно загрузились:
```bash
docker images
```

Создаем директорию для проекта и переходим в нее:
```bash
mkdir -p /root/testapp 
cd /root/testapp
```

Копируем файл конфигурации из папки Additional в текущую /root/testapp:
```bash
cp /root/Additional/compose.yaml /root/testapp/
```

Запускаем контейнеры в фоновом режиме (-d)
```bash
docker compose up -d 
```
Проверяем, что контейнеры запущены и работают:
```bash
docker ps
```
На HQ-CLI для проверки вводим в браузере http://172.16.20.2:8080:

### 2.5. Apache + MariaDB + PHP (HQ-SRV)
```bash
apt install -y apache2 mariadb-server mariadb-client php8.4 php8.4-mysqli
```

Скачиваем образ Additional.iso и извлекаем его в /root с помощью Xarchiver:
```bash
wget http://192.168.227.92:8081/Additional.iso
(http://192.168.227.92:8081/Additional.iso) -O /root/Additional.iso
# Извлечь Additional.iso в /root/Additional
```
Копируем файл с дампом во временную папку /tmp:
```bash
cp /root/Additional/web/dump.sql /tmp/
```

Запускаем консольный клиент MariaDB от имени администратора:
```bash
mysql -u root 
```

Внутри консоли MySQL выполняем по очереди:
```bash
CREATE DATABASE webdb;
CREATE USER 'web'@'localhost' IDENTIFIED BY 'P@ssw0rd';
GRANT ALL PRIVILEGES ON webdb.* TO 'web'@'localhost'; 
FLUSH PRIVILEGES;"
exit
```

Импортируем таблицы и данные из файла dump.sql в базу webdb:
```bash
mysql -u root webdb < /tmp/dump.sql
```

Создаем корневой каталог для веб-сервера Apache:
```bash
mkdir -p /var/www/html
```

Копируем главный файл сайта и (логотип) в папку веб-сервера:
```bash
cp /root/Additional/web/index.php /var/www/html
cp /root/Additional/web/logo.png /var/www/html
```

Меняем владельца файлов на пользователя www-data (от его имени работает
Apache) и выставляем права на чтение и выполнение:
```bash
chown -R www-data:www-data /var/www/html
chmod -R 755 /var/www/html
```

Удаляем стандартную страницу-заглушку Apache, чтобы она не перекрывала
index.php:
```bash
rm -f /var/www/html/index.html
```

Открываем файл и прописываем правильные переменные подключения к БД:
```bash
nano /var/www/html/index.php
<?php
$servername = "localhost";
$username = "web";
$password = "P@ssw0rd";
$dbname = "webdb";
```

Перезапускаем службу Apache для применения изменений:
```bash
systemctl restart apache2
```
На HQ-CLI открываем браузер и вводим IP-адрес HQ-SRV: http://192.168.100.2/:

### 2.6. Проброс портов DNAT (HQ-RTR и BR-RTR)
**HQ-RTR:**
```bash
nano /etc/nftables.conf

#!/usr/sbin/nft -f
flush ruleset
table ip nat {
    chain prerouting {
        type nat hook prerouting priority 0; policy accept;
        iifname "ens3" tcp dport 8080 dnat to 192.168.100.2:80
        iifname "ens3" tcp dport 2027 dnat to 192.168.100.2:2027
    }
    chain postrouting {
        type nat hook postrouting priority 100; policy accept;
        meta l4proto { gre, ipip, ospf } counter return
        masquerade
    }
}
EOF
systemctl restart nftables
```

**BR-RTR:**
```bash
cat << 'EOF' > /etc/nftables.conf
#!/usr/sbin/nft -f
flush ruleset
table ip nat {
    chain prerouting {
        type nat hook prerouting priority 0; policy accept;
        iifname "ens3" tcp dport 8080 dnat to 172.16.20.2:8080
        iifname "ens3" tcp dport 2027 dnat to 172.16.20.2:2027
    }
    chain postrouting {
        type nat hook postrouting priority 100; policy accept;
        meta l4proto { gre, ipip, ospf } counter return
        masquerade
    }
}
EOF
systemctl restart nftables
```
Проверяем. На ISP:
```bash
ssh sshuser@172.16.1.2 -p 2027
ssh sshuser@172.16.2.2 -p 2027
```

Проброс портов до SSH работает. Проверяем доступность веб-сайтов.
В браузере:
http://172.16.1.2:8080
http://172.16.2.2:8080

### 2.7. Яндекс Браузер (HQ-CLI)
```bash
apt install -y /root/Yandex.deb
yandex-browser-stable --no-sandbox
```

