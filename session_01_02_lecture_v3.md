# 백엔드 양성과정 강의자료 - 1~2회차 (v2, 용어 보강판)

> 구조는 유지, **용어 정의 / 기본 개념 / 왜 필요한가**를 곳곳에 박스로 추가.
> 💡 박스 = 정의 / 📌 박스 = 배경지식 / ⚠️ 박스 = 실무 주의점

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

> 💡 **용어 정의 - 프레임워크 vs 라이브러리**
> - **라이브러리 (Library)**: 내가 필요할 때 꺼내 쓰는 도구. 제어의 주체는 **내 코드**.
>   예: `Math.sqrt()` 내가 호출함
> - **프레임워크 (Framework)**: 정해진 틀 안에 내 코드를 끼워 넣는 방식. 제어의 주체는 **프레임워크**.
>   예: Spring이 내 Controller를 호출함 (이를 "제어의 역전, IoC"라고 함)
> - 쉬운 비유: 라이브러리는 "요리도구", 프레임워크는 "밀키트"

### 1-3. 개발환경 구축 실습 (30분)

#### (1) Java 실행 환경의 구조 이해

> 💡 **용어 정의 - JVM / JRE / JDK**
> - **JVM (Java Virtual Machine)**: Java 바이트코드(`.class`)를 실제 OS에서 실행시켜주는 가상머신.
>   "한 번 작성하면 어디서든 실행(Write Once, Run Anywhere)"을 가능하게 하는 핵심.
> - **JRE (Java Runtime Environment)**: JVM + 실행에 필요한 기본 라이브러리. **실행만** 할 수 있음.
> - **JDK (Java Development Kit)**: JRE + **컴파일러(javac)** + 개발 도구. **개발에 필요**한 풀셋.
>
> 포함 관계: `JDK ⊃ JRE ⊃ JVM`
> → 개발자는 반드시 **JDK**를 설치.

> 📌 **배경지식 - LTS란?**
> - **LTS (Long-Term Support)**: 장기 지원 버전. 안정성 중시.
> - Java는 LTS가 3년 주기로 나옴: 8 → 11 → 17 → 21.
> - 실무에선 LTS 버전을 선호. **본 과정은 JDK 21 권장**.

