# 팔로워 숲 · 내 나무 찾기

인스타그램 [@followersup.kr](https://www.instagram.com/followersup.kr/) 의 3D 숲 페이지입니다.
팔로워 1명이 나무 1그루가 되고, 아이디로 내 나무를 찾을 수 있어요.

## 파일
- `index.html` : 3D 숲 페이지 (빌드 과정 없이 그대로 열리는 정적 사이트)
- `roster.json` : 팔로워 아이디 명단. 줄 순서가 나무 번호예요. 빠진 사람은 빈 문자열 `""` 로 둬요.
- `meta.json` : 업데이트 날짜, 숲 이름, 진행 중인 이벤트(D-day)
- `assets/ground_snow.glb` / `ground_rain.glb` / `ground_dry.glb` : 눈·비·기본 흙땅 3D 맵 (오늘 날씨에 맞는 것 하나만 불러와요. 파일이 없으면 눈 맵에 색을 입혀 대신 써요)
- `vendor/three/` : three.js 0.160.0 (MIT)

## 배포
Cloudflare Pages: 빌드 명령 없음, 출력 폴더 `/` (저장소 루트).

## 날씨
페이지가 Open-Meteo에서 현재 날씨(기준 좌표: 서울)를 가져와 하늘, 안개, 눈·비에 반영해요. 화면에는 지역 이름을 쓰지 않고 "오늘 숲 날씨"로만 보여 줘요.
주소 뒤에 `?wx=snow` (clear, cloudy, fog, rain, snow / 밤은 `-night`)를 붙이면 날씨를 미리 볼 수 있어요.
