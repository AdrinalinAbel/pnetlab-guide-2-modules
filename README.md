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
echo "net.ipv4.ip_forward=1" > /etc/sysctl.d/sysctl.conf
sysctl --system

cat << 'EOF' > /etc/nftables.conf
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
cat << 'EOF' > /etc/network/interfaces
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
EOF
systemctl restart networking && ip -br a
```

**HQ-RTR:**
```bash
cat << 'EOF' > /etc/network/interfaces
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
EOF
systemctl restart networking && ip -br a
```

**HQ-SRV:**
```bash
cat << 'EOF' > /etc/network/interfaces
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 192.168.100.2/27
gateway 192.168.100.1
EOF
systemctl restart networking && ip -br a
```

**HQ-CLI (временно статика):**
```bash
cat << 'EOF' > /etc/network/interfaces
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 192.168.200.2/28
gateway 192.168.200.1
EOF
systemctl restart networking && ip -br a
```

**BR-RTR:**
```bash
cat << 'EOF' > /etc/network/interfaces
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
EOF
systemctl restart networking && ip -br a
```

**BR-FW:**
```bash
cat << 'EOF' > /etc/network/interfaces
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
EOF
systemctl restart networking && ip -br a
```

**BR-SRV:**
```bash
cat << 'EOF' > /etc/network/interfaces
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 172.16.20.2/28
gateway 172.16.20.1
EOF
systemctl restart networking && ip -br a
```

### 1.4. Пользователи и `sudo`
**HQ-RTR и BR-RTR:**
```bash
adduser --disabled-password --gecos "" net_admin
echo 'net_admin:P@ssw0rd' | chpasswd
usermod -aG sudo net_admin
echo 'net_admin ALL=(ALL:ALL) NOPASSWD:ALL' > /etc/sudoers.d/net_admin
chmod 440 /etc/sudoers.d/net_admin
```
**HQ-SRV и BR-SRV:**
```bash
adduser --uid 2027 --disabled-password --gecos "" sshuser
echo 'sshuser:P@ssw0rd' | chpasswd
usermod -aG sudo sshuser
echo 'sshuser ALL=(ALL:ALL) NOPASSWD:ALL' > /etc/sudoers.d/sshuser
chmod 440 /etc/sudoers.d/sshuser
```

### 1.5. VLAN / OVS (HQ-RTR)
```bash
apt install -y openvswitch-switch openssh-server
ovs-vsctl add-br hq-sw
ovs-vsctl add-port hq-sw ens4 tag=100
ovs-vsctl add-port hq-sw ens5 tag=200
ovs-vsctl add-port hq-sw ens6 tag=999
ovs-vsctl add-port hq-sw vlan100 tag=100 -- set interface vlan100 type=internal
ovs-vsctl add-port hq-sw vlan200 tag=200 -- set interface vlan200 type=internal
ovs-vsctl add-port hq-sw vlan999 tag=999 -- set interface vlan999 type=internal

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

post-up nft -f /etc/nftables.conf || true
post-up ip link set hq-sw up || true
EOF
reboot
```

### 1.6. SSH:2027 (HQ-SRV и BR-SRV)
```bash
apt update && apt install -y openssh-server
cat << 'EOF' > /etc/ssh_banner
**************************
* Authorized access only *
**************************
EOF
cat << 'EOF' > /etc/ssh/sshd_config.d/99-demo.conf
Port 2027
AllowUsers sshuser
MaxAuthTries 2
Banner /etc/ssh_banner
EOF
sshd -t
systemctl disable --now ssh.socket 2>/dev/null || true
systemctl enable --now ssh.service && systemctl restart ssh
ss -tlnp | grep 2027
```

### 1.7. GRE-туннель (HQ-RTR и BR-RTR)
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
sed -i 's/ospfd=no/ospfd=yes/' /etc/frr/daemons
systemctl enable --now frr && systemctl restart frr
```
**HQ-RTR:**
```bash
vtysh << 'EOF'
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
end
wr
EOF
reboot
```
**BR-RTR:**
```bash
vtysh << 'EOF'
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
end
wr
EOF
reboot
```
**BR-FW:**
```bash
vtysh << 'EOF'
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
end
wr
EOF
reboot
```

