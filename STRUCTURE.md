# STRUCTURE — somidam-sample (소미담 평촌점 SOMIDAM)

> 배포 주소(예정): https://somidam-sample.lgt3232.workers.dev/ · 레포 Daorl8/somidam-sample(**비공개 · 이름 그대로**) · v0.1.0

## 파일
| 파일 | 역할 | 배포 |
|---|---|---|
| index.html | 단일 페이지(뼈대 sample_base + CSS · JS 인라인 · 로고 선 그림 SVG symbol) · 「보자기 선물관」 | ✅ |
| sd-bojagi1.webp · sd-bojagi2.webp | 히어로 콜라주 정사각 800×800 | ✅ |
| sd-bojagi3.webp · sd-bojagi4.webp | 히어로 콜라주 800×1000 | ✅ |
| sd-ribbon.webp · sd-company.webp · sd-pack.webp | 선물 · 답례 카드 800×1000 | ✅ |
| sd-cream.webp · sd-assort.webp | 크림떡세트 · 크리미세트 900×1125 | ✅ |
| sd-store.webp | 이야기 매장 사진 900×1125 | ✅ |
| sd-pretendard.woff2 | Pretendard 300–700 서브셋(화면 글자 + alt + ASCII) | ✅ |
| sd-dmserif.woff2 | DM Serif Display 400 ASCII · © | ✅ |
| sd-josefin.woff2 | Josefin Sans 400–600 ASCII · © | ✅ |
| og-sd.jpg | 공유 이미지 1200×630(크림 + 로고 | 보자기 사진) | ✅ |
| favicon-sd.png | 아이콘 180×180(크림 + 로고 선 그림) | ✅ |
| wrangler.toml | name = somidam-sample | 설정 |
| .assetsignore | 뼈대 assetsignore.txt 그대로 | 설정 |
| CHANGELOG.md · STRUCTURE.md | 문서(배포 제외) | ❌ |
| img/ | 사장님 원본 이미지 · _원문.md · _unused/(sd-wedding.webp 고객 이름 스티커) (배포 제외) | ❌ |

## 페이지 구조
헤더(sticky 흰 · 로고 + 소미담 SOMIDAM · 메뉴 5 · 전화 주문 / 900 미만 + 섹션 링크 줄) → 히어로 #top(크림 · 글 5 : 보자기 콜라주 6 / 모바일 글 위 · 콜라주 아래) → #gift(흰 · 사진 카드 3 + 이런 자리에 12칸) → #menu(크림 · 세트 카드 2 + 소개 두 문장) → #story(흰 · 매장 사진 | 소개 · 주차가능 · 단체석완비) → #order(남색 · 전화 두 줄) → #visit(크림 · 주소 · 지하철 · 찾아가는길 · 요일별 영업시간 · 전화 · 버튼 3 | 좌표 지도) → 푸터(먹 갈색) → 모바일 하단 바(전화 주문 · 선물 · 답례 · 오시는 길)

## 토큰 (v0.1.0)
흰 #FFFFFF · 크림 #F7F4F1 · 선 #E7DED7 · #D6C9BF · 먹 #3B2A20 · 본문 #4D4039 · 회색 #6F625A · 갈색 글자 #8A4E30 · 로고 #A0613E · 자주 #7E2340 · 남색 #283A5E(메인 버튼 · 주문 판 · 하단 바) · 분홍 #E9B9BD · 연초록 #A8BBA6 · 남색 위 글자 #C9D3E6 · 모서리 2px · --head PC 73 / 모바일 103 / 가로 폰 61

## 로고 다시 만들기
img/435338657_…_n.jpg 의 y 130–945 · x 340–730 · 밝기 < 185 → potrace(반전 마스크) → path(371×544 마크 · 371×797 마크 + 글자). index.html은 마크만 씀.
