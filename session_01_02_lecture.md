# 백엔드 양성과정 강의자료 - 1~2회차

> 전체 48회차 중 도입부. Spring Boot 개발을 시작하기 전 **개발환경**과 **네트워크 이해**를 확보하는 단계.
> 각 회차 4시간 (50분 × 4교시), 실습 비중 60% 이상.

---

# 📘 1회차 | 과정 OT & 개발환경 & 네트워크 기초 I

## 🎯 학습 목표
- 과정 전체 로드맵과 풀스택 개발자의 학습 방향을 이해한다
- JDK, IntelliJ, Gradle 기반 Spring Boot 개발환경을 구축한다
- Spring Initializr로 첫 프로젝트를 생성하고 실행·디버깅한다
- OSI 7계층, TCP/IP, HTTP 프로토콜의 구조를 설명할 수 있다
- 개발자도구/curl로 HTTP 요청-응답을 직접 분석할 수 있다

## 🗂 수업 구성 (50분 × 4)

| 교시 | 주제 | 이론 : 실습 |
|---|---|---|
| 1 | 과정 OT + 로드맵 + 개발환경 구축 | 30:20 |
| 2 | Spring Boot 첫 프로젝트 + 네트워크 개요 | 25:25 |
| 3 | HTTP 프로토콜 완전 정복 | 30:20 |
| 4 | **실습 블록** - HTTP 분석 실전 | 5:45 |

---

## ⏱ 1교시 - 과정 OT & 개발환경 구축 (50분)

### 1-1. 과정 소개 (10분)
- 48회차 로드맵 한 장 설명 (Part 1~9)
- **산출물 관점 목표**: Level 프로젝트 4개 + 최종 프로젝트 1개 → GitHub 포트폴리오 5개
- **학습 약속 3가지**
  1. 매 회차 GitHub에 코드 푸시 (커밋 이력 = 성장 기록)
  2. 질문은 항상 "내가 시도한 것 + 결과 + 가설" 순서로
  3. 에러 메시지는 끝까지 읽기

### 1-2. 백엔드/풀스택 개발자 로드맵 (10분)
```
[언어·기초]  Java ──────┐
                        ▼
[프레임워크] Spring Boot + JPA
                        │
[데이터]     MySQL ─────┤
                        │
[인증/테스트] Security + JUnit
                        │
[프론트]     JS/React ──┤  ← 풀스택 전환점
                        │
[인프라]     Docker + GitHub Actions + AWS
                        ▼
              실전 프로젝트 + 취업
```

### 1-3. 개발환경 구축 실습 (30분)

