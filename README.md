# STOCKIT

매장 · 본사 · 물류창고의 재고 · 판매 · 발주 · 입출고를 통합 관리하는 ERP 서비스

한화시스템 BEYOND SW 캠프 24기 최종 프로젝트 (2026.04 ~ 2026.06), 팀 4명

## 내가 맡은 일

이후경([@sarapoba](https://github.com/sarapoba)). 백엔드와 화면을 함께 작업했다.

| 영역 | 내용 |
|---|---|
| 인증 | JWT 로그인과 토큰 재발급, Spring Security 설정, 권한 3종(본사·매장·창고), 계정 관리와 가입 승인 |
| 알림 | SSE 실시간 알림, 알림 발생 5종, 사용자별 읽음 처리 |
| 본사 통계 | 판매량, 발주량, 재고 회전율, 순환재고 거래처, 통합 KPI 대시보드. 집계 쿼리와 API, 화면 |
| ESG | 탄소 배출권 시세 월별 집계, 점수 이벤트, 순환재고 월별 수익 |
| 화면 | 로그인·회원가입, 계정 관리, 통계, ESG, 알림 |

## 폴더

| 폴더 | 내용 | 원본 레포 |
|---|---|---|
| [backend/](backend/) | Spring Boot API 서버 | [beyond-sw-camp/be24-fin-Stockers-Stockit-BE](https://github.com/beyond-sw-camp/be24-fin-Stockers-Stockit-BE) |
| [frontend/](frontend/) | Vue 3 클라이언트 | [beyond-sw-camp/be24-fin-Stockers-Stockit-FE](https://github.com/beyond-sw-camp/be24-fin-Stockers-Stockit-FE) |

두 조직 레포를 커밋 이력을 보존한 채 한 레포로 합쳤습니다. 각 폴더의 README에 상세 내용이 있습니다.
