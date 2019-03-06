#/etc/init.d/sysconfig/iptables<br>
#vi /etc/sysconfig/iptables<br>
 -A INPUT -m state --state NEW -m tcp -p tcp --dport 8080 -j ACCEPT<br>
#/etc/init.d/iptables start<br>
#/etc/inti.d/iptables status<br>
#netstat -ntl 
