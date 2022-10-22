## 1️⃣Git Branch-workflow
- 팀장이 대표로 repo 생성 후 팀원이 해당 레포 clone하기
- 기능구현 별 branch 생성하여 checkout 한 뒤 작업
- 작업 완료 시 develop merge
- 배포 가능 수준에 도달하면 master merge

## 2️⃣Branch Strategy
- 기능/작업별로 브랜치 생성
- Ex) `feat-swagger`

## 3️⃣Commit 작성 규칙
 ```
#이슈번호 type : 제목
- 내용

Ex) #9 feat : Todo A
    - 내용
```
- 제목 행은 최대한 간결하게(최대 50자)
- 제목 행 첫 글자는 항상 대문자로 작성
- 제목 행 끝에 마침표 사용금지
- 제목 행은 명령문을 사용
- 커밋 제목과 관련 없는 파일까지 함께 커밋하지 말 것

## 4️⃣Commit Convention
|Type|content|
|---|---|
|docs|문서 작업|
|feat|기능 구현|
|conf|설정 파일 관련(패키지, 라이브러리 추가)|
|asset|이미지 소스 추가|
|rename|파일명, 디렉토리 변경|
|remove|파일 삭제|
|chore|주석 변경/삭제(자잘한 수정)|
|refactor|코드 리펙토링|
|fix|버그 수정|
|test|테스트 관련