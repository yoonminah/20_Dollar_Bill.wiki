#/etc/init.d/sysconfig/iptables
#vi /etc/sysconfig/iptables
 -A INPUT -m state --state NEW -m tcp -p tcp --dport 8080 -j ACCEPT
#/etc/init.d/iptables start
#/etc/inti.d/iptables status
#netstat -ntl 
