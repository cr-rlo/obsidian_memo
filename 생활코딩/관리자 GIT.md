- DVCS(분산관리시스템)
- git init 특정 폴더를 git로 쓰겠다고 선언
- 특정 폴더가 작업 영역이 됨, 파일 등 변경 감지
- git add 변경이 감지된 파일을 인덱스 영역으로 추가
- 영구적으로 기록을 원하면 헤더 영역으로 git commit
- 헤더 영역에는 branch 존재

- git reset 
	- soft: 커밋 로그 변경 시
	- mixed: 작업 영역의 내용 변경 시 필요
	- hard: test.1 처음의 상태로 돌릴 때 필요

- git reflog: 모든 히스토리 내역 보여줌 -> 복구할 때 사용

- git commit --amend: 최종 커밋 이름 변경


- git rebase -i HEAD~숫자 
	- 옵션 s: 가장 위에 있는 과거의 커밋을 pick하고 밑에 커밋들 sqush
	- 옵션 d: drop 커밋 지우기 -> 내용도 사라짐

- git merge --no-ff dev: merge기록을 남기면서 merge
- ![[스크린샷 2025-11-09 오후 7.15.01.png]]![[스크린샷 2025-11-09 오후 7.33.32.png]]![[스크린샷 2025-11-09 오후 7.45.24.png]]

- merge가 시간순으로 정렬되게 하기 위해서 
	- rebase한 후 main으로 merge
![[스크린샷 2025-11-11 오후 4.26.21.png]]