#### (2) JDK 설치 확인
```bash
java -version
javac -version
echo $JAVA_HOME     # macOS/Linux
echo %JAVA_HOME%    # Windows
```
- 미설치 시: **Eclipse Temurin 21** 권장 (https://adoptium.net)

> 💡 **용어 정의 - 환경변수 (Environment Variable)**
> OS가 프로그램을 실행할 때 참고하는 전역 설정값.
> - `JAVA_HOME`: JDK가 설치된 디렉터리 경로. Gradle/Maven이 이 경로를 보고 Java를 찾음.
> - `PATH`: 명령어(실행파일)를 찾을 때 참조하는 디렉터리 목록.

#### (3) IntelliJ IDEA 세팅 포인트

> 💡 **용어 정의 - IDE (Integrated Development Environment)**
> 통합 개발 환경. 코드 편집기 + 컴파일러 + 디버거 + 빌드도구 연동 + 버전관리까지 한 화면에서.
> - Java 대표 IDE: **IntelliJ IDEA**, Eclipse, VS Code(확장 설치)

- **Community vs Ultimate**: 교육용은 Community로 충분, Spring 전용 지원은 Ultimate
- 필수 플러그인 확인: Gradle, Git, Spring Boot (Ultimate), Lombok

> 💡 **용어 정의 - Lombok**
> 반복적인 코드(getter, setter, 생성자, toString 등)를 어노테이션으로 자동 생성해주는 라이브러리.
> 예: `@Getter @Setter` → 수십 줄의 getter/setter 자동 생성.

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

#### (4) 빌드 도구 이해

> 💡 **용어 정의 - 빌드 도구 (Build Tool)**
> 소스 코드를 실행 가능한 결과물로 만드는 전 과정을 자동화하는 도구.
> 하는 일: **의존성 다운로드 → 컴파일 → 테스트 → 패키징(JAR/WAR) → 배포**
> - **Maven**: XML(`pom.xml`) 기반. 역사 오래됨, 표준적.
> - **Gradle**: Groovy/Kotlin DSL(`build.gradle`) 기반. 빠름, 유연함, Spring Boot 최신 기본값.
> - 본 과정은 **Gradle** 사용.

> 💡 **용어 정의 - 의존성 (Dependency)**
> 내 프로젝트가 사용하는 외부 라이브러리.
> 예: `spring-boot-starter-web` 의존성을 추가하면 → Tomcat, Jackson, Spring MVC 등이 자동으로 딸려옴.
> Gradle은 이 의존성들을 인터넷의 **중앙 저장소(Maven Central)** 에서 자동 다운로드.

```bash
# macOS/Linux: ~/.gradle/caches 에 의존성 캐싱됨
# Windows:     %USERPROFILE%\.gradle\caches 에 의존성 캐싱됨
# 회사/학원 프록시 환경이면 ~/.gradle/gradle.properties에 프록시 설정
#   (Windows: %USERPROFILE%\.gradle\gradle.properties)
```

---

## ⏱ 2교시 - Spring Boot 첫 프로젝트 + 네트워크 개요 (50분)

### 2-1. Spring Initializr로 프로젝트 생성 (15분)

> 💡 **용어 정의 - Spring / Spring Boot**
> - **Spring Framework**: Java의 대표 백엔드 프레임워크. DI, AOP, 트랜잭션 관리 등 제공. 다만 설정이 복잡.
> - **Spring Boot**: Spring을 **"설정 없이 빠르게 시작"** 하도록 래핑한 도구.
>   - 내장 톰캣 → 바로 실행 가능
>   - 자동 설정(Auto-configuration) → 대부분 설정 기본값 제공
>   - Starter 의존성 → 관련 라이브러리 묶음 한 줄로 추가
> - **Spring Initializr**: Spring Boot 프로젝트를 웹에서 클릭 몇 번으로 생성해주는 사이트.

**https://start.spring.io**

| 항목 | 값 | 설명 |
|---|---|---|
| Project | Gradle - Groovy | 빌드 도구 선택 |
| Language | Java | |
| Spring Boot | 3.3.x | 메이저.마이너.패치 (최신 안정버전) |
| Group | com.example | 회사/조직 도메인 역순 (네임스페이스) |
| Artifact | hello | 프로젝트명 |
| Package name | com.example.hello | Group + Artifact 합친 것 |
| Packaging | Jar | 실행 가능한 파일 형식 |
| Java | 21 | |
| Dependencies | Spring Web, DevTools, Lombok | |

> 💡 **용어 정의 - JAR vs WAR**
> - **JAR (Java ARchive)**: Java 클래스 + 리소스를 묶은 파일. 독립 실행형. Spring Boot 기본.
> - **WAR (Web ARchive)**: 웹 애플리케이션용. 외부 톰캣 같은 서버에 배포. 레거시에서 많이 씀.

> 💡 **용어 정의 - Starter**
> Spring Boot가 제공하는 **의존성 묶음**. 한 번에 관련 라이브러리를 끌어옴.
> - `spring-boot-starter-web`: 웹 개발 (Tomcat + Spring MVC + Jackson)
> - `spring-boot-starter-data-jpa`: JPA (Hibernate + Spring Data)
> - `spring-boot-starter-security`: Spring Security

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

> 💡 **용어 정의 - 어노테이션 (Annotation)**
> `@`로 시작하는 메타데이터. 컴파일러나 프레임워크가 읽고 특별한 동작을 부여.
> - **`@RestController`**: "이 클래스는 REST API를 처리하는 컨트롤러다"라고 Spring에게 알림. 반환값을 JSON으로 변환.
> - **`@GetMapping("/hello")`**: "GET `/hello` 요청이 오면 이 메서드를 호출하라"
> - **`@RequestParam`**: 쿼리스트링(`?name=xxx`)의 값을 파라미터로 바인딩
> - `defaultValue`: 값이 없을 때 기본값

> 💡 **용어 정의 - Controller**
> MVC 패턴에서 요청을 받아 비즈니스 로직을 호출하고 응답을 돌려주는 계층.
> - Model: 데이터
> - View: 화면(HTML)
> - Controller: 요청/응답 제어
> → REST API에서는 View 대신 JSON을 반환 → `@RestController`

실행 → 브라우저에서 확인
- http://localhost:8080/hello
- http://localhost:8080/hello?name=Spring

> 📌 **배경지식 - localhost와 8080**
> - **localhost**: 내 컴퓨터를 가리키는 이름 (IP로는 `127.0.0.1`).
> - **8080**: Spring Boot가 기본으로 사용하는 **포트 번호**.
>   HTTP 기본 포트는 80인데, 개발용으로는 루트 권한이 필요 없는 8080을 관습적으로 씀.

> 💡 **디버거 실습 포인트**: `return` 라인에 breakpoint → Debug 실행 → `?name=Claude` 호출 → 변수 값 확인

### 2-3. 네트워크 왜 배워야 하나? (5분)

> 💡 **용어 정의 - 네트워크 / 프로토콜**
> - **네트워크 (Network)**: 둘 이상의 컴퓨터가 데이터를 주고받는 연결 체계.
> - **프로토콜 (Protocol)**: 통신 규칙/약속. "이런 형식으로 보내면 이런 형식으로 답하자"
>   현실 비유: 편지 규격(봉투 형식, 주소 쓰는 위치, 우표 붙이는 자리 등)

백엔드 개발자가 실무에서 겪는 문제들:
- "CORS 에러가 떠요" → 동일출처 정책 이해 필요
- "API는 되는데 프론트에선 안 돼요" → 헤더/쿠키/토큰 이해 필요
- "HTTPS로 바꿨더니 작동 안 해요" → TLS/인증서 이해 필요
- "왜 GET은 되는데 POST는 404죠?" → HTTP 메서드/라우팅 이해 필요

### 2-4. OSI 7계층 vs TCP/IP 4계층 (10분)

> 💡 **용어 정의 - 계층 모델 (Layered Model)**
> 네트워크 통신을 "여러 층으로 역할을 나눠서" 설계한 개념적 모델.
> 왜? **각 계층은 독립적으로 교체 가능**. 예: Wi-Fi(물리)가 바뀌어도 HTTP(응용)는 그대로.

```
OSI 7계층              TCP/IP 4계층         예시 프로토콜
──────────────────────────────────────────────────────────
7. 응용 (Application)  ┐
6. 표현 (Presentation) ├→  응용 계층       HTTP, HTTPS, FTP, DNS, SMTP
5. 세션 (Session)      ┘
4. 전송 (Transport)    →  전송 계층       TCP, UDP
3. 네트워크 (Network)  →  인터넷 계층     IP, ICMP
2. 데이터링크 (Data)   ┐
1. 물리 (Physical)     ┘→  네트워크 접근   Ethernet, Wi-Fi
```

> 💡 **용어 정의 - 주요 계층**
> - **응용 계층 (Application)**: 사용자가 보는 앱의 데이터 형식. HTTP가 여기.
> - **전송 계층 (Transport)**: 데이터가 **안전하게/빠르게** 가도록 책임. TCP(안전), UDP(빠름).
> - **인터넷 계층 (Internet)**: **주소(IP)로 길 찾기**. 라우팅.
> - **물리 계층**: 실제 전기/전파 신호.

> 💡 **용어 정의 - TCP vs UDP**
> - **TCP (Transmission Control Protocol)**: 연결 지향. 3-way handshake로 연결 후 전송. 데이터 순서/유실 보장. **HTTP/HTTPS는 TCP 기반**.
> - **UDP (User Datagram Protocol)**: 비연결. 빠르지만 유실 가능. 실시간 영상/게임에 유리.

> 💡 **용어 정의 - 패킷 (Packet)**
> 네트워크에서 전송되는 데이터의 조각. 큰 데이터는 여러 패킷으로 쪼개져 전송되고, 받는 쪽에서 다시 조립.

**핵심 요지 (외울 필요는 없음, 이해만)**:
- HTTP 요청 하나가 나가면 → 응용(HTTP) → 전송(TCP 패킷 분할) → 인터넷(IP 주소로 라우팅) → 물리(전기/전파)
- 문제는 계층별로 진단해야 한다: `ping`(L3), `telnet`(L4), 브라우저(L7)

> 📌 **배경지식 - 진단 도구**
> - `ping`: 상대방 서버가 살아있고 내 네트워크와 연결되는지 (IP 계층 진단)
> - `telnet host port`: 특정 포트가 열려있는지 (TCP 계층 진단)
> - `nslookup`/`dig`: 도메인이 어떤 IP로 풀리는지 (DNS 진단)
>
> ⚠️ **Windows 참고**: `ping`, `nslookup`은 Windows에서도 동일하게 사용 가능.
> `dig`는 Windows 기본 제공이 아님 → `nslookup`으로 대체.
> `telnet`은 Windows 기능 추가 필요: 설정 → 프로그램 → Windows 기능 켜기/끄기 → Telnet 클라이언트 체크.

### 2-5. IP, Port, DNS, URL (10분)

```
URL 구조 분해:
https://api.example.com:8443/v1/users/42?sort=desc#profile
└──┬──┘   └────┬────┘ └┬─┘└────┬────┘└───┬────┘└──┬──┘
  scheme     host    port     path      query   fragment
```

> 💡 **용어 정의 - IP 주소**
> 네트워크 상의 컴퓨터를 구분하는 주소.
> - **IPv4**: 4바이트 (예: `192.168.0.1`). 주소가 부족해지는 중.
> - **IPv6**: 16바이트 (예: `2001:db8::1`). 사실상 무한대.
> - **사설 IP**: `192.168.x.x`, `10.x.x.x`, `172.16~31.x.x` - 내부 네트워크용
> - **공인 IP**: 인터넷에서 유일한 주소

> 💡 **용어 정의 - Port (포트)**
> 한 컴퓨터 안에서 여러 프로그램을 구분하는 번호. 0~65535.
> - **웰노운 포트 (0~1023)**: 표준 서비스용 (80, 443, 22 등). 루트 권한 필요.
> - **등록 포트 (1024~49151)**: 애플리케이션용 (3306, 8080 등).
> - **동적 포트 (49152~65535)**: 임시 할당용.
> - 비유: **아파트 동=IP, 호수=포트**

**대표 포트**:
| 포트 | 서비스 | 비고 |
|---|---|---|
| 80 | HTTP | |
| 443 | HTTPS | |
| 22 | SSH | 서버 원격 접속 |
| 3306 | MySQL | |
| 5432 | PostgreSQL | |
| 6379 | Redis | |
| 8080 | 대체 HTTP | 개발용 관습 |

> 💡 **용어 정의 - DNS (Domain Name System)**
> 사람이 읽기 쉬운 **도메인 이름**을 **IP 주소**로 변환해주는 전 세계 분산 시스템.
> - `google.com` 입력 → DNS가 `142.250.x.x` 같은 IP로 변환 → 브라우저가 그 IP로 접속
> - 비유: **전화번호부**
> - 확인 방법: `nslookup google.com` (Windows/macOS/Linux 모두 동일)

> 💡 **용어 정의 - URL / URI / URN**
> - **URI (Uniform Resource Identifier)**: 리소스를 가리키는 식별자 (최상위 개념).
> - **URL (Uniform Resource Locator)**: 리소스의 **위치**를 표현. `https://...` 형태. 우리가 흔히 쓰는 것.
> - **URN**: 위치와 무관하게 이름만으로 식별. 실무에선 거의 안 씀.
> - 실무에선 URL ≈ URI로 혼용.

**URL 구성 요소**:
- **scheme**: 프로토콜 (`http`, `https`, `ftp`, `ws`)
- **host**: 서버 주소 (도메인 또는 IP)
- **port**: 포트 번호 (생략 시 scheme 기본값)
- **path**: 리소스 경로
- **query**: `?key=value&...` 형식의 추가 파라미터
- **fragment**: `#` 뒤. 브라우저 내부용 (서버 전송 X)

---

## ⏱ 3교시 - HTTP 프로토콜 완전 정복 (50분)

### 3-1. HTTP 메시지 구조 (10분)

> 💡 **용어 정의 - HTTP (HyperText Transfer Protocol)**
> 웹에서 클라이언트(브라우저)와 서버가 주고받는 **요청/응답 기반 프로토콜**.
> - **Stateless (무상태)**: 서버는 이전 요청을 기억하지 않음. 매 요청이 독립적.
>   → 이 성질 때문에 쿠키/세션/토큰 같은 보완 장치가 필요.
> - **Request-Response**: 클라이언트가 요청 → 서버가 응답. 서버가 먼저 말 걸지 않음.

> 💡 **용어 정의 - 클라이언트 / 서버**
> - **클라이언트 (Client)**: 요청하는 쪽 (브라우저, 모바일 앱, 다른 서버)
> - **서버 (Server)**: 요청을 받아 처리하고 응답하는 쪽

**요청 (Request)**
```http
POST /api/users HTTP/1.1              ← Request Line (메서드 + 경로 + 버전)
Host: api.example.com                 ┐
Content-Type: application/json        ├ Headers (부가 정보)
Authorization: Bearer eyJhbGc...      ┘
                                      ← 빈 줄 (헤더 끝 표시)
{                                     ┐
  "name": "Claude",                   ├ Body (실제 데이터)
  "email": "claude@example.com"       │
}                                     ┘
```

**응답 (Response)**
```http
HTTP/1.1 201 Created                  ← Status Line (버전 + 상태코드 + 설명)
Content-Type: application/json        ┐
Location: /api/users/42               ├ Headers
Date: Mon, 15 Apr 2026 10:00:00 GMT   ┘
                                      ← 빈 줄
{                                     ┐
  "id": 42,                           ├ Body
  "name": "Claude"                    │
}                                     ┘
```

> 💡 **용어 정의 - JSON (JavaScript Object Notation)**
> 데이터 교환 포맷. 사람도 기계도 읽기 쉬움. 현대 REST API의 사실상 표준.
> ```json
> { "key": "value", "num": 42, "list": [1, 2, 3] }
> ```
> - 타입: 문자열, 숫자, 불리언, null, 배열, 객체
> - 과거엔 XML을 많이 썼지만, 가볍고 JS 친화적인 JSON이 주류가 됨

### 3-2. HTTP 메서드 & 멱등성 (10분)

> 💡 **용어 정의 - HTTP 메서드**
> 요청의 **의도**를 표현하는 동사. 같은 URL이라도 메서드에 따라 다른 동작.
> 예: `/users/1` - GET(조회), PUT(수정), DELETE(삭제)

| 메서드 | 용도 | 멱등성 | 안전성 | Body |
|---|---|---|---|---|
| GET | 조회 | ✅ | ✅ | ❌ |
| POST | 생성/임의처리 | ❌ | ❌ | ✅ |
| PUT | 전체 교체 | ✅ | ❌ | ✅ |
| PATCH | 부분 수정 | ❌* | ❌ | ✅ |
| DELETE | 삭제 | ✅ | ❌ | 선택 |
| HEAD | 헤더만 조회 | ✅ | ✅ | ❌ |
| OPTIONS | 허용 메서드 조회 | ✅ | ✅ | ❌ |

> 💡 **용어 정의 - 멱등성 / 안전성**
> - **멱등성 (Idempotent)**: 같은 요청을 N번 반복해도 **결과(서버 상태)** 가 동일.
>   예: `DELETE /users/1`을 10번 해도 결과는 "1번 유저가 삭제된 상태".
>   반례: `POST /users`는 호출할 때마다 새 유저 생성 → 멱등 아님.
> - **안전성 (Safe)**: 서버 상태를 변경하지 않음. GET, HEAD만 해당.

> 💡 **용어 정의 - PUT vs PATCH**
> - **PUT**: **전체 교체**. 누락된 필드는 null로 초기화될 수 있음.
> - **PATCH**: **부분 수정**. 지정한 필드만 변경.
> 예: 유저가 `{ name, email, phone }` 을 가지고 있을 때
> - PUT `/users/1` with `{ name: "A" }` → email, phone이 사라질 수 있음
> - PATCH `/users/1` with `{ name: "A" }` → name만 변경

> ⚠️ **실무 주의점 - 멱등성과 결제**
> 결제 API는 반드시 멱등키(`Idempotency-Key` 헤더)로 중복 결제 방지.
> 네트워크 재시도 시 똑같은 결제가 두 번 되면 안 되므로.

### 3-3. HTTP 상태코드 (15분)

> 💡 **용어 정의 - 상태코드 (Status Code)**
> 서버가 응답할 때 붙이는 3자리 숫자. 요청 처리 결과의 "종류"를 알려줌.

```
1xx Informational   정보성 (거의 사용 안 함)
2xx Success         성공
3xx Redirection     리다이렉트 (다른 곳 가라)
4xx Client Error    클라이언트가 뭔가 잘못함
5xx Server Error    서버가 뭔가 잘못함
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

> 💡 **용어 정의 - 인증(Authentication) vs 인가(Authorization)**
> - **인증 (Authentication, authN)**: "너 **누구**야?" - 신원 확인. 로그인이 대표 예.
> - **인가 (Authorization, authZ)**: "너 **이거 해도 돼?**" - 권한 확인. 관리자만 가능한 기능 등.
> - **401 vs 403**
>   - 401: 신원 자체를 모름 (토큰 없음/만료) → 로그인하세요
>   - 403: 누군지는 아는데 이 자원엔 접근 불가 → 권한 없음

> 💡 **용어 정의 - 리다이렉트 (Redirect)**
> "네가 찾는 건 여기 없으니 저쪽으로 가봐" 라고 **다른 URL로 유도**하는 응답.
> 302 받으면 브라우저가 `Location` 헤더의 URL로 자동 이동.

### 3-4. 주요 HTTP 헤더 (15분)

> 💡 **용어 정의 - 헤더 (Header)**
> HTTP 요청/응답의 **부가 정보**. `키: 값` 형식.
> Body가 "편지 내용"이라면 Header는 "봉투에 적힌 부가정보 (발신자, 수신자, 우편종류)".

**요청 헤더 (자주 쓰는 것)**

| 헤더 | 의미 |
|---|---|
| `Host` | 요청 대상 도메인 |
| `User-Agent` | 클라이언트 정보 (브라우저 종류 등) |
| `Accept` | 응답으로 원하는 형식 (`application/json`) |
| `Accept-Language` | 선호 언어 |
| `Content-Type` | **요청 body의 형식** (`application/json`, `multipart/form-data` 등) |
| `Content-Length` | body 크기 (바이트) |
| `Authorization` | 인증 정보 (`Bearer 토큰`, `Basic ...`) |
| `Cookie` | 서버가 이전에 발급한 쿠키들 |
| `Origin` | **요청 보낸 출처** (CORS 핵심) |
| `Referer` | 이 요청을 발생시킨 페이지 URL |

**응답 헤더**

| 헤더 | 의미 |
|---|---|
| `Content-Type` | **응답 body의 형식** |
| `Content-Length` | body 크기 |
| `Set-Cookie` | **클라이언트에게 쿠키 설정하라**고 지시 |
| `Cache-Control` | 캐싱 정책 (`no-cache`, `max-age=3600` 등) |
| `Access-Control-Allow-Origin` | CORS 허용 출처 |
| `Location` | 리다이렉트 대상 / 새로 생성된 리소스 URL |

> 💡 **용어 정의 - Content-Type (MIME Type)**
> Body 데이터의 형식을 명시.
> - `application/json`: JSON
> - `application/x-www-form-urlencoded`: HTML 폼 기본 형식
> - `multipart/form-data`: 파일 업로드
> - `text/html`: HTML
> - `text/plain`: 일반 텍스트

> 💡 **용어 정의 - Bearer 토큰**
> `Authorization: Bearer eyJhbGc...` 형식.
> "**이 토큰을 들고 있는(Bearer) 사람은 인증된 사용자다**" 라는 의미. JWT에서 주로 사용.

---

## ⏱ 4교시 - 🔥 실습 블록: HTTP 분석 실전 (50분)

> 이 교시는 **100% 실습**. 수강생이 직접 키보드를 치는 시간.

### 실습 1. 크롬 개발자도구로 실제 웹 트래픽 분석 (15분)

> 💡 **용어 정의 - 개발자도구 (DevTools)**
> 브라우저에 내장된 개발자용 도구 모음. F12로 열림.
> - **Elements**: HTML 구조 보기
> - **Console**: JavaScript 실행/로그
> - **Network**: **HTTP 요청/응답 모니터링** ← 지금 쓸 것
> - **Sources**: JS 디버깅
> - **Application**: 쿠키/스토리지 확인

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

> 💡 **용어 정의 - 타이밍 지표**
> - **DNS**: 도메인 → IP 변환 시간
> - **Connect**: TCP 연결 시간
> - **TTFB (Time To First Byte)**: 요청 후 첫 바이트 받기까지. **서버 응답 속도 지표**.
> - **Download**: 응답 내용 받는 시간

**확장 과제**: 로그인 페이지 → 로그인 버튼 클릭 시 요청의 메서드, 상태코드, 헤더 확인

### 실습 2. curl로 HTTP 요청 직접 보내기 (20분)

> 💡 **용어 정의 - curl**
> 커맨드라인에서 HTTP 요청을 보내는 도구. 서버·API 테스트에서 표준급.
> 스크립트/자동화에서 많이 쓰여서 반드시 익숙해져야 함.
> 주요 옵션:
> - `-v`: verbose, 요청/응답 전체 출력
> - `-X METHOD`: HTTP 메서드 지정
> - `-H "헤더: 값"`: 헤더 추가
> - `-d '데이터'`: 요청 body
> - `-i`: 응답 헤더 포함
> - `-I`: HEAD 요청 (헤더만)
> - `-o 파일`: 응답을 파일로 저장 (`-o /dev/null` 하면 body 버림)
> - `-s`: silent 모드, 진행률 표시 숨김
> - `-w "포맷"`: 요청 완료 후 지정한 정보 출력 (예: `%{http_code}` → 상태코드)
>
> ⚠️ **Windows 참고**: Windows 10 이상에는 curl이 내장.
> 단, PowerShell에서는 `curl.exe`로 실행해야 진짜 curl이 동작 (아닐 시 Invoke-WebRequest 실행됨).
> **Git Bash를 사용하면 모든 명령이 macOS/Linux와 동일**하게 동작하므로 가장 권장.

**사전 준비**: 테스트용 퍼블릭 API `https://jsonplaceholder.typicode.com`

> 📌 **배경지식 - JSONPlaceholder**
> 학습·테스트용 무료 Fake REST API. 실제 데이터 변경 없이 요청/응답만 흉내냄.
> 사용자/게시글/댓글 등 샘플 리소스 제공.

> ⚠️ **Windows 실습 환경 안내**
> - **Git Bash (권장)**: Git 설치 시 함께 설치됨. 아래 명령어가 수정 없이 그대로 동작.
> - **CMD/PowerShell**: 일부 명령의 따옴표, 줄바꿈, 경로가 다름. 각 실습마다 Windows CMD 버전을 별도 표기.
> - **PowerShell**에서는 `curl` 대신 반드시 `curl.exe`를 사용 (안 붙이면 Invoke-WebRequest가 실행됨).

```bash
# ────────────────────────────────────────
# 🖥️ Git Bash / macOS / Linux 공통
# ────────────────────────────────────────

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

```cmd
:: ────────────────────────────────────────
:: 🪟 Windows CMD 버전 (달라지는 명령만)
:: ────────────────────────────────────────

:: 🔹 실습 2-1, 2-2, 2-5는 동일하게 사용 가능

:: 🔹 실습 2-3. POST로 JSON 전송
::   - 줄바꿈: \ 대신 ^ 사용
::   - JSON 따옴표: 작은따옴표(') 사용 불가, 큰따옴표(")를 \"로 이스케이프
curl.exe -X POST https://jsonplaceholder.typicode.com/posts ^
  -H "Content-Type: application/json" ^
  -d "{\"title\":\"hello\",\"body\":\"world\",\"userId\":1}"

:: 🔹 실습 2-4. 상태코드만 출력
::   - /dev/null 대신 NUL 사용
::   - %를 %%로 이스케이프 (CMD에서 %는 변수 기호)
curl.exe -o NUL -s -w "%%{http_code}\n" https://jsonplaceholder.typicode.com/posts/1

:: 🔹 실습 2-6. 커스텀 헤더 추가
curl.exe -H "Authorization: Bearer my-token-123" ^
         -H "X-Custom-Header: test" ^
         https://jsonplaceholder.typicode.com/posts/1
```

> 📌 **Windows CMD vs Git Bash 차이 요약**
> | 항목 | Git Bash / macOS / Linux | Windows CMD |
> |---|---|---|
> | 줄바꿈 연결 | `\` | `^` |
> | 문자열 따옴표 | 작은따옴표 `'...'` 사용 가능 | 큰따옴표만, 내부 `"` 는 `\"` |
> | 휴지통(null) 장치 | `/dev/null` | `NUL` |
> | `%` 문자 | 그대로 사용 | `%%`로 이스케이프 |
> | curl 실행 | `curl` | `curl.exe` (PowerShell에서 필수) |

**퀴즈** (수강생이 직접 작성해보기):
1. `DELETE /posts/1` 요청을 보내고 상태코드 확인
2. `PUT /posts/1`로 title 수정 요청
3. `GET /posts?userId=1`로 쿼리스트링 필터링

### 실습 3. 내가 만든 Spring Boot API를 분석하기 (15분)

2교시에 만든 `HelloController`를 분석 대상으로 삼는다.

```bash
# ────────────────────────────────────────
# 🖥️ Git Bash / macOS / Linux 공통
# ────────────────────────────────────────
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

> ⚠️ **Windows CMD 참고**: 위 실습 3-1 ~ 3-4는 Windows CMD에서도 대부분 동일하게 동작.
> 단, PowerShell에서는 `curl` 대신 `curl.exe`를 사용해야 함.
> ```cmd
> curl.exe -v http://localhost:8080/hello
> curl.exe -v "http://localhost:8080/hello?name=Spring"
> curl.exe -i http://localhost:8080/notfound
> curl.exe -I http://localhost:8080/hello
> ```

**분석 과제 (노트에 작성)**:
1. 응답 헤더 `Content-Type`은 무엇이며 왜 그런가?
2. 기본 에러(404) 응답의 Body 구조는?
3. `Server` 헤더가 있는가? 프로덕션에서 노출하면 왜 위험한가?

> ⚠️ **실무 주의점 - 서버 정보 노출**
> `Server: Apache/2.4.29` 같은 헤더는 공격자에게 **버전별 취약점 공격 힌트**를 줌.
> 프로덕션에선 제거하거나 위장하는 것이 관례.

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

> 💡 **용어 정의 - HTTPS / TLS / SSL**
> - **HTTPS (HTTP over TLS)**: HTTP를 **암호화 계층** 위에서 돌리는 것. 내용물은 HTTP 그대로, 전송 과정만 암호화.
> - **SSL (Secure Sockets Layer)**: 옛날 암호화 프로토콜. 취약점 발견되어 사용 금지.
> - **TLS (Transport Layer Security)**: SSL의 후계자. 현재 표준 (TLS 1.2, 1.3).
> - 실무에선 여전히 "SSL 인증서"라고 부르지만 **내부적으론 TLS**를 사용.

**HTTP의 3가지 문제**:
1. **도청 (Eavesdropping)**: 평문 전송 → 와이파이 스니핑으로 쿠키/비밀번호 탈취
2. **변조 (Tampering)**: 중간자가 응답을 바꿔치기 (광고 삽입, 악성코드 주입)
3. **위장 (Spoofing)**: 가짜 서버가 진짜인 척

> 💡 **용어 정의 - 중간자 공격 (MITM, Man-In-The-Middle)**
> 통신하는 두 당사자 사이에 공격자가 끼어들어 훔쳐보거나 변조하는 공격.
> 공공 와이파이에서 HTTP 사이트 로그인하면 쉽게 당할 수 있음.

**HTTPS가 해결하는 것**:
- **기밀성(Confidentiality)**: 암호화 → 도청 방어
- **무결성(Integrity)**: 변조 감지
- **인증(Authentication)**: 인증서로 서버가 진짜임을 증명

### 1-2. 대칭키 vs 비대칭키 (10분)

> 💡 **용어 정의 - 암호화 키**
> 평문을 암호문으로 바꿀 때/다시 되돌릴 때 사용하는 "비밀번호 역할의 데이터".

> 💡 **용어 정의 - 대칭키 vs 비대칭키**
> - **대칭키 (Symmetric)**: 암호화와 복호화에 **같은 키** 사용.
>   - 장점: 빠름 (AES 같은 알고리즘은 하드웨어 가속도 지원)
>   - 단점: 키를 안전하게 **상대방에게 전달하는 것**이 문제
>   - 예: AES
> - **비대칭키 (Asymmetric / Public Key)**: **두 개의 짝을 이루는 키** 사용.
>   - 공개키(Public Key): 누구나 알 수 있음. 암호화용.
>   - 개인키(Private Key): 본인만 소유. 복호화용.
>   - 장점: 키 교환 문제 해결
>   - 단점: 느림
>   - 예: RSA, ECDSA

```
TLS는 두 방식을 조합 (하이브리드):
  1) 비대칭키로 "대칭키"를 안전하게 공유    ← 초기 한 번, 느려도 OK
  2) 이후 실제 데이터는 "대칭키"로 빠르게 암호화  ← 대량 데이터, 빠름
