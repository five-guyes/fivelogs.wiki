## 📌 브랜치 네이밍 규칙

🧱 형식

```
<타입>/번호-작업내용
```

💡 예시

```
feat/12-add-login
fix/8-fix-signup-error
refactor/23-cleanup-profile
```

## 📌 커밋 메시지 규칙

🧱 형식

```
<타입>: <간단한 설명> #번호
```

💡 예시

```
feat: 게시글 작성 기능 추가 #1
fix: 로그인 오류 수정 #1
refactor: 유저 서비스 리팩토링 #1
style: 코드 포맷 정리 #1
docs: README에 실행 방법 추가 #1
chore: .gitignore에 .env 추가 #1
test: 회원가입 유닛 테스트 추가 #1
```

## 📌 이슈 규칙

🧱 형식

```
<타입>: <간단한 설명>
```

💡 예시

```
feat: 로그인 기능 구현
feat: 회원가입 유효성 검사
feat: 비밀번호 재설정 로직
```

## 🎯 작업 유형 (자주 쓰는 것만)

| 타입       | 설명                                 |
| ---------- | ------------------------------------ |
| `feat`     | 새로운 기능 추가                     |
| `fix`      | 버그 수정                            |
| `refactor` | 코드 리팩터링 (기능 변화 없음)       |
| `style`    | 코드 스타일 수정 (세미콜론, 공백 등) |
| `docs`     | 문서 변경 (README, 주석 등)          |
| `chore`    | 기타 설정, 빌드, 패키지 등           |
| `test`     | 테스트 코드 추가/수정                |

## git hub flow

![image](https://github.com/user-attachments/assets/0261350d-ff5b-4d2e-b359-5f1a5fe8271d)


<html>
<body>
<!--StartFragment--><h3 data-start="127" data-end="147" class="">✅ GitHub Flow 예시</h3>
<div class="pointer-events-none relative left-[50%] flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
작업 순서 | 개발자
-- | --
1. 이슈 생성 | 🧑‍💻 Alice
2. 브랜치 생성 (feature/issue-123) | 🧑‍💻 Alice
3. 작업 진행 (여러 번 커밋 가능) | 🧑‍💻 Alice
4. PR(Pull Request) 생성 | 🧑‍💻 Alice
5. 코드 리뷰 & Merge | ✅ Reviewer (ex. Bob)
6. 브랜치 삭제 | 🧑‍💻 Alice
7. 반복 (새 이슈 생성 및 작업) | 팀원 전체

</div></div><!--EndFragment-->
</body>
</html>

