
## Branch
![image](https://user-images.githubusercontent.com/67811880/161530658-e89081fa-207f-4e4c-843a-a8bc622de367.png)

<br>

## Git Flow
1. `backend` or `android` 브랜치에서 각자 `feature/{xx}`브랜치를 생성하여 개발을 진행한다.
2. 기능 개발이 완료 되면 origin으로 push한다 → `origin/feature/{xx}` .
3. `origin/feature/{xx}` → `origin/backend` or `origin/android`로 자체 pr후 머지.
    1. 일반 머지로 수행하며, 완료된 feature 브랜치는 살려두기로 한다.
4. 다른 팀원은 `origin/backend` or `origin/android`에서 pull 받아온 후 작업을 진행한다.

리뷰 PR 전까지 위 과정을 반복한다.

리뷰 PR은 `origin/backend`, `origin/android` 브랜치에서 `upstream/team-05`로 요청한다.

<br>

## Commit Template

|타입|내용|
|--|--|
|`feat`|기능 (새로운 기능)|
|`fix`|버그 (버그 수정)|
|`refactor`|리팩토링|
|`style`|스타일 (코드 형식, 세미콜론 추가: 비즈니스 로직에 변경 없음)|
|`docs`|문서 (문서 추가, 수정, 삭제)|
|`test`|테스트 (테스트 코드 추가, 수정, 삭제: 비즈니스 로직에 변경 없음)|
|`chore`|기타 변경사항 (빌드 스크립트 수정 등)|


- 제목 첫 글자를 대문자로
- 제목은 명령문으로
- 제목 끝에 마침표(.) 금지
- 제목과 본문을 한 줄 띄워 분리하기
- 본문은 "어떻게" 보다 <mark>**"무엇을"**, **"왜"**</mark>를 설명한다.
- 본문에 여러줄의 메시지를 작성할 땐 "-"로 구분

#### 커밋 메시지 제목 예시
```
[BE-nathan] feat: 로그인 기능 구현 ~~ 
```

---