```

### 1-3. TLS Handshake (간략화된 버전) (15분)

> 💡 **용어 정의 - Handshake (핸드셰이크)**
> 본 통신 시작 전에 **서로 인사 나누며 필요한 설정을 합의**하는 과정.
> TCP의 3-way handshake, TLS handshake 등이 있음.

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

> 💡 **용어 정의 - 인증서 (Certificate, SSL Cert)**
> 서버가 "나는 진짜 example.com이다"라고 증명하는 **디지털 신분증**.
> 신뢰받는 기관(CA)이 서명해서 발급.

> 💡 **용어 정의 - CA (Certificate Authority, 인증기관)**
> 인증서를 발급·서명하는 신뢰받는 기관.
> - 유료: DigiCert, GlobalSign
> - 무료: **Let's Encrypt** (실무/개인 프로젝트 대세)
> - **루트 CA**: 최상위 CA. 브라우저/OS에 미리 **신뢰 목록**으로 내장됨.

**인증서(Certificate) 안의 핵심 정보**:
- 도메인 이름 (CN, SAN)
- 공개키
- 발급자 (CA)
- 유효기간
- CA의 디지털 서명

> 💡 **용어 정의 - CN / SAN**
> - **CN (Common Name)**: 과거 도메인 이름 저장 필드. 단일 도메인.
> - **SAN (Subject Alternative Name)**: 현대 방식. 여러 도메인(`*.example.com` 와일드카드 포함) 지원.

> 💡 **용어 정의 - 신뢰 연쇄 (Chain of Trust)**
> ```
> 내 서버 인증서 ← 서명 ← 중간 CA ← 서명 ← 루트 CA
> ```
> 브라우저가 내장된 **루트 CA 목록**까지 서명을 타고 올라가며 검증.
> 하나라도 깨지면 "이 연결은 안전하지 않음" 경고.

### 1-4. 실습: 실제 인증서 들여다보기 (15분)

> 💡 **용어 정의 - OpenSSL**
> TLS/SSL/인증서 관련 작업을 할 수 있는 오픈소스 도구. 대부분의 OS에 기본 설치.
>
> ⚠️ **Windows 참고**: Windows에는 OpenSSL이 기본 설치되어 있지 않음.
> **Git Bash를 사용하면 OpenSSL이 포함**되어 있어 아래 명령이 그대로 동작.
> 또는 https://slproweb.com/products/Win32OpenSSL.html 에서 별도 설치 가능.

```bash
# ────────────────────────────────────────
# 🖥️ Git Bash / macOS / Linux 공통
# ────────────────────────────────────────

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

