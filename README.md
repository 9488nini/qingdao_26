# 你好，青岛！
2026-12-13–15. Mobile-first static travel app; no shared backend.

## Run / deploy
Use `python -m http.server 8000` in this directory, then open http://localhost:8000. GitHub Pages: upload files at repository root, select main / (root). Do not push without owner approval. On iPhone Safari, open the deployed HTTPS site, share → Add to Home Screen; open once online, then test in airplane mode. Local HTML preview does not install the service worker. No account, keys or real expense records should be committed.

## Structure
- index.html: home, embedded supplied photograph, styles
- app.js: UI, data, offline persistence and API clients
- sw.js: same-origin app shell cache (increment cache version on releases)
- manifest.json / icon.svg: installation metadata

## Data and limitations
LocalStorage is per browser/origin; clearing website data deletes records. Schedule can be copied as text and imported on another device. No real-time sync. The preview and deployed site use different origins, so data will not transfer automatically. Exchange rates: open.er-api.com, daily reference, not card settlement. Weather: Open-Meteo. Translation: MyMemory, sends entered text to a third party; no sensitive data; external services may be unavailable in China. Maps: Amap URI search, not guaranteed turn-by-turn navigation. Free text translation is online only. Official emergency contact source: https://www.mofa.go.kr/cn-qingdao-ko/wpge/m_1364/contents.do (checked 2026-12-12). Confirm return flight time and Mass locally. User-provided photo: verify permission before public deployment. No external fonts, uses iOS system font.

## Schedule import
```
[12/13]
08:10 | 인천공항 출발 | | 한국 시간
18:00 | 주일미사 | 圣弥厄尔教堂 | 현지 확인
[12/14]
09:00 | 아침 식사
[12/15]
09:00 | 호텔 체크아웃 준비
```
Dates 13–15 only; time and title required. Place and note optional. Exact duplicate rows skipped.
