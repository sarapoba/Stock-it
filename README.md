# STOCKIT

> 매장·본사·물류창고의 재고, 판매, 발주, 입출고를 함께 관리하는 ERP 서비스

## 프로젝트 링크

- 팀 저장소: [백엔드](https://github.com/beyond-sw-camp/be24-fin-Stockers-Stockit-BE) · [프론트엔드](https://github.com/beyond-sw-camp/be24-fin-Stockers-Stockit-FE)
- 기술 문서: [백엔드 Wiki](https://github.com/beyond-sw-camp/be24-fin-Stockers-Stockit-BE/wiki) · [프론트엔드 Wiki](https://github.com/beyond-sw-camp/be24-fin-Stockers-Stockit-FE/wiki)
- 시연 영상: [보기](https://github.com/user-attachments/assets/eda0b0f8-1787-4872-b0bc-e74ee383d204)

## 팀원

| 이름 | GitHub |
|:---|:---|
| 이후경 | [@sarapoba](https://github.com/sarapoba) |
| 김사라 | [@saralove20](https://github.com/saralove20) |
| 박범수 | [@pbgodsoo](https://github.com/pbgodsoo) |
| 이선엽 | [@sunyeoplee0](https://github.com/sunyeoplee0) |

## 기술 스택

| 구분 | 사용 기술 |
|:---|:---|
| 백엔드 | Java 17, Spring Boot 3.5, Spring Security, Spring Data JPA, Spring Batch, Spring AI |
| 프론트엔드 | Vue 3, Pinia, Vite |
| 데이터 | MariaDB, Elasticsearch, Logstash |
| 배포 | Docker, Jenkins, Kaniko, Kubernetes, AWS RDS |

---

<a id="system-architecture"></a>
## 시스템 아키텍처

<img width="794" height="525" alt="STOCKIT 시스템 아키텍처" src="https://github.com/user-attachments/assets/ed50ce43-ff30-4a15-a9cc-e65c964dca4d" />

프론트엔드와 백엔드는 팀에서 쿠버네티스의 블루-그린 방식으로 배포했습니다. 새 버전을 쉬고 있는 쪽에 올려 상태를 확인한 뒤 Service가 가리키는 대상을 바꿉니다.

---

<a id="toc"></a>
## 담당 역할 및 구현 내용

- [1. 회원 가입 승인과 로그인](#account)
  - [가입 승인과 사원번호 발급](#employee-code)
  - [JWT 로그인과 토큰 재발급](#jwt-login)
  - [역할별 접근 제한](#role-access)
- [2. 실시간 알림](#notification)
  - [알림 저장과 전송](#notification-flow)
  - [SSE 연결 관리](#sse-connection)
  - [사용자별 읽음 처리](#notification-read)
- [3. 본사 통계](#analytics)
- [4. ESG 현황](#esg)
  - [탄소배출권 시세 조회](#carbon-price)
  - [친환경 점수 계산](#esg-score)

백엔드 API와 함께 회원가입, 마이페이지, 계정 관리, 알림, 통계, ESG 화면도 만들었습니다.

---

<a id="account"></a>
## 1. 회원 가입 승인과 로그인

직원이 가입을 신청하면 본사 관리자가 승인하고, 승인할 때 발급한 사원번호로 로그인합니다.

```text
가입 신청 (승인 대기 상태로 저장)
  ↓
본사 관리자에게 알림
  ↓
본사 관리자가 승인
  ↓
사원번호 발급
  ↓
사원번호와 비밀번호로 로그인
```

<a id="employee-code"></a>
### 가입 승인과 사원번호 발급

사원번호는 본사 `hq0001`, 매장 `st0001`, 창고 `wh0001`처럼 역할별로 이어집니다. 관리자 두 명이 동시에 승인해도 같은 번호가 나오지 않도록 아래와 같이 처리했습니다.

| 상황 | 처리 방법 |
|:---|:---|
| 서로 다른 신청을 동시에 승인 | 역할별 마지막 번호를 저장한 행을 비관적 락으로 잠그고 한 명씩 번호를 발급 |
| 같은 신청을 동시에 승인 | `User`의 `@Version`으로 나중에 저장하는 쪽을 실패 처리 |
| 저장된 마지막 번호가 실제 사원번호보다 작음 | 회원 테이블의 가장 큰 번호 다음 번호로 맞춤 |

<a id="jwt-login"></a>
### JWT 로그인과 토큰 재발급

로그인하면 Access Token과 Refresh Token을 HttpOnly 쿠키로 보냅니다. Refresh Token은 DB에도 저장해서 서버가 언제든 무효로 만들 수 있게 했습니다.

| 기능 | 처리 내용 |
|:---|:---|
| 토큰 재발급 | Refresh Token이 DB에 있고 회원이 승인 상태일 때만 Access Token을 새로 발급 |
| 비밀번호 변경, 탈퇴 처리 | 그 회원의 Refresh Token을 모두 삭제 |
| 쿠키 범위 | Refresh Token은 `/api/user` 아래 요청에만 전송 |

화면에서는 401 응답을 받으면 토큰을 재발급하고 원래 요청을 다시 보냅니다. 여러 요청이 한꺼번에 401을 받아도 재발급은 한 번만 하고, 나머지 요청은 그 결과를 기다리도록 했습니다.

<a id="role-access"></a>
### 역할별 접근 제한

| 주소 | 접근할 수 있는 역할 |
|:---|:---|
| `/api/hq/**` | 본사 |
| `/api/store/**` | 매장 |
| `/api/warehouse/**` | 물류창고 |

[목차로 돌아가기](#toc)

---

<a id="notification"></a>
## 2. 실시간 알림

가입 신청, 재고 부족, 품절 같은 일이 생기면 담당자의 화면에 바로 알림을 띄웁니다. 서버에서 화면으로 보내기만 하면 되므로 SSE(Server-Sent Events)를 썼습니다.

<a id="notification-flow"></a>
### 알림 저장과 전송

알림은 원래 작업이 DB에 확정된 뒤에만 만듭니다. 작업이 취소됐는데 알림만 나가는 일을 막기 위해서입니다. 전송에 실패해도 DB에 저장한 알림은 남아 있어 알림 목록에서 볼 수 있습니다.

```text
업무 처리 중 알림 이벤트 발행
  ↓
업무 트랜잭션 커밋
  ↓
알림을 DB에 저장
  ↓
받을 사람의 SSE 연결을 찾아 전송
```

받을 사람은 역할과 지점으로 정합니다. 예를 들어 매장 재고가 부족하면 해당 매장과 본사에 각각 알림을 보냅니다.

<a id="sse-connection"></a>
### SSE 연결 관리

처음에는 회원 번호를 키로 연결을 저장했습니다. 이 방식에서는 같은 사람이 탭을 하나 더 열면 이전 연결이 덮어써졌고, 끊긴 연결도 제때 정리되지 않았습니다. 그래서 연결을 관리하는 방식을 바꿨습니다.

| 문제 | 바꾼 내용 |
|:---|:---|
| 탭을 여러 개 열면 이전 연결을 잃음 | 연결마다 고유한 ID를 만들어 따로 저장 |
| 이전 연결이 끝나면서 새 연결까지 지움 | ID와 연결이 모두 일치할 때만 삭제 |
| 알림과 연결 확인 신호를 동시에 보내면 내용이 섞일 수 있음 | 연결마다 락을 두고 한 번에 하나씩 전송 |
| 한 스레드가 모든 연결에 차례로 전송 | 전용 스레드 풀에서 나눠 전송 |
| 창을 닫아도 서버에 연결이 남음 | 창을 닫을 때 `sendBeacon`으로 종료 요청 전송 |

<a id="notification-read"></a>
### 사용자별 읽음 처리

본사 전체에 보낸 알림은 DB에 한 건만 저장합니다. 읽음 여부는 `notification_read` 테이블에 알림 번호와 회원 번호로 따로 저장해서, 한 사람이 읽어도 다른 사람에게는 읽지 않은 상태로 남습니다.

[목차로 돌아가기](#toc)

---

<a id="analytics"></a>
## 3. 본사 통계

기간을 정하면 판매, 재고, 발주, 순환재고 거래처의 통계를 보여 주는 API와 화면을 만들었습니다.

| 통계 | 제공하는 정보 |
|:---|:---|
| 판매 | 매출, 판매량, 이전 기간 대비 증감률, 날짜별 추이, 카테고리별·상품별 매출 |
| 재고 회전율 | 매장·창고별 회전율, 재고 보유 일수, 회전율에 따른 4단계 상태 |
| 발주 | 품목별 평균 발주 간격, 창고별 발주 금액, 월별 추이 |
| 순환재고 거래처 | 거래처별·소재별 판매 금액과 무게 |
| 대시보드 | 위 네 통계에서 주요 값을 모아 표시 |

합계와 묶음 계산은 DB 쿼리로 처리하고, 서버에서는 판매가 없는 날짜를 0으로 채우거나 증감률을 계산합니다.

[목차로 돌아가기](#toc)

---

<a id="esg"></a>
## 4. ESG 현황

순환재고를 판매해 줄인 탄소량과 탄소배출권 시세, 월별 순환재고 판매 수익을 보여 줍니다.

<a id="carbon-price"></a>
### 탄소배출권 시세 조회

공공데이터포털 API로 배출권 시세를 조회합니다. 거래가 없는 날이 많은 종목이라 거래량 대신 종가가 있는 날짜를 기준으로 표시하고, 월별 그래프에는 그달의 마지막 종가를 씁니다.

API가 오류를 돌려주거나 값이 비어 있으면 설정해 둔 기본 시세를 보여 주고, 기본값이라는 표시를 응답에 함께 담습니다.

<a id="esg-score"></a>
### 친환경 점수 계산

순환재고 판매 한 건마다 점수를 계산해 나무 키우기 화면에 보여 줍니다.

| 항목 | 점수 |
|:---|:---|
| 판매 실행 | 10kg 이상 판매하면 100점 |
| 탄소 절감 | 무게(kg) × 소재별 탄소 계수 |
| 신규 거래처 | 첫 거래가 10kg 이상이면 150점 |
| 지역 파트너 | 지역 소상공인·사회적 기업에 10kg 이상 판매하면 150점 |

처음에는 화면에서 계산하던 점수를 서버에서 계산하도록 옮겼습니다.

[목차로 돌아가기](#toc)
