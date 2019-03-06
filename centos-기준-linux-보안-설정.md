# 개인적으로 하는 기본 보안 설정
1. well-known 포트는 사용하지 않는다 <br>
 mysql, ssh(sftp) 등 <br>
 -port변경 후, iptables 적용 <br>

2. ssh root 접속 차단<br>
 user 접속 후, root 계정 전환으로 이용<br>
 -user 생성, user password 설정<br>
  useradd `user_name`| passwd `user_name`<br>
 #vi /etc/ssh/sshd_config<br>
 PermitRootLogin yes 설정

3. 참고
 -chmod file및 directory rwx 권한 변경<br>
 -chown file및 dir 소유자 변경 <br>