```cmd
:: ────────────────────────────────────────
:: 🪟 Windows CMD 버전 (OpenSSL 설치 또는 Git Bash 필요)
:: ────────────────────────────────────────

:: 🔹 1. 인증서 정보 보기
::   - < /dev/null 대신: echo. | 사용 (빈 입력 전달)
::   - 2>/dev/null 대신: 2>NUL 사용
::   - \ 줄바꿈 대신: ^ 사용
echo. | openssl s_client -connect google.com:443 -servername google.com 2>NUL | ^
  openssl x509 -noout -subject -issuer -dates

:: 🔹 2. 인증서 전체 정보
::   - head 명령 없음 → findstr 또는 more로 대체, 또는 그냥 전체 출력
echo. | openssl s_client -connect google.com:443 -servername google.com 2>NUL | ^
  openssl x509 -text -noout | more

:: 🔹 3. 크롬에서 보기 → OS 무관, 동일
```

> 📌 **배경지식 - Windows에서 `head` 명령**
> Linux/macOS의 `head -40` (처음 40줄만 출력)은 Windows에 없음.
> - **대체 1**: `more` → 한 화면씩 출력 (스페이스바로 다음 페이지)
> - **대체 2**: Git Bash에서 실행하면 `head` 그대로 사용 가능

**분석 과제**:
1. 현재 접속 중인 사이트의 인증서 발급자는?
2. 루트 CA까지 몇 단계인가?
3. 인증서가 만료 며칠 전인가?