#### (1) JDK 설치 확인
```bash
# 버전 확인 (JDK 17 또는 21 기준)
java -version
javac -version
echo $JAVA_HOME     # macOS/Linux
echo %JAVA_HOME%    # Windows
```
- 미설치 시: **Eclipse Temurin 21** 권장 (https://adoptium.net)
- `JAVA_HOME` 환경변수 설정 필수

#### (2) IntelliJ IDEA 세팅 포인트
- **Community vs Ultimate**: 교육용은 Community로 충분, Spring 전용 지원은 Ultimate
- 필수 플러그인 확인: Gradle, Git, Spring Boot (Ultimate), Lombok
- **단축키 TOP 10 (체화 필수)**

| 기능 | Windows/Linux | macOS |
|---|---|---|
| 클래스 찾기 | `Ctrl+N` | `⌘+O` |
| 파일 찾기 | `Ctrl+Shift+N` | `⌘+Shift+O` |
| 전역 검색 | `Shift` 두 번 | `Shift` 두 번 |
| 메서드 이동 | `Ctrl+B` | `⌘+B` |
| 리팩토링 | `Ctrl+Alt+Shift+T` | `⌃+T` |
| 자동 import | `Alt+Enter` | `⌥+Enter` |
| 줄 복제 | `Ctrl+D` | `⌘+D` |
| 멀티커서 | `Alt+Shift+Click` | `⌥+Click` |
| Run | `Shift+F10` | `⌃+R` |
| Debug | `Shift+F9` | `⌃+D` |

#### (3) Gradle 캐시 위치 확인
```bash
# ~/.gradle/caches 에 의존성 캐싱됨
# 회사/학원 프록시 환경이면 ~/.gradle/gradle.properties에 프록시 설정
```

---

## ⏱ 2교시 - Spring Boot 첫 프로젝트 + 네트워크 개요 (50분)

### 2-1. Spring Initializr로 프로젝트 생성 (15분)

**https://start.spring.io**

| 항목 | 값 |
|---|---|
| Project | Gradle - Groovy |
| Language | Java |
| Spring Boot | 3.3.x (최신 안정버전) |
| Group | com.example |
| Artifact | hello |
| Package name | com.example.hello |
| Packaging | Jar |
| Java | 21 |
| Dependencies | Spring Web, Spring Boot DevTools, Lombok |

다운로드 → 압축해제 → IntelliJ에서 `build.gradle` 열기 → **Open as Project**

### 2-2. 첫 번째 컨트롤러 (10분)

```java
// src/main/java/com/example/hello/HelloController.java
package com.example.hello;

import org.springframework.web.bind.annotation.*;

@RestController
public class HelloController {

    @GetMapping("/hello")
    public String hello(@RequestParam(defaultValue = "World") String name) {
        return "Hello, " + name + "!";
    }
}
```

실행 → 브라우저에서 확인
- http://localhost:8080/hello
- http://localhost:8080/hello?name=Spring

> 💡 **디버거 실습 포인트**: `return` 라인에 breakpoint → Debug 실행 → `?name=Claude` 호출 → 변수 값 확인

### 2-3. 네트워크 왜 배워야 하나? (5분)

백엔드 개발자가 실무에서 겪는 문제들:
- "CORS 에러가 떠요" → 동일출처 정책 이해 필요
- "API는 되는데 프론트에선 안 돼요" → 헤더/쿠키/토큰 이해 필요
- "HTTPS로 바꿨더니 작동 안 해요" → TLS/인증서 이해 필요
- "왜 GET은 되는데 POST는 404죠?" → HTTP 메서드/라우팅 이해 필요

### 2-4. OSI 7계층 vs TCP/IP 4계층 (10분)

```
OSI 7계층              TCP/IP 4계층         예시
──────────────────────────────────────────────────
7. 응용 (Application)  ┐
6. 표현 (Presentation) ├→  응용 계층       HTTP, HTTPS, FTP, DNS
5. 세션 (Session)      ┘
4. 전송 (Transport)    →  전송 계층       TCP, UDP
3. 네트워크 (Network)  →  인터넷 계층     IP, ICMP
2. 데이터링크 (Data)   ┐
1. 물리 (Physical)     ┘→  네트워크 접근   Ethernet, Wi-Fi
```

**핵심 요지 (외울 필요는 없음, 이해만)**:
- HTTP 요청 하나가 나가면 → 응용(HTTP) → 전송(TCP 패킷 분할) → 인터넷(IP 주소로 라우팅) → 물리(전기/전파 신호)
- 문제는 계층별로 진단해야 한다: `ping`(L3), `telnet`(L4), 브라우저(L7)

### 2-5. IP, Port, DNS, URL (10분)

```
URL 구조 분해:
https://api.example.com:8443/v1/users/42?sort=desc#profile
└──┬──┘   └────┬────┘ └┬─┘└────┬────┘└───┬────┘└──┬──┘
  scheme     host    port     path      query   fragment
```

- **IP**: 서버의 집주소 (IPv4: 4바이트, IPv6: 16바이트)
- **Port**: 서버 안의 방 번호 (0~65535, 웰노운 포트 0~1023)
- **DNS**: 도메인 → IP 변환 (nslookup, dig로 확인 가능)
- **대표 포트**: 80(HTTP), 443(HTTPS), 22(SSH), 3306(MySQL), 6379(Redis)

---

## ⏱ 3교시 - HTTP 프로토콜 완전 정복 (50분)

### 3-1. HTTP 메시지 구조 (10분)

**요청 (Request)**
```http
POST /api/users HTTP/1.1              ← Request Line
Host: api.example.com                 ┐
Content-Type: application/json        ├ Headers
Authorization: Bearer eyJhbGc...      ┘
                                      ← 빈 줄
{                                     ┐
  "name": "Claude",                   ├ Body
  "email": "claude@example.com"       │
}                                     ┘
```

**응답 (Response)**
```http
HTTP/1.1 201 Created                  ← Status Line
Content-Type: application/json        ┐
Location: /api/users/42               ├ Headers
Date: Mon, 15 Apr 2026 10:00:00 GMT   ┘
                                      ← 빈 줄
{                                     ┐
  "id": 42,                           ├ Body
  "name": "Claude"                    │
}                                     ┘
```

### 3-2. HTTP 메서드 & 멱등성 (10분)

| 메서드 | 용도 | 멱등성 | 안전성 | Body |
|---|---|---|---|---|
| GET | 조회 | ✅ | ✅ | ❌ |
| POST | 생성/임의처리 | ❌ | ❌ | ✅ |
| PUT | 전체 교체 | ✅ | ❌ | ✅ |
| PATCH | 부분 수정 | ❌* | ❌ | ✅ |
| DELETE | 삭제 | ✅ | ❌ | 선택 |
| HEAD | 헤더만 조회 | ✅ | ✅ | ❌ |
| OPTIONS | 허용 메서드 조회 | ✅ | ✅ | ❌ |

> **멱등성(Idempotent)**: 같은 요청을 N번 보내도 결과가 동일. PATCH는 구현에 따라 다를 수 있음.
> 실무 포인트: 결제 API는 반드시 멱등키(Idempotency-Key)로 중복 방지

### 3-3. HTTP 상태코드 (15분)

```
1xx Informational   거의 사용 안 함
2xx Success         성공
3xx Redirection     리다이렉트
4xx Client Error    클라이언트 잘못
5xx Server Error    서버 잘못
```

**반드시 외워야 할 코드**:

| 코드 | 의미 | 사용 시점 |
|---|---|---|
| 200 | OK | 일반 성공 |
| 201 | Created | POST로 리소스 생성 완료 |
| 204 | No Content | DELETE 성공 / 응답 바디 없음 |
| 301 | Moved Permanently | 영구 이동 (SEO 영향) |
| 302 | Found | 임시 이동 |
| 304 | Not Modified | 캐시 유효 |
| **400** | Bad Request | 요청 형식 오류 (유효성 실패) |
| **401** | Unauthorized | **인증** 안 됨 (로그인 필요) |
| **403** | Forbidden | **인가** 안 됨 (권한 없음) |
| **404** | Not Found | 리소스 없음 |
| 405 | Method Not Allowed | 메서드 미지원 |
| 409 | Conflict | 중복/충돌 (이메일 중복 등) |
| 422 | Unprocessable Entity | 유효성 검증 실패 |
| 429 | Too Many Requests | 레이트 리밋 |
| **500** | Internal Server Error | 서버 내부 오류 |
| 502 | Bad Gateway | 게이트웨이/프록시 오류 |
| 503 | Service Unavailable | 서비스 일시 중단 |
| 504 | Gateway Timeout | 업스트림 타임아웃 |

> **가장 헷갈리는 쌍**: 401 vs 403
> - 401: 너 누구야? (토큰 없음/만료)
> - 403: 너 누군지는 아는데, 이거 못 봐 (권한 부족)

### 3-4. 주요 HTTP 헤더 (15분)

**요청 헤더**
```http
Host: api.example.com
User-Agent: Mozilla/5.0 ...
Accept: application/json
Accept-Language: ko-KR
Content-Type: application/json; charset=UTF-8
Content-Length: 128
Authorization: Bearer eyJhbGc...
Cookie: session=abc123
Origin: https://myapp.com            ← CORS 관련
Referer: https://myapp.com/login
```

**응답 헤더**
```http
Content-Type: application/json
Content-Length: 256
Set-Cookie: session=xyz789; HttpOnly; Secure
Cache-Control: no-cache
Access-Control-Allow-Origin: *        ← CORS 관련
Location: /api/users/42               ← 리다이렉트/생성된 리소스
```

---

## ⏱ 4교시 - 🔥 실습 블록: HTTP 분석 실전 (50분)

> 이 교시는 **100% 실습**. 수강생이 직접 키보드를 치는 시간.

### 실습 1. 크롬 개발자도구로 실제 웹 트래픽 분석 (15분)

**과제**: 포털 사이트 접속 시 오가는 요청을 분석하라.

```
[단계]
1. 크롬 개발자도구 열기 (F12) → Network 탭
2. "Disable cache" 체크 → Preserve log 체크
3. https://www.naver.com 접속
4. 다음 질문에 답하기:
   ① 첫 번째 요청(document)의 상태 코드는?
   ② 총 몇 개의 요청이 발생했는가?
   ③ 이미지(img) 타입 중 하나를 골라 Content-Type은?
   ④ Response Headers에서 Set-Cookie가 있는 요청은?
   ⑤ 가장 느린 요청의 Timing 분석 (DNS, Connect, TTFB, Download 구분)
```

**확장 과제**: 로그인 페이지 → 로그인 버튼 클릭 시 요청의 메서드, 상태코드, 헤더 확인

### 실습 2. curl로 HTTP 요청 직접 보내기 (20분)

**사전 준비**: 테스트용 퍼블릭 API `https://jsonplaceholder.typicode.com`

```bash
# 🔹 실습 2-1. GET 요청 (헤더 포함 출력)
curl -v https://jsonplaceholder.typicode.com/posts/1

# 🔹 실습 2-2. 응답 헤더만 보기
curl -I https://jsonplaceholder.typicode.com/posts/1

# 🔹 실습 2-3. POST로 JSON 전송
curl -X POST https://jsonplaceholder.typicode.com/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"hello","body":"world","userId":1}'

# 🔹 실습 2-4. 상태코드만 출력
curl -o /dev/null -s -w "%{http_code}\n" https://jsonplaceholder.typicode.com/posts/1

# 🔹 실습 2-5. 존재하지 않는 경로 → 404 확인
curl -i https://jsonplaceholder.typicode.com/nonexistent

# 🔹 실습 2-6. 커스텀 헤더 추가
curl -H "Authorization: Bearer my-token-123" \
     -H "X-Custom-Header: test" \
     https://jsonplaceholder.typicode.com/posts/1
```

**퀴즈** (수강생이 직접 작성해보기):
1. `DELETE /posts/1` 요청을 보내고 상태코드 확인
2. `PUT /posts/1`로 title 수정 요청
3. `GET /posts?userId=1`로 쿼리스트링 필터링

### 실습 3. 내가 만든 Spring Boot API를 분석하기 (15분)

2교시에 만든 `HelloController`를 분석 대상으로 삼는다.

```bash
# 앱 실행 중인 상태에서

# 🔹 실습 3-1. 기본 호출
curl -v http://localhost:8080/hello

# 🔹 실습 3-2. 쿼리 파라미터
curl -v "http://localhost:8080/hello?name=Spring"

# 🔹 실습 3-3. 존재하지 않는 경로 (Spring 기본 에러 응답 확인)
curl -i http://localhost:8080/notfound

# 🔹 실습 3-4. HEAD 요청
curl -I http://localhost:8080/hello
```

**분석 과제 (노트에 작성)**:
1. 응답 헤더 `Content-Type`은 무엇이며 왜 그런가?
2. 기본 에러(404) 응답의 Body 구조는?
3. `Server` 헤더가 있는가? 프로덕션에서 노출하면 왜 위험한가?

### 🎓 1회차 체크리스트

수강생 자가 점검:
- [ ] JDK, IntelliJ, Gradle이 정상 작동한다
- [ ] Spring Boot 프로젝트를 생성하고 실행할 수 있다
- [ ] URL의 각 부분(scheme/host/port/path/query)을 설명할 수 있다
- [ ] GET/POST/PUT/PATCH/DELETE의 차이를 설명할 수 있다
- [ ] 401과 403의 차이를 예시로 설명할 수 있다
- [ ] curl로 GET/POST/PUT/DELETE 요청을 보낼 수 있다
- [ ] 개발자도구 Network 탭에서 요청/응답을 분석할 수 있다

### 📚 과제 (다음 회차 전까지)
1. `HelloController`에 `/echo?message=...` 엔드포인트 추가 → 받은 메시지를 대문자로 변환해 반환
2. curl로 직접 호출 스크린샷 → 개인 GitHub 저장소에 `session01/` 폴더로 푸시
3. 401/403을 겪은 실제 사이트 경험을 한 가지씩 적어오기 (선택)

---

# 📗 2회차 | 네트워크 기초 II - HTTPS, REST, CORS

## 🎯 학습 목표
- HTTPS/TLS의 동작 원리와 인증서 검증 과정을 설명할 수 있다
- REST 아키텍처의 제약조건과 실무에서의 설계 원칙을 이해한다
- 쿠키/세션/토큰 기반 인증의 차이를 구분할 수 있다
- 동일출처 정책(SOP)과 CORS를 실전에서 진단하고 해결할 수 있다
- Postman 컬렉션을 만들어 REST API를 체계적으로 테스트할 수 있다

## 🗂 수업 구성 (50분 × 4)

| 교시 | 주제 | 이론 : 실습 |
|---|---|---|
| 1 | HTTPS, TLS/SSL, 인증서 | 35:15 |
| 2 | REST 아키텍처 & 쿠키/세션/토큰 | 35:15 |
| 3 | CORS, 동일출처 정책, 프록시 | 25:25 |
| 4 | **실습 블록** - Postman + REST API 실전 | 5:45 |

---

## ⏱ 1교시 - HTTPS, TLS/SSL, 인증서 (50분)

### 1-1. 왜 HTTPS가 필수인가? (10분)

**HTTP의 3가지 문제**:
1. **도청 (Eavesdropping)**: 평문 전송 → 와이파이 스니핑으로 쿠키/비밀번호 탈취
2. **변조 (Tampering)**: 중간자가 응답을 바꿔치기 (광고 삽입, 악성코드 주입)
3. **위장 (Spoofing)**: 가짜 서버가 진짜인 척

**HTTPS가 해결하는 것**:
- 암호화 (Confidentiality)
- 무결성 (Integrity)
- 인증 (Authentication)

### 1-2. 대칭키 vs 비대칭키 (10분)

```
대칭키 (Symmetric)
  같은 키로 암호화·복호화 → 빠름, 하지만 키 공유가 문제
  예: AES

비대칭키 (Asymmetric / Public Key)
  공개키로 암호화 → 개인키로만 복호화 → 키 공유 문제 해결, 하지만 느림
  예: RSA, ECDSA

TLS는 두 방식을 조합:
  1) 비대칭키로 대칭키를 "안전하게 공유"
  2) 이후 실제 데이터는 대칭키로 "빠르게 암호화"
```

### 1-3. TLS Handshake (간략화된 버전) (15분)

```
Client                                    Server
  │                                         │
  │──── ClientHello (지원 암호 목록) ────→│
  │                                         │
  │←── ServerHello + 인증서 + 공개키 ─────│
  │                                         │
  │ [인증서 검증: CA 서명 확인, 도메인 일치, 만료 확인]
  │                                         │
  │──── 대칭키(pre-master) 암호화 전송 ──→│
  │     (서버 공개키로 암호화)              │
  │                                         │
  │     양쪽에서 세션키 생성               │
  │                                         │
  │←===== 이후 세션키로 대칭키 통신 ======→│
```

**인증서(Certificate) 안의 핵심 정보**:
- 도메인 이름 (CN, SAN)
- 공개키
- 발급자 (CA)
- 유효기간
- CA의 디지털 서명

**검증 과정**:
```
내 서버 인증서 → 중간 CA 인증서 → 루트 CA (브라우저/OS가 신뢰)
                      서명 검증 연쇄 (Chain of Trust)
```

### 1-4. 실습: 실제 인증서 들여다보기 (15분)

```bash
# 🔹 1. OpenSSL로 인증서 정보 보기
openssl s_client -connect google.com:443 -servername google.com < /dev/null 2>/dev/null | \
  openssl x509 -noout -subject -issuer -dates

# 예상 출력:
# subject=CN = *.google.com
# issuer=C = US, O = Google Trust Services, CN = WR2
# notBefore=...
# notAfter=...

# 🔹 2. 인증서 전체 정보
openssl s_client -connect google.com:443 -servername google.com < /dev/null 2>/dev/null | \
  openssl x509 -text -noout | head -40

# 🔹 3. 크롬에서 보기
#   주소창 자물쇠 → 인증서 → Details
#   → 체인, 유효기간, 공개키 알고리즘 확인
```

**분석 과제**:
1. 현재 접속 중인 사이트의 인증서 발급자는?
2. 루트 CA까지 몇 단계인가?
3. 인증서가 만료 며칠 전인가?

---

## ⏱ 2교시 - REST 아키텍처 & 쿠키/세션/토큰 (50분)

### 2-1. REST란 무엇인가? (15분)

**Roy Fielding의 REST 6가지 제약조건**:
1. **Client-Server**: 관심사 분리
2. **Stateless**: 서버는 클라이언트 상태를 저장하지 않음 (매 요청에 필요한 모든 정보 포함)
3. **Cacheable**: 응답은 캐시 가능 여부를 명시
4. **Uniform Interface**: 일관된 인터페이스 (URI + HTTP 메서드)
5. **Layered System**: 중간 계층(프록시, 게이트웨이) 허용
6. **Code on Demand** (선택): 클라이언트에 코드 전송 가능

### 2-2. REST API 설계 원칙 (실무 편) (15분)

**좋은 예 vs 나쁜 예**

```
❌ 나쁜 설계 (RPC 스타일)                ✅ 좋은 설계 (리소스 중심)
─────────────────────────────           ─────────────────────────────
GET  /getUserList                        GET    /users
POST /createUser                         POST   /users
POST /updateUser?id=1                    PUT    /users/1
POST /deleteUser?id=1                    DELETE /users/1
GET  /getPostsByUser?uid=1               GET    /users/1/posts
```

**설계 체크리스트**:
- [ ] URL에 동사 대신 **명사(리소스)**
- [ ] 리소스는 **복수형** (users, posts, orders)
- [ ] 계층 관계는 `/users/1/posts` 형태
- [ ] 상태 변경은 **HTTP 메서드로** 표현
- [ ] 상태코드를 정확히 사용 (200/201/204/400/401/403/404/409...)
- [ ] 페이징은 쿼리스트링: `?page=0&size=20&sort=createdAt,desc`
- [ ] 필터링: `?status=active&category=tech`

### 2-3. 쿠키 / 세션 / 토큰 (20분)

#### 쿠키 (Cookie)
```http
# 서버 → 클라이언트
Set-Cookie: SESSIONID=abc123; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=3600

# 클라이언트 → 서버 (자동 첨부)
Cookie: SESSIONID=abc123
```

**주요 옵션**:
- `HttpOnly`: JS에서 접근 불가 (XSS 방어)
- `Secure`: HTTPS에서만 전송
- `SameSite=Strict/Lax/None`: CSRF 방어
- `Domain`, `Path`: 쿠키 유효 범위

#### 세션 (Session) 방식
```
[로그인]
Client ──── POST /login (id, pw) ────→ Server
                                        ├─ 세션 저장소에 sessionId 생성
Client ←─── Set-Cookie: SESSIONID ────┤
                                        │
[이후 요청]
Client ──── Cookie: SESSIONID ────────→ Server
                                        └─ 세션 저장소에서 유저 조회
```
- **장점**: 서버가 제어권 보유 (강제 로그아웃 쉬움)
- **단점**: 서버 확장 시 세션 공유 문제 (Redis 등 필요)

#### 토큰 (JWT) 방식
```
[로그인]
Client ──── POST /login (id, pw) ────→ Server
                                        ├─ JWT 생성 (서명 포함)
Client ←─── { "token": "eyJ..." } ────┤    (서버에 저장 안 함)
                                        │
[이후 요청]
Client ──── Authorization: Bearer ... → Server
                                        └─ JWT 서명 검증만 하면 됨
```
- **장점**: 서버 무상태 (수평 확장 쉬움)
- **단점**: 중도 무효화 어려움 (블랙리스트 필요)

**비교표**:
| 항목 | 세션 | JWT |
|---|---|---|
| 상태 | Stateful | Stateless |
| 서버 저장소 | 필요 | 불필요 |
| 확장성 | 낮음 (공유 필요) | 높음 |
| 즉시 무효화 | 쉬움 | 어려움 |
| 사이즈 | 작음 (ID만) | 큼 (정보 포함) |
| 전송 방식 | 주로 쿠키 | 주로 헤더 |

---

## ⏱ 3교시 - CORS, 동일출처 정책, 프록시 (50분)

### 3-1. 동일출처 정책 (Same-Origin Policy) (10분)

**Origin = Scheme + Host + Port**

```
기준: https://myapp.com

같은 출처
  https://myapp.com/page1             ✅
  https://myapp.com:443/page2         ✅ (443은 HTTPS 기본 포트)

다른 출처
  http://myapp.com                    ❌ (scheme 다름)
  https://api.myapp.com               ❌ (host 다름)
  https://myapp.com:8080              ❌ (port 다름)
```

**왜 필요한가?** 악성 사이트가 내 은행 쿠키로 요청 보내는 것 방지.

### 3-2. CORS란? (15분)

**CORS (Cross-Origin Resource Sharing)**: 서버가 "나는 다른 출처의 요청을 허용한다"고 명시하는 메커니즘.

```
[단순 요청 - Simple Request]
  GET, POST(Content-Type 제한) 등
  바로 요청 보냄

[Preflight 요청]
  PUT, DELETE, 커스텀 헤더, application/json 등
  브라우저가 실제 요청 전에 OPTIONS로 "물어봄"
```

**Preflight 흐름**:
```
[브라우저]                                      [서버]
    │                                              │
    │── OPTIONS /api/users ─────────────────────→│
    │    Origin: https://myapp.com                │
    │    Access-Control-Request-Method: PUT       │
    │    Access-Control-Request-Headers: Auth...  │
    │                                              │
    │←── 204 No Content ──────────────────────────│
    │    Access-Control-Allow-Origin: https://...│
    │    Access-Control-Allow-Methods: PUT, DEL   │
    │    Access-Control-Allow-Headers: Auth...    │
    │                                              │
    │── PUT /api/users/1 (실제 요청) ────────────→│
    │                                              │
    │←── 200 OK ──────────────────────────────────│
```

**실무 에러 예시**:
```
Access to fetch at 'https://api.myapp.com/users' from origin 'https://myapp.com'
has been blocked by CORS policy:
No 'Access-Control-Allow-Origin' header is present on the requested resource.
```

### 3-3. Spring Boot에서 CORS 설정 (10분)

```java
// 방법 1: 컨트롤러 어노테이션
@RestController
@CrossOrigin(origins = "https://myapp.com")
public class UserController { ... }

// 방법 2: 전역 설정 (권장)
@Configuration
public class CorsConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins("https://myapp.com", "http://localhost:3000")
                .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE")
                .allowedHeaders("*")
                .allowCredentials(true)
                .maxAge(3600);
    }
}
```

> ⚠️ `allowedOrigins("*")` + `allowCredentials(true)`는 동시 사용 불가 (보안 이슈)

### 3-4. 프록시 이해하기 (15분)

```
[Forward Proxy - 클라이언트 편]
  회사 내부 PC들 ─→ [Proxy] ─→ 외부 인터넷
  용도: 접근 제어, 캐싱, 로깅

[Reverse Proxy - 서버 편]
  인터넷 ─→ [Proxy] ─→ 내부 서버 1, 2, 3
  용도: 로드밸런싱, SSL 종단, 캐싱, 숨김
  예: Nginx, AWS ALB, CloudFront
```

**개발 시 활용**: CORS 우회용 개발 프록시
```js
// React (Vite) 예시 - vite.config.js
export default {
  server: {
    proxy: {
      '/api': 'http://localhost:8080'
    }
  }
}
// → 프론트(3000)에서 /api 호출 시 백엔드(8080)로 우회
// → 브라우저 입장에선 same-origin
```

---

## ⏱ 4교시 - 🔥 실습 블록: Postman + REST API 실전 (50분)

### 실습 1. Postman 환경 세팅 (10분)

1. Postman 다운로드·설치, 계정 생성
2. **Workspace** 만들기: "backend-course"
3. **Collection** 만들기: "Session 02 - REST Practice"
4. **Environment** 만들기:
   - `baseUrl` = `https://jsonplaceholder.typicode.com`
   - `localBaseUrl` = `http://localhost:8080`

### 실습 2. REST API 테스트 시나리오 (20분)

`jsonplaceholder.typicode.com`으로 CRUD 전체 사이클을 Postman Collection에 담는다.

```
📁 Session 02 - REST Practice
├── 📄 1. GET posts list          → GET  {{baseUrl}}/posts
├── 📄 2. GET single post          → GET  {{baseUrl}}/posts/1
├── 📄 3. GET posts by user        → GET  {{baseUrl}}/posts?userId=1
├── 📄 4. CREATE post              → POST {{baseUrl}}/posts
├── 📄 5. UPDATE post (PUT)        → PUT  {{baseUrl}}/posts/1
├── 📄 6. PATCH post               → PATCH {{baseUrl}}/posts/1
└── 📄 7. DELETE post              → DELETE {{baseUrl}}/posts/1
```

**각 요청에 대해 확인할 포인트** (수강생 체크리스트):
- [ ] HTTP 메서드와 상태코드가 설계 원칙에 맞는가?
- [ ] Request Headers의 `Content-Type`은?
- [ ] Response Headers의 `Content-Type`은?
- [ ] Body 형식과 크기는?
- [ ] Timing (응답 시간) 체크

**Postman Tests 탭 활용**:
```js
// 예: 상태코드 검증
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

// 예: 응답 시간 체크
pm.test("Response time < 500ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});

// 예: 응답 JSON 필드 검증
pm.test("Has id field", function () {
    const json = pm.response.json();
    pm.expect(json).to.have.property('id');
});
```

### 실습 3. 내 Spring Boot 앱에 CORS 실험 (15분)

**시나리오**: 간단한 HTML 파일에서 내 API를 호출 → CORS 에러 재현 → 해결

```java
// HelloController.java (2회차용 확장)
@RestController
public class HelloController {

    @GetMapping("/api/hello")
    public Map<String, String> hello(@RequestParam(defaultValue = "World") String name) {
        return Map.of("message", "Hello, " + name + "!");
    }
}
```

```html
<!-- 로컬에 test.html로 저장 → 더블클릭으로 열기(file://) -->
<!DOCTYPE html>
<html>
<body>
<button onclick="callApi()">Call API</button>
<pre id="result"></pre>
<script>
async function callApi() {
  try {
    const res = await fetch('http://localhost:8080/api/hello?name=Claude');
    const data = await res.json();
    document.getElementById('result').textContent = JSON.stringify(data, null, 2);
  } catch (e) {
    document.getElementById('result').textContent = 'ERROR: ' + e.message;
  }
}
</script>
</body>
</html>
```

**단계**:
1. 앱 실행 후 HTML 열기 → 버튼 클릭 → **CORS 에러 확인** (콘솔 로그)
2. 개발자도구 Network에서 요청 상태 관찰
3. `CorsConfig` 추가 → 앱 재시작 → 다시 호출 → 정상 응답 확인
4. **설정 다변화 실험**:
   - `allowedOrigins`를 잘못된 값으로 바꾸면?
   - `allowedMethods`에서 GET 제외하면?
   - Preflight 요청(OPTIONS)이 Network 탭에 보이는가?

### 실습 4. 미니 과제 (도전) (5분)

**요구사항**:
- `/api/echo` 엔드포인트 추가 (POST, JSON 수신 → JSON 반환)
- 클라이언트에서 `Content-Type: application/json`으로 호출
- **Preflight 요청이 발생하는지** Network 탭에서 확인
- 설계한 상태코드와 응답 구조를 정당화할 수 있어야 함

```java
record EchoRequest(String message) {}
record EchoResponse(String message, String upper, int length) {}

@PostMapping("/api/echo")
public EchoResponse echo(@RequestBody EchoRequest req) {
    return new EchoResponse(
        req.message(),
        req.message().toUpperCase(),
        req.message().length()
    );
}
```

### 🎓 2회차 체크리스트

- [ ] HTTPS의 암호화/무결성/인증 3가지 역할을 설명할 수 있다
- [ ] TLS Handshake의 개략적 흐름을 그림으로 그릴 수 있다
- [ ] 세션과 JWT의 장단점을 비교할 수 있다
- [ ] REST 설계 원칙에 따라 URL과 메서드를 결정할 수 있다
- [ ] Postman Collection으로 CRUD 테스트 시나리오를 만들 수 있다
- [ ] CORS 에러 메시지를 읽고 원인을 설명할 수 있다
- [ ] Spring Boot에서 CORS 설정을 작성하고 검증할 수 있다
- [ ] Preflight 요청이 언제 발생하는지 판별할 수 있다

### 📚 과제 (다음 회차 전까지)
1. Postman Collection을 **JSON으로 export** → GitHub에 `session02/postman-collection.json`로 커밋
2. 블로그/노션에 "**CORS란? 내가 겪은 에러와 해결**" 한 장 요약 글 작성
3. 자신의 HelloApp에 다음 엔드포인트 추가하고 Postman에서 테스트:
   - `GET /api/users` (하드코딩된 리스트 반환)
   - `POST /api/users` (요청 body를 그대로 반환 + 201 상태코드)
   - `GET /api/users/{id}` (id가 1~3이면 반환, 아니면 404)

---

## 📎 부록 - 강사 준비물 체크리스트

### 사전 준비
- [ ] 교실 네트워크에서 `jsonplaceholder.typicode.com` 접속 가능 확인
- [ ] 교실 네트워크에서 `start.spring.io` 접속 가능 확인
- [ ] Postman, curl, OpenSSL 설치된 강사 PC로 데모
- [ ] 프록시 환경이면 `~/.gradle/gradle.properties` 샘플 준비
- [ ] PC별 JDK 버전 편차 대비 (21 권장)

### 자주 나오는 트러블
| 증상 | 원인 | 해결 |
|---|---|---|
| Gradle sync 멈춤 | 프록시, 미러 | `gradle.properties` 프록시 설정 |
| `port 8080 already in use` | 다른 앱이 사용 중 | `server.port=8081` 또는 프로세스 종료 |
| 한글 깨짐 | 파일 인코딩 | IntelliJ → File Encoding UTF-8 |
| curl이 Windows에서 안 됨 | 구 Windows | Git Bash 사용 또는 Windows 10+ |
| 크롬에서 CORS 설정 후에도 막힘 | 캐시된 Preflight | 개발자도구 Disable cache 켜기 |
