# 통영시 생활정보 — `tongyeong`

경상남도 통영시(1읍 6면 8행정동) 생활정보를 한 장에 모은 정적 사이트입니다.
`seosan-info` 지역 생활정보 사이트 공통 구조(9개 탭 · 2026-12-12 슬림화 UI)를 그대로 따릅니다.

- 주소(개통 후): `https://seosan-info.github.io/tongyeong/`
- 상단 허브: `/gyeongnam/?me=1` (경남 통합생활정보)
- 맨 위 띠배너: `https://seosan-info.github.io/hotdeal/` (`data-hotdeal-topbar="1"`)

## 탭과 수록량 (2026-12-12 기준)

| 탭 | 수량 | 출처 |
|---|---|---|
| 🏥 병의원·약국 | 187곳 (약국 48 · 치과 27 · 보건기관 24 · 한의원·한방 20 · 일반의원 13 … / 야간진료 10 · 일·공휴일 28) | 카카오맵 통영시 전수 + 건강보험심사평가원·E-Gen 진료시간 교차 |
| 🛒 마트·편의 | 521곳 (대형마트 14 · 동네마트 348 · 편의점 146 · 전통시장 7 · 생활·편의 6) | 카카오맵 |
| 💪 운동·체육 | 159곳 (골프 50 · 헬스·PT 35 · 태권도·무예 31 · 공공체육 23 · 요가 20) | 카카오맵 |
| 🛝 놀이터·키즈 | 35곳 (근린공원·놀이터 28 · 키즈카페 7) | 카카오맵 |
| 🚗 나들이 | 854곳 (1시간 169 · 1~2시간 465 · 2~3시간 220, 실내 133) | 카카오맵 여행 카테고리 + OSRM 실제 도로 소요시간(통영시청 출발), 섬은 여객선 소요시간 |
| 🎉 축제·공연 | 12건 (공연 8 · 축제·행사 3 · 전시 1) | 통영국제음악재단(TIMF) 공식 공연일정 + 통영시 시민문화회관 + 통영관광개발공사 보도자료 |
| 🎁 내주변할인 | 47개 브랜드 · 133개 지점 | 브랜드 공식 2026년 12월 이벤트 + 카카오맵 통영 매장 |
| 🚌 버스노선표 | 128개 노선 · 8,309개 정류장 | 국토교통부 TAGO(통영시 `38050`) 노선·경유정류소 |
| 🔥 실시간핫딜 | 12카드 | `hotdeal/deals.json` 실시간 연동 |

## 파일

- `index.html` — 빌드 산출물(데이터 내장, 1.2MB)
- `index.template.html` — 템플릿(`const DATA = __DATA__;` 자리 표시자). 창원 템플릿 `53526b5` 기반
- `data-clinic.js` — 병의원·약국 분리 데이터(`window.TONGYEONG_CLINIC`)
- `routes.json` — 노선·정류장(노선도 모달)
- `guide/` — 정적 SEO 페이지 24개(탭 8 + 동·읍·면 15 + 목차), `sitemap.xml`(25 URL), `robots.txt`
- `banner.jpg` · `og.jpg` — 동피랑 벽화마을·통영항·미륵산 케이블카 수채화풍 일러스트(생성 이미지)
- `sw.js` · `manifest.json` · 아이콘 — 홈 화면 추가용
- `tools/gen_guide.py` — `index.html`의 `DATA`를 읽어 `guide/`와 `sitemap.xml`을 다시 만든다

## 빌드 (로컬 작업 폴더 `/workspace/ty`)

```bash
python3 build/ty_harvest.py clinic 0 448 6      # 병의원·약국 수집(카카오 검색 캐시)
python3 build/panel_fetch.py                    # 진료시간 패널(심평원·E-Gen)
python3 build/clinic_build.py                   # → tongyeong/data-clinic.js
python3 build/ty_harvest.py cat all             # 마트·운동·공원·키즈카페
python3 build/tour_harvest.py 0 53              # 나들이 후보(통영 기준 3시간 권역)
python3 build/kids_build.py                     # OSRM 3시간 이내 선별
python3 build/kids_curate.py                    # 대표 명소·섬 보강
python3 build/events_build.py                   # → raw/events_final.json (TIMF·시민문화회관·통영관광개발공사)
python3 build/deals_harvest.py 0 200            # 할인 브랜드 통영 매장
python3 build/bus_stops.py                      # TAGO 경유정류소(Worker 경유)
python3 build/routes_build.py                   # → tongyeong/routes.json
python3 build/data_build.py                     # → tongyeong/index.html
cd tongyeong && python3 tools/gen_guide.py      # → guide/ · sitemap.xml
```

## 원칙

- 개인 휴대전화(010)·개인 이메일·API 키는 페이지에 넣지 않는다(빌드 단계에서 제거).
- 나들이 탭에는 `무료주차` 필터·태그·문구를 넣지 않는다.
- 대형마트 의무휴업은 통영시 매장(이마트·롯데마트 통영점) 점포 안내 기준 매월 둘째·넷째 일요일로 표기한다.
- 지난 일정은 자동으로 숨긴다(종료일 < 오늘). 3개월 창(종료일 2027-03-11)을 넘는 일정은 싣지 않는다.
- `DATA.places`의 `jibun`은 통영시 행정동 기준으로 정규화한다(법정동 17 → 행정동 8 매핑).
  `도천동`(도천·당·인평·평림) · `명정동`(명정·서호) · `중앙동`(중앙·항남·문화·태평) · `정량동`(정량·동호) ·
  `북신동` · `무전동` · `미수동` · `봉평동`(봉평·도남).
- TAGO 일일 한도 초과로 정류장 목록을 못 받은 노선(231·481·440·906의 한 방향)은 `routes.json`에서 제외했다.
