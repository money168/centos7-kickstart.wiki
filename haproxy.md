
yum update
yum install wget systemd-devel

wget http://www.haproxy.org/download/2.4/src/haproxy-2.4.11.tar.gz

tar zxvpf haproxy-2.4.11.tar.gz

wget http://www.haproxy.org/download/2.2/src/haproxy-2.2.19.tar.gz

tar zxvpf haproxy-2.2.19.tar.gz


make TARGET=linux-glibc USE_SYSTEMD=1
make TARGET=linux2628 USE_PCRE=1 USE_OPENSSL=1 USE_ZLIB=1

make install

進入 haproxy-2.2.4/contrib/systemd/ 目錄編譯 haproxy.service 檔案，
並將產生出來的 haproxy.service 移動至 /lib/systemd/system/ 目錄底下

make
mv haproxy.service /lib/systemd/system/


mkdir -p /etc/haproxy
mkdir -p /var/lib/haproxy
vim /etc/haproxy/haproxy.cfg

======

global
  daemon
  chroot /var/lib/haproxy
  user haproxy
  group haproxy
  stats timeout 30s

defaults
  mode http
  log global
  option httplog
  option dontlognull
  timeout connect 5000
  timeout client 50000
  timeout server 50000

frontend http_front
  bind *:80
  stats uri /haproxy?stats
  default_backend http_back

backend http_back
  balance roundrobin
  server server_name1 192.168.5.3:80 check
  server server_name2 192.168.5.4:80 check

============  
  
useradd -r haproxy  

systemctl start haproxy


wget https://github.com/haproxytech/dataplaneapi/releases/download/v2.1.0/dataplaneapi_2.1.0_Linux_x86_64.tar.gz

tar -zxvf dataplaneapi_2.1.0_Linux_x86_64.tar.gz
cp build/dataplaneapi /usr/sbin/

