# STRUCTURE — somidam-sample (소미담 평촌점 SOMIDAM)

> 배포 주소(예정): https://somidam-sample.lgt3232.workers.dev/ · 레포 Daorl8/somidam-sample(**비공개 · 이름 그대로**) · v0.2.0 「모시 조각보」

## 파일
| 파일 | 역할 | 배포 |
|---|---|---|
| index.html | 단일 페이지(뼈대 sample_base + CSS · JS 인라인 · 로고 선 그림 SVG symbol) · 「모시 조각보」 | ✅ |
| sd-bojagi1.webp · sd-bojagi2.webp | 정사각 800×800(히어로 조각 · 선물 「선물용」 조각) | ✅ |
| sd-bojagi3.webp · sd-bojagi4.webp | 히어로 큰 조각 · 세로 조각 800×1000 | ✅ |
| sd-ribbon.webp · sd-company.webp · sd-pack.webp | 선물 조각보 사진 800×1000 | ✅ |
| sd-cream.webp · sd-assort.webp | 크림떡세트 · 크리미세트 900×1125 | ✅ |
| sd-store.webp | 이야기 매장 사진 900×1125 | ✅ |
| sd-pretendard.woff2 | Pretendard 300–700 서브셋(화면 글자 + alt + ASCII) | ✅ |
| sd-dmserif.woff2 | DM Serif Display 400 ASCII · © | ✅ |
| sd-josefin.woff2 | Josefin Sans 400–600 ASCII · © | ✅ |
| og-sd.jpg | 공유 이미지 1200×630(크림 + 로고 | 보자기 사진) | ✅ |
| favicon-sd.png | 아이콘 180×180(크림 + 로고 선 그림) | ✅ |
| wrangler.toml | name = somidam-sample | 설정 |
| .assetsignore | 뼈대 assetsignore.txt 그대로 | 설정 |
| _old/index_v0.1.0.html | 롤백용 v0.1.0 「보자기 선물관」(배포 제외 · 레포에 안 올림) | ❌ |
| CHANGELOG.md · STRUCTURE.md | 문서(배포 제외) | ❌ |
| img/ | 사장님 원본 이미지 · _원문.md · _unused/(sd-wedding.webp 고객 이름 스티커) (배포 제외) | ❌ |

## 페이지 구조
헤더(sticky 미색 · 로고 + 소미담 SOMIDAM · 메뉴 5 · 전화 주문 / 900 미만 + 섹션 링크 줄) → 히어로 #top(한지 · 조각보 판 PC 6열×3행 = 글 조각 3×3 | 보자기 큰 사진 2×2 · 「선물용」 장미 칸 · 세로 사진 · 작은 사진 · 「답례품」 모시 칸 / 모바일 2열) → #gift(미색 · 조각보 판 PC 4열 「r r w c / r r d c / o p p b / s n n b」 = 사진 4 + 자리 이름 조각 5(쪽 칸 1) / 모바일 2열) → #menu(한지 · 세트 조각 2 + 소개 두 문장) → #story(미색 · 매장 사진 | 소개 · 주차가능 · 단체석완비) → #order(쪽 + 그레인 · 전화 두 줄) → #visit(한지 · 주소 · 지하철 · 찾아가는길 · 요일별 영업시간 · 전화 · 버튼 3 | 좌표 지도) → 푸터(먹 갈색) → 모바일 하단 바(전화 주문 · 선물 · 답례 · 오시는 길)

## 부품
- `.jgb` 조각보 판: 바탕 = 이음선색 · gap/padding 3px.
- `.pt` 조각: `--pc` 바탕색 + `--grain`(SVG 노이즈) + `--weave`(가는 직조선) · `::after` 안쪽 7px 바늘땀 점선.
- `.pt.ph` 사진 조각(img 절대 채움 · figcaption 미색 이름표) · `.pt.tx` 글자 조각(아래 왼쪽 정렬) · `.pt.dark` 쪽 조각.

## 토큰 (v0.2.0)
미색 #FBF9F5(--white) · 한지 #F3EEE6(--cream) · 모시 #ECE4D9 · #E3D8CA · 말린 장미 칸 #D8BDB8 · 이음선 #D3C7B8 · 선 #E3D9CC · 먹 #3B2A20 · 본문 #4D4039 · 회색 #665850 · 갈색 글자 #8A4E30 · 로고 #A0613E · 자주 글자 #7E4E51 · 쪽 #2F3A4A(메인 버튼 · 주문 판 · 하단 바 · 어두운 칸) · 쪽 위 글자 #D9B8B3 · #C9D0DA · 모서리 2px · --head PC 73 / 모바일 103 / 가로 폰 61

## 로고 다시 만들기
img/435338657_…_n.jpg 의 y 130–945 · x 340–730 · 밝기 < 185 → potrace(반전 마스크) → path(371×544 마크 · 371×797 마크 + 글자). index.html은 마크만 씀.
