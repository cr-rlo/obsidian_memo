- version control system
- commit: 의미있는 변경 작업들을 저장소에 기록하는 동작
- 파일을 새로 생성했으면 Untracked 상태일 것이니 git add를 통해서 Tracked로 바꾸고, 스테이지 영역으로 옮길 수 있을 것 -> stage area
- 

git config --global user.email 789200@naver.com
1. git init 
2. vim 파일명
3. git staus -> untrackted (등록상태 확인하는 과정)
4. git add 파일명
5. git commit (git commit -am "log message")
6. file modify(i)
7. git log(history check)
- 3번 과정이 필요한 이유?

- storage - repository
- git log -p
- git log 
- git reset commitadress --hard (only in my computer)
	- --hard : option 
- git commit -am "2"
	- -a는 자동 add 그러나 아직 한 번도 add를 한적이없는 파일은 -a불가
	- -m은 명령어 출력에서 바로 commit message 출력 가능

## objects 파일명의 원리
- sha 1
- hash알고리즘을 통과하면 동일한 파일의 내용은 같은 해쉬값 도출
- blob: 파일의 내용
- tree: 파일명과 blob에 대한 정보
- commit: object id

## commit의 원리
- 내부적으로는 object
- tree에는 작성한 버전에 대한 object가 링크
- 수정한 사람 등 정보가 담김
- parent : commit의 전 commit
![[Pasted image 20251030205025.png]]

## branch
- git branch
- git checkout -b 새브랜치이름 -> Switched to branch 새로운브랜치
- git switch -c 새브랜치이름 로 바뀜
- ![[Pasted image 20251031130232.png]]
- git log --branches --decorate --graph --oneline
- exp => main 
	- exp를 main으로 가져올꺼면 main으로 checkout하고 그 상태에서
	- git merge exp
- git branch -d exp
- git add-> git stash: 아직 수정이 덜 된 파일 숨기기(임시저장)
- git stash apply: stash한 파일 불러오기
- git stash list: stash list
- git stash pop: apply drop
- conflict 해결하기

- orig_head: reset한 파일
- git reset --hard ORIG_HEAD
- git reflog

- switch checkout restore로 나뉨

## git reset
![[스크린샷 2025-10-31 오후 5.34.19.png]]
- workig directory:
- index:
- repository:

- 병합 전문 툴 : git config --global merge.tool kdiff3

## 3way merge
- 2way merge: base(공통 기본 코드)를 보지 않고 병합의 대상이 되는 코드를 비교하여 병합하는 방법
- 3way merge: base를 참고하여 병합의 대상이 되는 코드를 비교하여 병합하는 방법 -> 수정된 것을 반영하는 방법
![[스크린샷 2025-10-31 오후 6.16.16.png]]

## 원격 저장소 git hub
- git init --bare 저장소 만들기
	- 작업 영역 없이 _**저장소**_ 만을 생성. 작업 영역이 없기 때문에 안에서 파일을 추가, 수정, 삭제 등을 할 수 없음
- git remote add origin /Users/sinda-eun/desktop/git/remote(폴더명)
	- origin이라는 명령어로 뒤에 저장소 설정
- git remote rm origin: 연결 끊기
- git ls-remote : 연결확인
- git config --global push.default simple : 명령을 실행할 때 **현재 브랜치**만 원격 저장소의 **동일한 이름의 브랜치**로 푸시하도록 설정하는 명령어
- git push --set-upstream origin main : 로컬의 main 브랜치를 origin 원격 리포지토리의 main 브랜치와 연결하고 , 그 연결을 기본 설정으로 지정한 후 변경 사하을 원격 리포지토리로 푸시. 이후로는 git push만 입력해도 됨

- git clone 복재할내용의주소 저장할저장소의이름
- git push
- git pull

## 로그인 오류 해결(remote: Invalid username or password)

1. 토큰 생성
	1. giithub 사이트 로그인
	2. 우측 상단에 있는 본인 프로필 누르고, Settings를 클릭
	3. Developer settings를 클릭
	4. Personal access tokens 클릭 여기서 Tokens 클릭
	5. Generate new token을 클릭
	6. Note에는 아무 텍스트, expiration에는 만료 기간
	7. 마지막으로 Select scopes는 repo를 체크
2. 토큰 적용
	1. git remote remove origin git remote add origin https://[깃허브 이름]:(생성된 토큰값)@github.com/(repository 경로)(예를 들면 cr-rlo/my.git)


/Users/sinda-eun/.ssh/id_ed25519.pub

## 원격 컴퓨터 자동 로그인
1. ssh-keygen -t rsa
2. cat id_rsa.pub
3. 자동 로그인을 원하는 컴퓨터에 .ssh로 이동 
4. vim authorized keys 생성 후 id_rsa.pub 내용 복사 

## pull vs fetch
- fetch는 원격 서버가 main 서버를 앞서게 됨
- git fetch는 로컬 Git에게 원격 저장소에서 최신 메타데이터 정보를 확인하라는 명령을 전달
- 단 fetch는 원격 저장소에 변경사항이 있는지 확인만 하고, 변경된 데이터를 로컬 Git에 실제로 가져오지는 않음
- 반면 git pull은 원격 저장소에서 변경된 메타데이터 정보를 확인할 뿐만 아니라 최신 데이터를 복사하여 로컬 Git에 가져옴

## git tag
- git tag 1.0.0 commit주소
- annotated tag: 주석이 달린, 정보가 있는 태그
	- git tag -a 1.1.0 -m "bug fix"
- git push --tags

## rebase
- merge와 같은 기능
- rebase하는 branch의 base로 바꾸기
![[스크린샷 2025-11-04 오후 6.22.16.png]]![[스크린샷 2025-11-04 오후 6.23.28.png]]
![[스크린샷 2025-11-04 오후 6.23.56.png]]![[스크린샷 2025-11-04 오후 8.25.53.png]]
- **merge** : 두 브랜치를 한 커밋에 이어붙임
    - 브랜치 사용내역을 남길 필요가 있을 때 적합
- **rebase** : 브랜치를 다른 브랜치에 이어붙임
    - 한 줄로 깔끔히 정리된 내역을 유지하기 원할 때 적합
    - 이미 팀원과 공유된 커밋들에 대해서는 사용하지 않는 것이 좋음
    - 
- ![[스크린샷 2025-11-05 오후 5.20.53.png]]
- ![[스크린샷 2025-11-08 오후 4.09.53.png]]- git fetch: 모든 브랜치 다운로드
- git checkout -b topic origin/topic: 브랜치 생성 및 머지