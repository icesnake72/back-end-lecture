# Git & GitHub 기초 사용법

> 백엔드 개발자 과정 1회차 — 실습 중심 가이드

---

## 1. Git이란?

💡 **Git**: 파일의 변경 이력을 추적하고 관리하는 **분산 버전 관리 시스템(DVCS)**이다. 코드를 "언제, 누가, 왜" 수정했는지 기록한다.

📌 Git이 없던 시절에는 `최종.zip`, `최종_진짜최종.zip`, `최종_진짜최종_v2.zip` 같은 방식으로 파일을 관리했다. Git은 이 문제를 근본적으로 해결한다.

💡 **GitHub**: Git 저장소를 온라인에 호스팅하는 서비스. 협업, 코드 리뷰, 프로젝트 관리 기능을 제공한다.

---

## 2. Git 설치 및 초기 설정

### 2-1. 설치 확인

```bash
git --version
```

⚠️ 명령어 입력 후 버전 번호가 출력되지 않으면 Git이 설치되지 않은 것이다. https://git-scm.com 에서 설치한다.

### 2-2. 최초 1회 설정 (필수)

```bash
# 이름 설정 — 커밋에 기록되는 작성자 이름
git config --global user.name "홍길동"

# 이메일 설정 — GitHub 계정 이메일과 동일하게
git config --global user.email "hong@example.com"
```

📌 `--global`은 이 컴퓨터의 모든 Git 프로젝트에 적용한다는 뜻이다. 프로젝트마다 다른 이름/이메일을 쓰려면 `--global`을 빼고 해당 프로젝트 폴더 안에서 실행한다.

### 2-3. 설정 확인

```bash
git config --list
```

---

## 3. Git 핵심 개념 — 3가지 영역

```
┌─────────────────────────────────────────────────────┐
│  Working Directory  →  Staging Area  →  Repository  │
│   (작업 디렉토리)       (스테이징)       (저장소)      │
│                                                     │
│   파일을 수정        git add         git commit      │
│                     ────────→       ────────→        │
└─────────────────────────────────────────────────────┘
```

| 영역 | 설명 | 비유 |
|------|------|------|
| **Working Directory** | 실제로 파일을 편집하는 공간 | 책상 위 |
| **Staging Area** | 커밋할 파일을 골라 놓는 공간 | 택배 박스에 담기 |
| **Repository (.git)** | 변경 이력이 저장되는 공간 | 택배 발송 완료 |

💡 **커밋(Commit)**: 특정 시점의 파일 상태를 저장소에 기록하는 행위. "세이브 포인트"와 같다.

💡 **스테이징(Staging)**: 여러 파일 중 이번 커밋에 포함할 파일만 골라내는 과정.

⚠️ 파일을 수정했다고 자동으로 기록되지 않는다. 반드시 `git add` → `git commit` 단계를 거쳐야 한다.

---

## 4. 기본 명령어 — 로컬 작업

### 4-1. 저장소 생성

```bash
# 새 프로젝트 시작
mkdir my-project
cd my-project
git init
```

💡 `git init`: 현재 폴더를 Git 저장소로 초기화한다. `.git` 숨김 폴더가 생성된다.

⚠️ `.git` 폴더를 절대 직접 수정하거나 삭제하지 않는다. 모든 이력이 이 안에 있다.

### 4-2. 파일 상태 확인

```bash
git status
```

출력 예시와 의미:

| 상태 | 의미 |
|------|------|
| `Untracked files` | Git이 아직 추적하지 않는 새 파일 |
| `Changes not staged` | 수정했지만 아직 `add`하지 않은 파일 |
| `Changes to be committed` | `add`되어 커밋 대기 중인 파일 |
| `nothing to commit` | 모든 변경이 커밋 완료된 상태 |

📌 작업 중 현재 상태가 헷갈릴 때는 `git status`를 수시로 실행하는 습관을 들이자.

### 4-3. 스테이징 (add)

```bash
# 특정 파일 추가
git add 파일명.java

# 현재 폴더의 모든 변경 파일 추가
git add .
```

⚠️ `git add .`은 편리하지만, 의도하지 않은 파일(로그, 설정 파일 등)이 포함될 수 있다. 처음에는 파일명을 직접 지정하는 습관을 권장한다.

### 4-4. 커밋 (commit)

```bash
git commit -m "커밋 메시지"
```

**좋은 커밋 메시지 작성법:**

