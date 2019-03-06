# Download virtual Box
#ISO파일, 기본설정 정보!

#VBoxManager 를 통한 관리<br>
<img src="https://github.com/yoonminah/20_Dollar_Bill/blob/master/image/vm1.png" width="500" />
<br>
<img src="https://github.com/yoonminah/20_Dollar_Bill/blob/master/image/vm2.png" width="500" />
<br>
<img src="https://github.com/yoonminah/20_Dollar_Bill/blob/master/image/vm3.png" width="500" />
<br>
#등록된 vm list
$VBoxManager list vms

#BG에 VM실행
$VBoxManager startvm `VM_NAME` --type headless 

#VM 종료
$VBoxManger controlvm `VM_NAME` poweroff