---

## ⏱ 2교시 - REST 아키텍처 & 쿠키/세션/토큰 (50분)

### 2-1. REST란 무엇인가? (15분)

> 💡 **용어 정의 - API (Application Programming Interface)**
> 프로그램 간 소통 규칙. "이 주소로 이렇게 요청하면 이런 응답을 줄게"의 약속.
> - **웹 API**: HTTP 기반 API
> - **REST API**: REST 스타일을 따르는 웹 API

> 💡 **용어 정의 - REST (REpresentational State Transfer)**
> Roy Fielding이 박사논문에서 제안한 **웹 아키텍처 스타일**.
> 핵심: 모든 것을 **"리소스(Resource)"** 로 보고, HTTP를 그 리소스를 다루는 표준 방식으로 사용.
> - 리소스: 데이터 개념 (사용자, 게시글, 주문 등)
> - URI: 리소스의 이름
> - HTTP 메서드: 리소스에 할 일 (CRUD)

**Roy Fielding의 REST 6가지 제약조건**:
1. **Client-Server**: 관심사 분리 (프론트와 백엔드 독립)
2. **Stateless**: 서버는 클라이언트 상태를 저장하지 않음 (매 요청에 필요한 모든 정보 포함)
3. **Cacheable**: 응답은 캐시 가능 여부를 명시
4. **Uniform Interface**: 일관된 인터페이스 (URI + HTTP 메서드)
5. **Layered System**: 중간 계층(프록시, 게이트웨이) 허용
6. **Code on Demand** (선택): 클라이언트에 코드 전송 가능