```bash
# ❌ 나쁜 예
git commit -m "수정"
git commit -m "update"
git commit -m "ㅋㅋ"

# ✅ 좋은 예
git commit -m "회원가입 이메일 유효성 검사 추가"
git commit -m "로그인 실패 시 에러 메시지 표시 기능 구현"
git commit -m "README 오타 수정"
```

📌 커밋 메시지는 **"이 커밋이 무엇을 하는가"**를 현재형으로 작성한다. 미래의 나와 팀원이 읽는다고 생각하자.

### 4-5. 이력 확인 (log)

```bash
# 전체 이력
git log

# 한 줄 요약
git log --oneline

# 최근 5개만
git log --oneline -5
```

출력 예시:

```
a1b2c3d (HEAD -> main) 회원가입 이메일 유효성 검사 추가
f4e5d6c 로그인 API 구현
7890abc 프로젝트 초기 설정
```

💡 **HEAD**: 현재 내가 위치한 커밋을 가리키는 포인터.

💡 **해시(a1b2c3d)**: 각 커밋의 고유 ID. SHA-1 알고리즘으로 생성된다.

---

## 5. .gitignore — 추적 제외 설정

프로젝트 루트에 `.gitignore` 파일을 만들어 Git이 무시할 파일/폴더를 지정한다.

```gitignore
# IDE 설정 파일
.idea/
.vscode/

# 빌드 결과물
build/
target/
*.class

# 환경 설정 (비밀번호, API 키 등)
.env
application-secret.yml

# OS 생성 파일
.DS_Store
Thumbs.db

# 의존성 폴더
node_modules/
```

⚠️ `.gitignore`는 **프로젝트 생성 직후 가장 먼저** 만든다. 한번 커밋된 파일은 `.gitignore`에 추가해도 계속 추적된다.

⚠️ **절대 커밋하면 안 되는 것**: 비밀번호, API 키, 데이터베이스 접속 정보. 한번 커밋되면 이력에 영구히 남는다.

---

## 6. GitHub 연동 — 원격 저장소

### 6-1. GitHub 저장소 생성

1. GitHub 접속 → 로그인
2. 우측 상단 `+` → `New repository`
3. Repository name 입력
4. Public / Private 선택
5. `Create repository` 클릭

📌 **Public**: 누구나 코드를 볼 수 있다. 포트폴리오 용도.
📌 **Private**: 나(와 초대한 사람)만 볼 수 있다. 과제/업무 용도.

### 6-2. 로컬 ↔ 원격 연결

```bash
# 원격 저장소 등록
git remote add origin https://github.com/유저명/저장소명.git

# 등록 확인
git remote -v
```

💡 **origin**: 원격 저장소의 별칭(alias). 관례적으로 `origin`을 사용한다.

💡 **remote**: 네트워크상에 있는 원격 저장소를 의미한다.

### 6-3. 푸시 (Push) — 로컬 → 원격

```bash
# 최초 1회: 기본 브랜치 설정과 함께 푸시
git push -u origin main

# 이후부터
git push
```

💡 **Push**: 로컬 저장소의 커밋을 원격 저장소에 업로드하는 것.

⚠️ push 전에 반드시 commit이 완료되어야 한다. 커밋하지 않은 변경사항은 push되지 않는다.

### 6-4. 풀 (Pull) — 원격 → 로컬

```bash
git pull origin main
```

💡 **Pull**: 원격 저장소의 최신 변경사항을 로컬로 가져와 병합하는 것.

📌 협업할 때는 작업 시작 전 항상 `git pull`을 먼저 실행하는 것이 좋다.

### 6-5. 클론 (Clone) — 원격 저장소 복제

```bash
git clone https://github.com/유저명/저장소명.git
```

💡 **Clone**: 원격 저장소 전체(코드 + 이력)를 로컬에 복사하는 것. `git init` + `git remote add` + `git pull`을 한번에 하는 것과 같다.

---

## 7. 전체 워크플로우 요약

```
[최초 1회]
  git init → git remote add origin URL → (작업) → git add . → git commit → git push -u origin main

[일상 작업 — 매일 반복]
  git pull                          ← 1. 최신 코드 가져오기
    ↓
  코드 작성 / 수정                    ← 2. 작업
    ↓
  git status                        ← 3. 변경 확인
    ↓
  git add 파일명                     ← 4. 스테이징
    ↓
  git commit -m "설명"               ← 5. 커밋
    ↓
  git push                          ← 6. 원격에 업로드

[다른 사람의 프로젝트 참여]
  git clone URL → (작업) → git add → git commit → git push
```

---

## 8. 자주 쓰는 명령어 한눈에 보기

