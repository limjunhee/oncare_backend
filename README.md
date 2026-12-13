# 온케어(OnCare) – 백엔드

> 방문요양 센터를 위한 **요양보호사 자동 배정 · 일정 관리 웹 서비스**의 Spring Boot 백엔드입니다.

![Java](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F?logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white)

| 항목 | 내용 |
|---|---|
| 진행 기간 | 2026.09 ~ 2026.10 (4인 팀 프로젝트) |
| 프론트엔드 | [limjunhee/oncare_frontend](https://github.com/limjunhee/oncare_frontend) (React 19 · Vite · Tailwind CSS) |
| 사용자 역할 | 보호자 · 요양보호사 · 센터 관리자 · 시스템 관리자 |

<br>

## 목차
1. [프로젝트 소개](#1-프로젝트-소개)
2. [기술 스택](#2-기술-스택)
3. [담당 역할](#3-담당-역할)
4. [서비스 흐름](#4-서비스-흐름)
5. [ERD](#5-erd)
6. [핵심 구현](#6-핵심-구현)
7. [트러블슈팅](#7-트러블슈팅)
8. [API 요약](#8-api-요약)
9. [실행 방법](#9-실행-방법)
10. [프로젝트 구조](#10-프로젝트-구조)

<br>

## 1. 프로젝트 소개
보호자가 방문 요양을 신청하면, 센터는 조건에 맞는 요양보호사를 **자동으로 추천받아 배정**하고, 요양보호사는 배정을 **수락**해 방문 일정을 확정합니다.

- **보호자** : 이메일 인증 가입 → 수급자(어르신) 등록 → 방문 신청 → 일정 확인 → 방문 시간 변경 문의 → 후기 작성
- **요양보호사** : 가입 신청(관리자 승인) → 근무 가능 시간 등록 → 배정 수락 / 거절 → 방문 완료 처리
- **관리자** : 방문 요청 자동배정, 결원 관리, **보호자 문의 응답과 배정 변경**, 요양보호사 가입 승인

<br>

## 2. 기술 스택
| 구분 | 기술 |
|---|---|
| Language / Framework | Java 21, Spring Boot 4.1 (Web MVC, Data JPA, Mail, WebSocket) |
| Database | MySQL 8, Redis |
| 인증 | JWT (jjwt 0.12), HttpOnly 쿠키, BCrypt |
| 외부 API | Gmail SMTP (이메일 인증), 카카오 지오코딩 (주소 → 좌표), Google Gemini (AI 문의 · 후기 분석) |
| Build | Gradle |

<br>

## 3. 담당 역할
**임준희** ([@limjunhee](https://github.com/limjunhee)) – 로그인 / 인증, 문의 응답 · 배정 변경 기능 개발(백엔드 · 프론트), 프로젝트 코드 통합

| 기능 | 내용 |
|---|---|
| 로그인 · 토큰 관리 | JWT accessToken / refreshToken 발급, HttpOnly 쿠키, Redis 기반 재발급 · 로그아웃 |
| 보호자 이메일 인증 | Gmail SMTP 인증번호 발송, Redis TTL로 인증번호 · 재발송 제한 · 인증 완료 상태 관리 |
| 문의 응답 · 배정 변경 | 보호자의 방문 시간 변경 문의에 응답하면서 일정 · 담당자 변경까지 한 트랜잭션으로 처리 |
| 코드 통합 | 팀원 브랜치 병합, 충돌 · 병합 후 오류 해결 |

<!-- TODO: 팀원 역할을 넣으려면 아래 표를 채우세요
| 이름 | GitHub | 담당 |
|---|---|---|
| | @Hyeongjin3581 | |
| | @seokam36 | |
| | @hyeon9654 | |
-->

<br>

## 4. 서비스 흐름
### 보호자
![보호자 이용 흐름도](docs/images/flow-guardian.png)

### 요양보호사
![요양보호사 이용 흐름도](docs/images/flow-caregiver.png)

<br>

## 5. ERD
![ERD](docs/images/erd.png)

- `guardianinquiry`의 `request_no`(FK), `answer_content`, `answer_date`, `schedule_applied_date`, `inquiry_group` 컬럼을 추가해 **문의가 어느 방문에 대한 것인지**와 **응답 · 배정 변경 이력**을 저장했습니다.
- 토큰과 인증번호처럼 만료가 필요한 값은 MySQL 대신 **Redis에 TTL로 저장**합니다.

| Redis 키 | 값 | 만료 |
|---|---|---|
| `RT:{회원번호}` | refreshToken | 7일 |
| `EV:{email}` | 이메일 인증번호 | 5분 |
| `EVCOOL:{email}` | 재발송 제한 | 60초 |
| `EVOK:{email}` | 인증 완료 표시 | 30분 |

<br>

## 6. 핵심 구현
### 6-1. 로그인 – JWT + Redis
- 로그인하면 **accessToken(30분)**과 **refreshToken(7일)**을 `HttpOnly` 쿠키로 발급하고, refreshToken은 Redis에 회원별로 저장합니다.
- 요청마다 서명 · 만료와 함께 **토큰 종류(type)**를 확인해, refreshToken으로는 API를 호출할 수 없게 했습니다.
- 재발급할 때 쿠키의 refreshToken을 **Redis 값과 대조**해 다르면 강제 로그아웃시키고, 같으면 두 토큰을 모두 새로 발급합니다.

```java
// UserController.reissue()
String savedRefreshToken = redisTokenService.getRefreshToken(mno);
if (savedRefreshToken == null || !refreshToken.equals(savedRefreshToken)) {
    redisTokenService.deleteRefreshToken(mno);      // 다르면 강제 로그아웃
    return null;
}
String newRefreshToken = jwtUtil.createRefreshToken(mno);
redisTokenService.setRefreshToken(mno, newRefreshToken);   // 이전 토큰은 무효
```

### 6-2. 문의 응답 · 배정 변경 – 한 트랜잭션
- 관리자는 응답 팝업 하나에서 **답변 · 방문 시간 변경 · 담당자 변경**을 끝냅니다.
- 시간 변경, 근무기록 변경, 답변 저장을 하나의 `@Transactional`로 묶어, 배정 변경이 실패하면 답변도 저장되지 않습니다.
- 팝업을 띄운 사이 다른 배정이 생길 수 있으므로, **희망 시간으로 바꾼 임시 요청(저장하지 않음)**으로 서버에서 근무 가능 여부를 다시 확인합니다.

```java
// GuardianInquiryService
@Transactional
public boolean GuardianInquiryAnswer(GuardianInquiryAnswerDto dto) {
    boolean applied = Boolean.TRUE.equals(dto.getApplySchedule());
    if (applied && !applySchedule(inquiry, dto.getCareworkerNo())) return false;
    inquiry.setAnswerContent(dto.getAnswerContent().trim());
    inquiry.setAnswerDate(now);
    if (applied) inquiry.setScheduleAppliedDate(now);
    return true;   // 커밋 시 더티 체킹으로 UPDATE
}
```

<br>

## 7. 트러블슈팅
### 7-1. 서버를 재시작하면 한 방문에 담당자가 2명이 되는 문제
![트러블슈팅 1](docs/images/troubleshooting-1.png)

| | |
|---|---|
| **문제** | 문의 응답으로 담당자를 바꾼 뒤 서버를 재시작하면, 같은 방문에 이전 담당자와 새 담당자가 모두 '배정'으로 남았습니다. |
| **원인** | 서버를 켤 때마다 샘플 SQL이 실행되는데(`spring.sql.init.mode=always`), `INSERT IGNORE`는 같은 번호의 행이 없으면 다시 넣기 때문에 **삭제한 근무기록이 되살아났습니다.** |
| **해결** | 삭제 → 재시작 순서로 재현해 원인을 확인하고, 기록을 지우지 않고 **같은 행의 담당자 · 날짜 · 시간을 바꿔 쓰도록** 수정했습니다. |

### 7-2. FK 추가 후 '신청 취소' 실패
![트러블슈팅 2](docs/images/troubleshooting-2.png)

| | |
|---|---|
| **문제** | 문의에 `request_no` 외래키를 추가하면, 문의가 달린 방문은 신청 취소(삭제)가 막혀 500 에러가 나는 것을 설계 단계에서 확인했습니다. |
| **원인** | 문의(자식 행)가 방문(부모 행)을 참조하고 있어 DB가 부모 행 삭제를 거부합니다. |
| **해결** | 같은 트랜잭션에서 문의의 연결만 끊고 방문을 삭제합니다. Hibernate가 커밋할 때 UPDATE를 DELETE보다 먼저 실행하므로 오류 없이 삭제되고, 문의 기록은 보존됩니다. |

```java
// RequestService.deleteRequest()
guardianInquiryRepository.findByRequestEntity_RequestNo(requestNo)
        .forEach(inquiry -> inquiry.setRequestEntity(null));   // UPDATE (먼저 실행)
requestRepository.deleteById(requestNo);                       // DELETE (나중에 실행)
```

<br>

## 8. API 요약
| 도메인 | Base URL | 주요 기능 |
|---|---|---|
| 회원 · 인증 | `/user` | 회원가입, 이메일 인증(`/email/send`, `/email/verify`), 로그인 · 로그아웃, 토큰 재발급(`/reissue`), 내 정보(`/me`) |
| 방문 요청 | `/request` | 방문 신청 · 수정 · 취소, 수급자 · 보호자별 조회 |
| 근무기록 · 배정 | `/careworkerreport` | 자동배정 후보 추천(`/candidates`), 배정, 수락 · 거절, 완료 · 취소 |
| 보호자 문의 | `/guardianinquiry` | 문의 등록 · 조회, 희망 시간 기준 후보(`/schedule-options`), 응답 · 배정 변경(`/answer`) |
| 요양보호사 | `/api/careworkers` | 요양보호사 조회 · 가입 승인 |
| 근무 가능 시간 | `/api/caregiver-availability` | 등록 · 수정 · 삭제 |
| 수급자 · 보호자 · 센터 | `/carerecipient`, `/guardian`, `/center` | 정보 관리 |
| 결원 · 후기 · AI | `/vacancy`, `/api/review`, `/api/ai` | 결원 관리, 후기, AI 문의 · 후기 분석 |

<br>

## 9. 실행 방법
### 요구 사항
- JDK 21
- MySQL 8 (`oncare` 데이터베이스)
- Redis (기본 포트 6379)

### 설정
`src/main/resources/application.properties`는 비밀 값이 들어 있어 저장소에 포함하지 않았습니다.
아래 형식으로 직접 만들어야 합니다.

```properties
server.port=8080

spring.datasource.url=jdbc:mysql://localhost:3306/oncare
spring.datasource.username=<DB 계정>
spring.datasource.password=<DB 비밀번호>

spring.jpa.hibernate.ddl-auto=update
spring.jpa.defer-datasource-initialization=true
spring.sql.init.mode=always
spring.sql.init.data-locations=classpath:sql/oncare.sql
spring.sql.init.encoding=UTF-8

spring.data.redis.host=localhost
spring.data.redis.port=6379

jwt.secret=<32자 이상 임의 문자열>

spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=<Gmail 주소>
spring.mail.password=<Gmail 앱 비밀번호>
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true

kakao.rest-api-key=<카카오 REST API 키>
api.gemini-key=<Gemini API 키>
api.gemini-model=<Gemini 모델명>
```

### 실행
```bash
./gradlew bootRun
```
- 서버를 켜면 `sql/oncare.sql`의 샘플 데이터가 자동으로 들어갑니다. 테스트 계정과 공통 비밀번호는 이 파일 맨 위 주석에 있습니다.
- 프론트엔드는 [oncare_frontend](https://github.com/limjunhee/oncare_frontend)에서 `npm install` → `npm run dev` (http://localhost:5173)

<br>

## 10. 프로젝트 구조
```
src/main
├── java/oncare_backend
│   ├── config        # WebSocket · CORS 등 설정
│   ├── controller    # REST API
│   ├── service       # 비즈니스 로직 (배정 추천, 문의 응답, JWT, Redis, 메일 …)
│   └── model
│       ├── entity    # JPA 엔티티
│       ├── dto
│       └── repository
└── resources
    ├── sql           # 샘플 데이터 (oncare.sql)
    └── ai            # AI 문의 안내 문서
```