> 💡 **용어 정의 - 캐시 (Cache)**
> "자주 쓰는 것을 가까이 둬서 빠르게 꺼내 쓰는" 저장소.
> 웹에서는 브라우저, CDN, 프록시 등이 응답을 저장해두고 같은 요청이 오면 서버까지 안 가도 됨.

### 2-2. REST API 설계 원칙 (실무 편) (15분)

> 💡 **용어 정의 - CRUD**
> Create(생성), Read(조회), Update(수정), Delete(삭제). 데이터의 4대 기본 동작.
> REST에서는 POST/GET/PUT·PATCH/DELETE로 매핑.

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

> 💡 **용어 정의 - RPC (Remote Procedure Call)**
> 원격 함수 호출 스타일. "함수 이름"을 URL에 박는 방식. REST와 대비되는 개념.
> gRPC 같은 현대적 RPC도 있지만, 초보 단계에서 `/getUser` 식 URL은 REST답지 않은 설계.

**설계 체크리스트**:
- [ ] URL에 동사 대신 **명사(리소스)**
- [ ] 리소스는 **복수형** (users, posts, orders)
- [ ] 계층 관계는 `/users/1/posts` 형태
- [ ] 상태 변경은 **HTTP 메서드로** 표현
- [ ] 상태코드를 정확히 사용 (200/201/204/400/401/403/404/409...)
- [ ] 페이징은 쿼리스트링: `?page=0&size=20&sort=createdAt,desc`
- [ ] 필터링: `?status=active&category=tech`

