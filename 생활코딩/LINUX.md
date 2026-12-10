
## 가상머신
- 하드웨어를 소프트웨어적으로 구현하여 그 위에서 운영체제가 작동하도록 하는 기술
- 다른 운영체제를 사용하는 경우, 독립된 작업공간이 필요한 경우, 하나의 머신에서 여러 명에게 운명체제 환경을 제공해야 하는 경우 사용

- GUL와 CLI

## 상대경로 절대경로
- 상대경로: 현재 디렉토리의 위치를 기준으로 다른 디렉토리의 위치를 표현하는 것으로 ..은 부모 디렉토리를 의미 
- 현재 디렉토리는 '.' 
- 절대경로는 최상위 디렉토리를 기준으로 경로를 표현하는 것을 의미
- 최상위 디렉토리는 루트(root) 디렉토리라고 하고 '/' 
- 'cd /'는 최상위 디렉토리로 이동한다는 뜻
- 절대경로: 'cd /home/egoing'은 현재 디렉토리가 무엇이건 언제나 '/home/egoing'을 의미
- ./ 현재 디렉토리
- ../ 상위 디렉토리
- 


## 여러가지 명령어
-  명령어 뒤에 - 는 옵션
- **ls** 현재 디렉토리의 파일 목록을 출력하는 명령어. 
- 'ls -l'은 자세히 보기 (-뒤를 파라미터라고 함)
- **pwd** 현재 위치하고 있는 디렉토리를 알려주는 명령어 
- **mkdir** mkdir 새로 생성할 디렉토리명
- **cd** 이동할 디렉토리의 경로명
- cd .. 하면 부모 디렉토리로 이동(상위 디렉토리)
- cd ~ 홈 디렉토리로 이동
- rm 파일명하면 파일 삭제
- rm -r 디렉토리명하면 디렉토리 삭제
- man 명령어: 매뉴얼 빠져나가려면 q
- cp 원본파일 디렉토리/원본파일(mv 원본파일 디렉토리/원본파일): 파일 옮기기
- mv 원본파일 새로운 파일명: 파일 이름 바꾸기
- sudo: super user의 권한으로 임시적으로 사용할 수 있는 명령어
- cat 파일명: 파일 내용 보기, 파일 출력
- less: 큰 파일 출력
- touch .파일 명 (숨김파일)
- touch 파일 명 : 파일생성
- tree : 디렉터리 파일의 구조를 확인
- grep: 출력 내용을 검색하는 명령어
	- 이전 명령어 | 이후 명령어
	- grep -B n(숫자) 검색어: 이전 n라인 출력
	- grep -A n(숫자) 검색어: 이후 n라인 출력
- >: 덮어쓰기
- >>: 내용 추가
- tar -cvf easylinux.tar . : 파일 묶기
- tar -xvf easylinux.tar . : 파일 압출 풀기
- ifconfig: ip 확인
- alias: 단축어
- history 명령어는 사용자의 쉘에서 입력했던 명령어의 목록을 출력
- history | grep 검색할 단어 : 이전에 실행했던 명령어를 검색


## VI편집기 사용하기
- insert mode(i): 문자 편집 가능
- command mode(esc): 
	- :q 종료, :wq 저장 및 종료 :wq! 저장 및 강제종료
	- dd: 줄삭제 yy: 복사 u: 되돌리기 p: 붙여넣기
	- set number: 라인보기 
	- /검색어 n :텍스트 찾기
	- %s/원 텍스트/대체 텍스트/g : 텍스트 대체
	- 


## nano 에디터
- 텍스트 파일을 편집할 수 있는 편집기

## package manager
- 맥 homebrew: 프로그램 설치 기능

## IO Redirection
- ls -l > result.txt
	- 결과의 아웃풋을 텍스트 파일로 덮어쓰기
	- >>하면 결과값에 계속 추가되게 가능
![[스크린샷 2025-10-23 오후 5.12.24.png]]

