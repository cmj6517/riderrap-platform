# 🌐 RiderRap — 글로벌 커머스 생태계 데모 플랫폼

글로벌 커머스 비즈니스 모델을 벤치마킹해 **`RiderRap`**이라는 이름으로 만든 싱글 페이지 데모 사이트입니다.
`index.html` 하나에 HTML·CSS·JS가 모두 들어 있는 정적 사이트이며, 외부 전송·저장·추적이 전혀 없습니다.

> **데모 시안 안내** — 화면의 브랜드·가격·수치·대시보드는 모두 예시 데이터입니다. 신청 폼은 서버로 전송되지 않으며, 이 화면에만 접수 확인이 표시됩니다.

## 구성

1. **히어로** — "커머스의 미래는 연결되어 있습니다." + 4대 솔루션 허브 다이어그램 + 데모 지표(60+ 브랜드 · 12h 심사 · MOQ 6 · 1 인보이스/1 쉽먼트)
2. **생태계 (원 에코시스템 포지셔닝)** — 브랜드 → 공급 네트워크 → RiderRap → 리테일러·바이어 → 소비자 흐름
3. **4대 솔루션 탭**
   - **RiderRap Retail** — 글로벌 쇼핑/디스커버리 스토어 미리보기(카테고리 필터, 데모 담기)
   - **RiderRap Wholesale** — 견적 장바구니 · MOQ 시뮬레이터(Ready Stock / Available to Request 필터, SKU별 MOQ 단위 수량 조절, 볼륨 할인 5%/8%, 무료 배송 기준, 리드타임, 견적서 미리보기)
   - **RiderRap Direct** — Coming soon · 해외 확장 3단계 로드맵
   - **RiderRap Brand OS** — 데모 미니 대시보드(7일/30일 전환, KPI 4종, 주문 추이 차트, 채널별 비중, 재고 경고, 최근 주문)
4. **6대 핵심 가치 카드** — Global Market Access · Connected Supply Network · Intelligent Commerce · Unified Business Infrastructure · Trust & Authenticity · Built to Scale
5. **Wholesale 4단계 온보딩** — 01 계정 신청 → 02 12시간 내 심사 → 03 견적·승인·결제 → 04 통합 배송 & 원클릭 재주문
6. **5트랙 파트너 참여 퍼널** — Brands / Wholesalers & Suppliers / Distributors / Retailers & Buyers / Enterprise Clients.
   클릭 시 해당 트랙이 자동 선택된 **신청 모달**이 열리고, 필수값 검증 후 **데모 접수 완료** 상태(접수번호·요약)를 보여 줍니다. 실제 서버 전송 없음.
7. **FAQ 아코디언 8문항** + CTA 밴드 + 푸터(데모 시안 안내)
8. **한/영 전환 (`KO | EN`)** — 기본 한국어, 전환 시 화면 전체·데모 데이터·검증 메시지까지 번역(선택은 `localStorage`에 저장)
9. **모션** — `IntersectionObserver` 스크롤 등장, `prefers-reduced-motion` 존중

## 파일

- `index.html` — 사이트 전체 (자체 완결, 외부 의존성 없음)
- `vercel.json` — Vercel 정적 배포 설정(cleanUrls + 보안 헤더)
- `.nojekyll` — GitHub Pages에서 불필요한 Jekyll 처리 방지
- `README.md` — 이 문서

## 배포

- GitHub Pages: `https://cmj6517.github.io/riderrap-platform/` (`main` 브랜치 루트)
- Vercel 프로덕션: `https://riderrap-platform.vercel.app/` (GitHub `main` 연동 자동 배포)
- Vercel 원클릭 Import(재연결용): `https://vercel.com/new/import?s=https%3A%2F%2Fgithub.com%2Fcmj6517%2Friderrap-platform`
- 로컬 백업: `downloads/riderrap-platform.html`