> 💡 **용어 정의 - 페이징 (Pagination)**
> 데이터가 많을 때 한 번에 다 보내지 않고 **페이지 단위로 잘라서** 주는 것.
> - `page`: 몇 번째 페이지 (보통 0 또는 1부터)
> - `size`: 한 페이지에 몇 개
> - `sort`: 정렬 기준

### 2-3. 쿠키 / 세션 / 토큰 (20분)

> 📌 **왜 이게 필요한가?**
> HTTP는 **Stateless(무상태)**. 서버는 이전 요청을 기억하지 않음.
> → 로그인 후 다음 요청이 같은 사람인지 모름.
> → 이를 보완하기 위해 쿠키/세션/토큰이 등장.

#### 쿠키 (Cookie)

> 💡 **용어 정의 - 쿠키 (Cookie)**
> 서버가 클라이언트(브라우저)에 저장해두는 **작은 데이터**.
> 이후 그 서버로 가는 요청엔 **자동으로 첨부**됨.
> - 저장 위치: 브라우저
> - 크기 제한: 개당 4KB 이하
> - 도메인별로 격리

```http
# 서버 → 클라이언트
Set-Cookie: SESSIONID=abc123; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=3600

# 클라이언트 → 서버 (자동 첨부)
Cookie: SESSIONID=abc123
```

**주요 옵션**:
- **`HttpOnly`**: JS(`document.cookie`)에서 접근 불가 → **XSS 방어**
- **`Secure`**: HTTPS에서만 전송
- **`SameSite`**: 다른 사이트에서 요청 시 쿠키 첨부 여부 → **CSRF 방어**
  - `Strict`: 절대 안 보냄
  - `Lax`: 링크 클릭 정도는 허용
  - `None`: 항상 보냄 (Secure 필수)
- `Domain`, `Path`: 쿠키 유효 범위
- `Max-Age` / `Expires`: 만료 시점

> 💡 **용어 정의 - XSS / CSRF**
> - **XSS (Cross-Site Scripting)**: 공격자가 내 사이트에 악성 JS를 삽입해 다른 사용자 브라우저에서 실행시키는 공격. 쿠키 탈취 등.
> - **CSRF (Cross-Site Request Forgery)**: 사용자가 로그인된 상태를 악용해, 공격자 사이트가 은행 송금 같은 요청을 대신 날리는 공격.

#### 세션 (Session) 방식

> 💡 **용어 정의 - 세션 (Session)**
> 서버가 **메모리나 DB에 사용자 상태를 저장**하고, 그 식별자(Session ID)만 쿠키로 전달하는 방식.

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

> 💡 **용어 정의 - 수평 확장 (Scale-Out)**
> 서버 수를 늘려 부하 분산하는 것. 세션 방식은 여러 서버가 같은 세션을 공유해야 해서 복잡해짐.

#### 토큰 (JWT) 방식

> 💡 **용어 정의 - 토큰 (Token)**
> "이 사람은 인증됐다"는 증거 문자열. 서버가 발급해서 클라이언트가 보관.

> 💡 **용어 정의 - JWT (JSON Web Token)**
> JSON 형식의 데이터를 Base64로 인코딩해 합친 토큰.
> 구조: `Header.Payload.Signature` (점으로 구분된 세 부분)
> - **Header**: 알고리즘 정보 (예: `HS256`)
> - **Payload**: 실제 데이터 (유저ID, 권한, 만료시간 등)
> - **Signature**: 위조 방지용 서명 (서버 비밀키로 생성)
> - Payload는 **암호화 아님, 인코딩일 뿐** → 민감정보 넣으면 안 됨.
> - 서명이 있어 **내용 변조 시 검증 실패**.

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

> 💡 **용어 정의 - 출처 (Origin)**
> **scheme + host + port**의 조합.
> 브라우저는 이 셋이 하나라도 다르면 "다른 출처"로 간주.

> 💡 **용어 정의 - 동일출처 정책 (SOP, Same-Origin Policy)**
> 브라우저의 **기본 보안 정책**.
> "JavaScript에서 **내 출처가 아닌 곳의 응답**은 읽을 수 없다" 는 규칙.
> 왜? 악성 사이트가 내 브라우저에 로그인된 은행 쿠키로 임의 요청을 보내고 응답을 훔쳐가는 걸 방지.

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

### 3-2. CORS란? (15분)

> 💡 **용어 정의 - CORS (Cross-Origin Resource Sharing)**
> SOP를 우회하기 위해 만든 **표준 메커니즘**.
> 서버가 "나는 다른 출처의 요청도 허용한다"고 **응답 헤더로 명시**하면 브라우저가 허락.
> 핵심은 **서버가 허용 여부를 결정**한다는 것.

> 💡 **용어 정의 - 단순 요청 / Preflight 요청**
> - **단순 요청 (Simple Request)**: 조건이 맞으면 바로 보냄.
>   - GET, HEAD, POST 중 하나
>   - Content-Type이 `application/x-www-form-urlencoded`, `multipart/form-data`, `text/plain` 중 하나
>   - 커스텀 헤더 없음
> - **Preflight 요청**: 위 조건을 벗어나면 브라우저가 실제 요청 전에 **OPTIONS 메서드로 서버에 허락을 물어봄**.
>   - PUT, DELETE, PATCH
>   - `Content-Type: application/json` 사용 시
>   - 커스텀 헤더 포함 시

**Preflight 흐름**:
```
[브라우저]                                      [서버]
    │                                              │
    │── OPTIONS /api/users ─────────────────────→│  ← 예비 허락 요청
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

> ⚠️ **자주 하는 오해**
> - CORS는 **브라우저의 정책**. curl/Postman은 CORS 신경 안 씀 → 그래서 "Postman은 되는데 프론트에선 안 됨" 상황 발생.
> - CORS는 **서버가 푸는 것**. 프론트에서 아무리 설정해도 서버가 허용 헤더를 안 주면 소용없음.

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

> 💡 **용어 정의 - allowCredentials**
> 쿠키/Authorization 헤더 같은 **인증 정보를 다른 출처에서도 포함해 보낼지** 여부.
> `true`면 더 엄격한 규칙 적용 (`allowedOrigins("*")` 불가).

> ⚠️ **실무 주의점**
> - `allowedOrigins("*")` + `allowCredentials(true)`는 동시 사용 불가 (보안 이슈)
> - 프로덕션에선 **구체적인 도메인만 허용**. 와일드카드 남발 금지.

### 3-4. 프록시 이해하기 (15분)

> 💡 **용어 정의 - 프록시 (Proxy)**
> "대리인." 클라이언트와 서버 사이에서 **요청을 대신 전달하는 중간 서버**.
> 목적에 따라 정방향(Forward)과 역방향(Reverse)으로 나뉨.

```
[Forward Proxy - 클라이언트 편]
  회사 내부 PC들 ─→ [Proxy] ─→ 외부 인터넷
  용도: 접근 제어(차단), 캐싱, 익명성, 로깅
  예: 회사의 웹 필터링 서버, VPN