## SHELL
- ![[스크린샷 2025-10-23 오후 5.38.06.png]]
- #!/bin/bash

if ! [ -d bak ]; then 만약 bak directory가 없다면 

        mkdir bak  생성하라
fi  조건문 종료

cp *.log bak

## 디렉토리 구조
- ![[스크린샷 2025-10-26 오후 9.02.12.png]]
- 파일 찾는 법
	- locate .*파일명
	- find / or . (/은 파일을 루트 디렉토리에서 .은 현재 디렉토리부터 하위디렉토리를)
	- find / -name *.log
	- whereis
	- $PATH

## process
- storage ram(memory) cpu(processor)
	- storage: 저렴, 저장 용량이 큼, 속도 느림, 프로그램 깔려있음
	- memory:비쌈, 저장 용량이 작음, 속도 빠름, 사용할 때 깔린 프로그램 읽음
	- processor: 굉장히 빠른 속도, 메모리가 읽은 프로그램을 cpu가 처리
	- 
- ps
- ps aux 백그라운드에서 실행되는 모든 프로그램 리스트
- ps aux | grep 찾고 싶은 프로그램 명
- top : 실행중인 프로 리스트

## background
- Ctrl + z : 실행중인 프로그램을 백그라운드로 보내는 단축키
- 이 기능을 실행하면 명령어가 일시 정지
- &가 명령어 뒤에 붙으면 명령어가 실행될 때 백그라운드로 실행됨
	- ex) ls -alR / > result.txt 2> error.log & 
	- ls -alR / > result.txt 2> error.log & : jobs : 백그라운드 작업들의 목록을 보여줌

## daemon
- 항상 실행되고 있음
- ex) server

## cron
- 정기적으로 명령을 실행시켜주는 도구
- crontab -e

## 쉘을 시작할 때 실행
- alias: 별명 붙이기
- alias 명령 ="": 명령을 단축기로 설정한다던지 ..

## 다중사용자
- 시스템의 복잡도가 높아짐
- super(root) user vs user
- sudo 명령어 (ex) apt-get update)
- sudo passwd -u root
- su - root

- add user 하는 법
	- useradd -m 사용자 (안됨)
	- usermod : user 상태 수정
	- macOS에는 Linux의 `useradd` 명령이 없으며, 대신 `dscl` 명령어 사용
	- `dscl` 명령어는 사용자를 생성하고 속성을 설정하는 데 사용
	- sudo dscl . -create /Users/USERNAME_HERE

## permission
- read write excute 하게, 하지 못하게 제어
- ![[스크린샷 2025-10-27 오후 5.32.32.png]]
첫번째는 소유자의 권한 두번째는 그룹의 권한 세번째는 아더(그 외)의 권한

- 권한 변경하는 법
	- mode 변경 -> chmod o-(+)r 파일명


## 디렉토리를 공동으로 관리 - group
- 1. 새 그룹 생성하기

1. `dscl` 명령어를 사용하여 디렉토리 서비스 시작
2. `cd /Local/Default/Groups` 명령어로 그룹 노드로 이동
3. `create <그룹명>` 명령어로 새 그룹을 생성
4. `exit`를 입력하여 종료

## ip 찾기
- curl ipinfo.io/ip
- 175.197.222.171 내 ip
- 172.30.1.254 내 공유기 ip
-  sudo apachectl start
- 

## ssh
- `brew install openssh`.
- ssh public/private key: ssh-keygen
- cd .ssh하면 패스워드가 저장되어있음
- ![[스크린샷 2025-10-28 오후 1.54.56.png]]


## DNS
- ip를 알려주는 서비스

## rsync
- 원격으로 싱크를 할 수 있게 해주는 프로그램
- rsync -a src dest
- rsync -a src/ dest -> / 있으면 아래에 있는 파일 모두 싱크
- -a : 모두 -az : 압축 -azP : 전송되는 상황을 보여줌
- rsync -azP ~/rsync/src/ 유저 아이피주소:~/rsync/dest