| 명령어 | 용도 | 사용 빈도 |
|--------|------|-----------|
| `git init` | 새 저장소 초기화 | 프로젝트당 1회 |
| `git clone URL` | 원격 저장소 복제 | 프로젝트당 1회 |
| `git status` | 현재 상태 확인 | ★★★★★ |
| `git add 파일` | 스테이징에 추가 | ★★★★★ |
| `git commit -m "msg"` | 변경사항 저장 | ★★★★★ |
| `git push` | 원격에 업로드 | ★★★★☆ |
| `git pull` | 원격에서 가져오기 | ★★★★☆ |
| `git log --oneline` | 커밋 이력 확인 | ★★★☆☆ |
| `git remote -v` | 원격 저장소 확인 | ★★☆☆☆ |
| `git diff` | 변경 내용 비교 | ★★★☆☆ |

---

## 9. 실습 과제

### 실습 1: 로컬 Git 기본 흐름 (15분)

```bash
# 1. 프로젝트 폴더 생성 및 초기화
mkdir hello-git
cd hello-git
git init

# 2. 파일 생성
echo "# Hello Git" > README.md

# 3. 상태 확인 → add → commit
git status
git add README.md
git commit -m "프로젝트 초기 설정: README 추가"

# 4. 파일 수정 후 다시 커밋
echo "Git 연습 프로젝트입니다." >> README.md
git status
git add README.md
git commit -m "README에 프로젝트 설명 추가"

# 5. 이력 확인
git log --oneline
```

### 실습 2: GitHub 연동 (15분)

```bash
# 1. GitHub에서 새 repository 생성 (웹 브라우저)
# 2. 로컬과 연결
git remote add origin https://github.com/본인계정/hello-git.git

# 3. 푸시
git push -u origin main

# 4. GitHub 웹에서 코드가 올라갔는지 확인
```

### 실습 3: 클론 및 수정 (15분)

```bash
# 1. 다른 폴더에서 내 저장소 클론
cd ~
git clone https://github.com/본인계정/hello-git.git hello-git-clone

# 2. 클론된 폴더에서 파일 추가
cd hello-git-clone
echo "public class App { }" > App.java

# 3. .gitignore 생성
echo "*.class" > .gitignore

# 4. 커밋 & 푸시
git add .
git status          # .gitignore가 *.class를 제외하는지 확인
git commit -m "App.java 및 .gitignore 추가"
git push
```

---

## 10. 트러블슈팅 — 자주 만나는 상황

### "push가 거부됨 (rejected)"

```bash
# 원인: 원격에 내 로컬에 없는 커밋이 있음
# 해결: pull 먼저 실행
git pull origin main
# 충돌이 없으면 자동 병합 후 다시 push
git push
```

### "커밋할 게 없다고 나옴"

```bash
# 원인: git add를 안 했거나, 변경사항이 없음
git status    # 먼저 상태 확인
git add .     # 변경 파일 스테이징
git commit -m "메시지"
```

### "main vs master 브랜치"

```bash
# 최근 Git은 기본 브랜치가 main이지만, 구버전은 master
# 기본 브랜치명 통일 (최초 1회)
git config --global init.defaultBranch main
```

📌 2020년 이후 GitHub는 기본 브랜치 이름을 `master`에서 `main`으로 변경했다. 수업에서는 `main`을 사용한다.

---

## 부록: 용어 정리

| 용어 | 설명 |
|------|------|
| **Repository (저장소)** | Git이 파일 이력을 관리하는 프로젝트 단위 |
| **Commit (커밋)** | 변경사항의 스냅샷을 저장소에 기록 |
| **Stage (스테이징)** | 커밋할 파일을 선별하는 과정 |
| **Push (푸시)** | 로컬 커밋을 원격 저장소로 전송 |
| **Pull (풀)** | 원격 저장소의 변경사항을 로컬로 가져와 병합 |
| **Clone (클론)** | 원격 저장소 전체를 로컬에 복제 |
| **Remote (리모트)** | 네트워크상의 원격 저장소 |
| **Branch (브랜치)** | 독립적인 작업 흐름을 만드는 기능 (다음 수업에서 다룸) |
| **HEAD** | 현재 위치한 브랜치/커밋을 가리키는 포인터 |
| **.gitignore** | Git이 무시할 파일 목록을 정의하는 설정 파일 |
| **Hash (해시)** | 커밋을 식별하는 고유 ID (예: a1b2c3d) |
| **Working Directory** | 실제 파일을 편집하는 작업 공간 |
| **DVCS** | 분산 버전 관리 시스템. 각 개발자가 전체 이력을 가짐 |
