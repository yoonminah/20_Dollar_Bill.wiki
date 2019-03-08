# MariaDB 설치 후, port 변경
1. MariaDB설치

2. MariaDB PORT변경
<pre><code>
find / -name "my.cnf" == whereis my.cnf
vi /etc/my.cnf
port =15000

vi /etc/sysconfig/iptables
-A INPUT -p tcp -m state --state NEW -m tcp --dport 15000 -j ACCEPT

service iptables restart
service mysql restart
</code></pre>

* 실패 할 경우, 
    + SELinux 확인
<pre><code>
sestatus

SELinux status: enabled

yum install -y policycoreutils-python

semanage port -l | grep mysqld_port_t
semanage port -l | grep http_port_t

semanage port -a -t mysqld_port_t -p tcp 15000

service mysql restart
</code></pre>