[Reverse Proxy - 서버 편]
  인터넷 ─→ [Proxy] ─→ 내부 서버 1, 2, 3
  용도: 로드밸런싱, SSL 종단, 캐싱, 실제 서버 숨김, 보안
  예: Nginx, AWS ALB, CloudFront
```

> 💡 **용어 정의 - 로드밸런싱 / SSL 종단**
> - **로드밸런싱 (Load Balancing)**: 요청을 여러 서버에 **고르게 분산**.
> - **SSL 종단 (SSL Termination)**: 프록시에서 HTTPS 복호화를 끝내고, 내부는 HTTP로 전달. 내부 서버의 부담을 덜어줌.

> 💡 **용어 정의 - Nginx / ALB / CloudFront**
> - **Nginx**: 고성능 오픈소스 웹서버/리버스프록시.
> - **ALB (Application Load Balancer)**: AWS의 L7 로드밸런서. HTTP 기반 라우팅.
> - **CloudFront**: AWS의 CDN + 엣지 프록시.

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

> 💡 **용어 정의 - Postman**
> API 테스트용 대표 GUI 도구.
> - **Collection**: 요청들을 묶은 폴더
> - **Environment**: 공용 변수(도메인, 토큰 등)를 저장해 요청에서 `{{변수명}}`으로 참조
> - **Tests**: 응답을 자동 검증하는 JS 스크립트
> - curl보다 GUI라 편함 / curl은 자동화·CI에 유리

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

> 💡 **용어 정의 - fetch API**
> 브라우저 내장 HTTP 클라이언트 JS API. Promise 기반. 옛 `XMLHttpRequest`의 현대 대체.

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

> 💡 **용어 정의 - Java record**
> Java 14+에서 도입된 **불변 데이터 클래스** 축약 문법. DTO에 최적.
> 자동으로 생성자/getter/equals/hashCode/toString 생성.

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

## 📎 부록 A - 핵심 용어 빠른 참조 사전

### 개발 환경
| 용어 | 한 줄 정의 |
|---|---|
| JVM | Java 바이트코드를 실행하는 가상머신 |
| JRE | JVM + 실행용 라이브러리 |
| JDK | JRE + 개발 도구 (컴파일러 등) |
| IDE | 통합 개발 환경 (IntelliJ 등) |
| Gradle | Groovy/Kotlin DSL 기반 빌드 도구 |
| Maven | XML 기반 빌드 도구 |
| 의존성 | 프로젝트가 사용하는 외부 라이브러리 |
| JAR | Java 실행 파일 묶음 |
| Starter | Spring Boot의 의존성 묶음 |
| 어노테이션 | `@`로 시작하는 메타데이터 |

### 네트워크
| 용어 | 한 줄 정의 |
|---|---|
| 프로토콜 | 통신 규칙/약속 |
| IP | 네트워크상 컴퓨터 주소 |
| Port | 컴퓨터 내 프로그램 식별 번호 |
| DNS | 도메인 → IP 변환 시스템 |
| TCP | 안전하고 순서 보장 전송 프로토콜 |
| UDP | 빠르지만 보장 없는 전송 프로토콜 |
| 패킷 | 네트워크 전송 데이터 조각 |
| URL | 리소스 위치 주소 |
| URI | 리소스 식별자 (URL의 상위 개념) |

### HTTP
| 용어 | 한 줄 정의 |
|---|---|
| HTTP | 웹 요청-응답 프로토콜 |
| HTTPS | TLS 암호화 적용된 HTTP |
| Stateless | 서버가 이전 요청을 기억하지 않음 |
| 헤더 | 요청/응답의 부가 정보 |
| 바디 | 실제 데이터 |
| JSON | 현대 API의 표준 데이터 포맷 |
| 멱등성 | N번 호출해도 결과 동일 |
| 상태코드 | 응답 결과를 표현하는 숫자 |
| Content-Type | Body 데이터 형식 명시 |
| Bearer 토큰 | "이 토큰 가진 자가 인증된 자"라는 의미의 Authorization 방식 |

### 보안/인증
| 용어 | 한 줄 정의 |
|---|---|
| TLS/SSL | 암호화된 전송 계층 프로토콜 |
| 인증서 | 서버 신원을 증명하는 디지털 문서 |
| CA | 인증서를 발급하는 신뢰 기관 |
| 대칭키 | 암·복호화에 같은 키 사용 |
| 비대칭키 | 공개키/개인키 쌍 사용 |
| MITM | 중간자 공격 |
| 인증(authN) | 누구인지 확인 |
| 인가(authZ) | 무엇을 할 수 있는지 확인 |
| 세션 | 서버에 상태 저장, 쿠키로 ID 전달 |
| JWT | 자체 서명된 JSON 토큰 |
| XSS | 악성 JS 삽입 공격 |
| CSRF | 타 사이트에서 악성 요청 위조 |

### CORS/프록시
| 용어 | 한 줄 정의 |
|---|---|
| Origin | scheme + host + port |
| SOP | 다른 출처 응답을 못 읽는 브라우저 보안 정책 |
| CORS | 서버가 다른 출처 요청을 허용하는 표준 |
| Preflight | 실제 요청 전 OPTIONS로 보내는 예비 요청 |
| Forward Proxy | 클라이언트 측 대리 서버 |
| Reverse Proxy | 서버 측 대리 서버 (Nginx 등) |
| 로드밸런싱 | 요청을 여러 서버에 분산 |

---

## 📎 부록 B - 강사 준비물 체크리스트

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
| curl이 Windows에서 안 됨 | 구 Windows 또는 PowerShell alias | Git Bash 사용 또는 `curl.exe`로 실행 |
| curl에서 작은따옴표 오류 (Windows) | CMD는 `'...'` 미지원 | `"..."` 사용 + 내부 `"` 는 `\"` 로 이스케이프 |
| `-o /dev/null` 오류 (Windows) | Linux 전용 경로 | CMD에서는 `-o NUL` 사용 |
| `head` 명령 없음 (Windows) | Linux 전용 명령 | `more` 로 대체 또는 Git Bash 사용 |
| 크롬에서 CORS 설정 후에도 막힘 | 캐시된 Preflight | 개발자도구 Disable cache 켜기 |

> 📌 **Windows 실습 환경 최종 권장**
> 모든 터미널 실습은 **Git Bash**를 표준 터미널로 사용하면 Linux/macOS 명령어가 그대로 동작합니다.
> Git을 설치하면 자동으로 함께 설치되며, curl, openssl, head, grep 등이 모두 포함되어 있습니다.