### 1.9. DHCP (HQ-RTR → HQ-CLI)
**HQ-RTR:**
```bash
apt install -y isc-dhcp-server
sed -i 's/^INTERFACESv4=.*/INTERFACESv4="vlan200"/' /etc/default/isc-dhcp-server
cat << 'EOF' > /etc/dhcp/dhcpd.conf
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
EOF
systemctl restart isc-dhcp-server
```
**HQ-CLI:**
```bash
apt install -y isc-dhcp-client
cat << 'EOF' > /etc/network/interfaces
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback
auto ens3
iface ens3 inet dhcp
EOF
echo 'send dhcp-client-identifier "hq-cli";' >> /etc/dhcp/dhclient.conf
systemctl restart networking && ip -br a
```

### 1.10. DNS `dnsmasq` (HQ-SRV) + Часовой пояс
**HQ-SRV:**
```bash
apt install -y dnsmasq
cat << 'EOF' > /etc/dnsmasq.conf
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
EOF
echo "nameserver 127.0.0.1" > /etc/resolv.conf
systemctl restart dnsmasq
```
**На HQ-RTR, HQ-CLI, BR-RTR, BR-FW, BR-SRV:**
```bash
echo "nameserver 192.168.100.2" > /etc/resolv.conf
```
**НА ВСЕХ УСТРОЙСТВАХ (Часовой пояс):**
```bash
timedatectl set-timezone Asia/Krasnoyarsk
```

---

## МОДУЛЬ 2

### 2.1. Samba AD DC (BR-SRV) и ввод HQ-CLI
**BR-SRV:**
```bash
DEBIAN_FRONTEND=noninteractive apt install -y samba smbclient winbind libnss-winbind krb5-user net-tools samba-ad-provision
systemctl stop smbd nmbd winbind samba-ad-dc 2>/dev/null || true
rm -f /etc/samba/smb.conf
samba-tool domain provision --use-rfc2307 --realm=AU-TEAM.IRPO --domain=AU-TEAM --server-role=dc --dns-backend=SAMBA_INTERNAL --option="dns forwarder = 192.168.100.2" --adminpass='P@ssw0rd'
cp -f /var/lib/samba/private/krb5.conf /etc/krb5.conf
systemctl unmask samba-ad-dc 2>/dev/null || true
systemctl enable --now samba-ad-dc
systemctl restart smbd nmbd winbind samba-ad-dc
samba-tool domain passwordsettings set --min-pwd-length=8 --account-lockout-threshold=5 --account-lockout-duration=0 --reset-account-lockout-after=30
samba-tool group add hq
for i in 1 2 3 4 5; do
  samba-tool user create hquser$i 'P@ssw0rd'
  samba-tool group addmembers hq hquser$i
done
samba-tool group listmembers hq
```
**HQ-CLI:**
```bash
DEBIAN_FRONTEND=noninteractive apt install -y realmd sssd sssd-tools libnss-sss libpam-sss adcli packagekit krb5-user samba-common
echo 'P@ssw0rd' | realm join -U administrator au-team.irpo
pam-auth-update --enable mkhomedir
realm permit --all
echo '%hq@au-team.irpo ALL=(ALL) /usr/bin/cat, /usr/bin/grep, /usr/bin/id' > /etc/sudoers.d/hq-users
chmod 440 /etc/sudoers.d/hq-users
```

### 2.2. Chrony
**ISP:**
```bash
apt install -y chrony
sed -i 's/^pool/#pool/' /etc/chrony/chrony.conf
cat << 'EOF' >> /etc/chrony/chrony.conf
server ntp1.vniiftri.ru iburst prefer minstratum 5
local stratum 5
allow 0.0.0.0/0
EOF
systemctl restart chronyd && chronyc sources
```
**HQ-SRV и HQ-CLI:**
```bash
apt install -y chrony
sed -i 's/^pool/#pool/' /etc/chrony/chrony.conf
echo "server 172.16.1.1 iburst" >> /etc/chrony/chrony.conf
systemctl restart chronyd && chronyc sources
```
**BR-RTR и BR-SRV:**
```bash
apt install -y chrony
sed -i 's/^pool/#pool/' /etc/chrony/chrony.conf
echo "server 172.16.2.1 iburst" >> /etc/chrony/chrony.conf
systemctl restart chronyd && chronyc sources
```

