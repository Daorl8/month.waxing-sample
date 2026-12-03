# STRUCTURE · month.waxing-sample (v0.1 · 원페이지 · Clean Index)

```
month.waxing-sample/
├─ index.html               단일 파일(CSS · JS 인라인) · lang="ko"
├─ wrangler.toml            name = monthwaxing-sample → monthwaxing-sample.lgt3232.workers.dev
├─ .assetsignore            img/ · _old/ · 문서 · _deploy 배포 제외
├─ mw-figtree-v01.woff2     영문(Figtree 400–700 · 라틴만 · tnum)
├─ mw-pretendard-v01.woff2  본문 · 한글(Pretendard 300–700)
├─ mw-logo-v01.webp         로고 전체(먹색 · 투명) · 히어로 h1
├─ mw-mark-v01.webp         mw 마크만 · 헤더 · 푸터
├─ mw-room.webp             히어로 매장 사진(img #7)
├─ og-month.jpg · favicon.png
├─ img/                     원본 25장 + _원문.md (배포 제외)
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림 · R-38)
```

## 섹션 순서
헤더(+ `.snav`) → 히어로(로고 · 문장 · 버튼 · 사진) → `.glance` 한눈에 4칸 → `#about`(문장 + 원칙 3) → `#menu`(띠 · 5줄) → `#price`(여/남 2열 표) → `#booking`(띠 · 2) → `#visit` → 푸터 + `.quick`.

## 규칙
- 색: 흰 #FFFFFF · 띠 #F4F4F4 · 먹색 #111 · 보조 #555 · 선 #E2E2E2 · 핑크 #F2B8CC(장식만 · 글자 X).
- 숫자 lining + 가격 tabular(Figtree tnum 있음) · `p:not([class])`(R-62/64) · 헤더 불투명(R-61) · 앵커 112/78(R-60) · `.snav`(R-59) · `is-in`(R-57) · R-25 앵커(R-68) · 메뉴 nowrap · 899.98(R-70) · 카드 수 열 맞춤(R-69: 원칙 3 · 예약 2 · 메뉴는 1열 목록) · 모서리 2px · 420 미만 헤더 「먼스왁싱」 숨김.

## 링크
- 네이버 예약 m.place.naver.com/place/2091587093/ticket(메인) · 카카오톡 채널 pf.kakao.com/_PrGxiX · 네이버 지도 2091587093 · 인스타 @month.waxing · 블로그 monthwaxing · 전화 없음
