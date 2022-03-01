# 팀규칙

- 정해진 스케줄 지키기
  - 스케줄은 일주일 단위로 재설정
  - 9시부터 18시, 20시부터 22시(Optional, 당일 태스크 수행하지 못한 경우 필수)
- 에러 핸들링 이슈카드 작성하기
  - 개발 중 사소한 에러라도 이슈카드를 사용해서 에러에 대한내용 올리기
  - 에러 해결이 됐다면 라벨에 Completed 그렇지 않다면 In Progress 라벨 붙이기
- 각자 할당된 작업 시간 초과시 팀별 회의를 거쳐 전체 회의에서 같이 하기
  - 비판적으로 사고하되 비난하는 말은 하지 말기(감정주의!)
- Dev-Log(Optional)
  - 대충적지 않기
  - 오늘 뭐했는지 내일 할일은 무엇인지 다른 사람들도 알아볼 수 있게 적기

# Lint(코드작성) 및 네이밍 규칙

- space는 두 칸
- `var`는 사용하지 않기
- 키워드 다음엔 스페이스 한 칸
- 문장 끝에는 세미 콜론 마무리
- 괄호 및 줄 띄움 등은 merge 시 다같이 보면서 진행  
  
  > [https://standardjs.com/rules.html](https://standardjs.com/rules.html) 참조


- **네이밍 규칙**  
  - 변수명  
    - camelCase  
  - 컴포넌트 파일명 / 클래스  
    - PascalCase 
  - 컴포넌트가 아닌 파일명  
    - camelCase 

# 커밋 메시지 규칙

- Pascal Case, 띄어쓰기 - 언더바(_)
- `Front_[Feature]_[Task]_(회차 or 최종)`
    
    `ex) Front_기능구현_수정_최종본`
    
- `Back_[Feature]_[Task]_(회차 or 최종)`

# 브랜치 이름 형식
|종류|사용패턴|특징|
|------|---|---|
|main|main|가장 최신의 배포된 버전|
|dev|dev|
|feature|feature|
|hotfix|hotfix|

# PR 규칙
<pre>[Client / Server / Common] Add / Delete / Update 추가/수정된 기능 feature  </pre>

<pre><code>### PR 타입
- [ ] 기능 추가
- [ ] 기능 삭제
- [ ] 기능 수정 
- [ ] 의존성, 환경 변수, 빌드 업데이트

### 반영 브랜치
- [ ] feature/기능별 -> dev

### 변경 사항

</pre>

# node & npm 및 스택 버전 통일
- Node v16.14.0
- NPM v8.
- express v4.17.2
- sequelize v6.12.4
- sequelize-cli v6.3.0
- jsonwebtoken v8.5.1
- mysql v2.18.1
- mysql2 v2.3.3
- react-router-dom v6.2.1
- axios v0.24.0
- styled-component v2.8.0