# 정말 자주 쓰는 명령어 10가지
* cd - 디렉토리를 이동하는 명령어 <br>
 cd ./ | cd ../ | cd `dir_name`
* ls - 현재 위치의 파일목록을 조회하는 명령어<br>
 ls -la | ls -a | ls -la
* touch - 파일의 용량이 0인 파일을 생성, 날짜 변경하는 명령어<br>
 touch `file_name` | touch -c `file_name`(현재시간으로 파일 시간 변경)
* mkdir - 디렉토리를 생성하는 명령어<br>
 mkdir `dir_name` | mkdir -p `dir_name`/`sub_dir_name` (없는 파일 하위까지 모두 생성) |
 mkdir -m 744 `dir_name`
* cp - 파일을 복사하는 명령어<br>
 cp `file_name` `copy_file_name` | cp -R `dir_name` dir_location (하위 파일 모두 카피)
* mv - 파일을 이동시키는 명령어, 파일명 변경에도 이용<br>
 mv `file_name` `mv_file_name` (이름변경후, 이동) | mv -f `file_name` `mv_file_name` (덮어쓰기 허용)
* rm - 파일을 제거하는 명령어<br>
 rm `file_name` | rm -r `file_name` | rm -f `file_name`
* cat - 파일의 내용을 화면에 출력하거나 파일을 만드는 명령어<br>
 cat `file_name` | cat `file_name1` `file_name2` | more, head, tail
* redirection(`>`,`>>`) - 화면에 출력되는 결과를 파일로 저장하는 명령어<br>
 cat > `file_name` | cat `file_name1` > `file_name3` | cat `file_name2` >> `file_name3`
* alias - 자주 수행하는 명령어들을 쉽게 사용할 수 있도록 설정하는 명령어<br>
 alias | alias vm='VBoxManger' | unalias vm