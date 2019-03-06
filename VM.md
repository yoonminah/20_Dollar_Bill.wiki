# Download virtual Box
#ISO파일, 기본설정 정보!

#VBoxManager 를 통한 관리

#등록된 vm list
$VBoxManager list vms

#BG에 VM실행
$VBoxManager startvm `VM_NAME` --type headless 

#VM 종료
$VBoxManger controlvm `VM_NAME` poweroff