### 2.3. Ansible (BR-SRV)
**На HQ-CLI и BR-FW:**
```bash
apt install -y openssh-server
adduser --disabled-password --gecos "" sshuser
echo 'sshuser:P@ssw0rd' | chpasswd && usermod -aG sudo sshuser
echo 'sshuser ALL=(ALL:ALL) NOPASSWD:ALL' > /etc/sudoers.d/sshuser && chmod 440 /etc/sudoers.d/sshuser
```
**На BR-RTR:** `apt install -y openssh-server`

**На BR-SRV:**
```bash
apt install -y ansible sshpass
mkdir -p /etc/ansible
printf "[defaults]\nhost_key_checking=False\n" > /etc/ansible/ansible.cfg
cat << 'EOF' > /etc/ansible/hosts
[all]
hq-rtr ansible_host=192.168.100.1 ansible_user=net_admin ansible_password=P@ssw0rd
hq-srv ansible_host=192.168.100.2 ansible_user=sshuser ansible_password=P@ssw0rd ansible_port=2027
hq-cli ansible_host=192.168.200.5 ansible_user=sshuser ansible_password=P@ssw0rd
br-rtr ansible_host=172.16.10.1 ansible_user=net_admin ansible_password=P@ssw0rd
br-fw ansible_host=172.16.10.2 ansible_user=sshuser ansible_password=P@ssw0rd

[all:vars]
ansible_python_interpreter=/usr/bin/python3.13
ansible_become_password=P@ssw0rd
EOF
ansible all -m ping
```

### 2.4. Docker (BR-SRV)
```bash
apt install -y docker.io docker-compose
wget [http://192.168.227.92:8081/Additional.iso](http://192.168.227.92:8081/Additional.iso) -O /root/Additional.iso
# Извлечь Additional.iso в /root/Additional
docker image load -i /root/Additional/docker/site_latest.tar
docker image load -i /root/Additional/docker/mariadb_latest.tar
mkdir -p /root/testapp && cd /root/testapp
cp /root/Additional/compose.yaml /root/testapp/
docker compose up -d && docker ps
```

### 2.5. Apache + MariaDB + PHP (HQ-SRV)
```bash
apt install -y apache2 mariadb-server mariadb-client php8.4 php8.4-mysqli
wget [http://192.168.227.92:8081/Additional.iso](http://192.168.227.92:8081/Additional.iso) -O /root/Additional.iso
# Извлечь Additional.iso в /root/Additional
cp /root/Additional/web/dump.sql /tmp/
mysql -u root -e "CREATE DATABASE webdb; CREATE USER 'web'@'localhost' IDENTIFIED BY 'P@ssw0rd'; GRANT ALL PRIVILEGES ON webdb.* TO 'web'@'localhost'; FLUSH PRIVILEGES;"
mysql -u root webdb < /tmp/dump.sql
mkdir -p /var/www/html
cp /root/Additional/web/index.php /root/Additional/web/logo.png /var/www/html/
rm -f /var/www/html/index.html
chown -R www-data:www-data /var/www/html && chmod -R 755 /var/www/html
nano /var/www/html/index.php
# Проверить: localhost / web / P@ssw0rd / webdb
systemctl restart apache2
```

### 2.6. Проброс портов DNAT (HQ-RTR и BR-RTR)
**HQ-RTR:**
```bash
cat << 'EOF' > /etc/nftables.conf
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

### 2.7. Яндекс Браузер (HQ-CLI)
```bash
apt install -y /root/Yandex.deb
yandex-browser-stable --no-sandbox
```

---

