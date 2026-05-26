# Image Poet — sample_v2

광주비엔날레 2026 *You must change your life* 키비주얼 후보 30장에 대한 이중언어 시 생성 결과 archive.

- KAIST 시각도구연구실 (강이룬) 제작
- Read-only 정적 페이지 (Vercel 호스팅용)
- 본 도구의 소스: [visinst/image-poet](https://github.com/visinst/image-poet)

## 구성

```
index.html               리뷰 UI (필터·정렬·라이트박스·세부정보)
api/sets.json            셋 stats (sample_v2 단일)
api/list_sample_v2.json  30장의 시 + 점수 (literalness, rilke, sim_concept, sim_style)
assets/title.svg         Image Poet 워드마크
assets/multilingual.js   강이룬 multilingual.js v2 (vendor)
assets/Hakgyoansim*.ttf  학교안심 바른바탕 (한국교육환경보호원)
images/                  sample_v2 30장 webp
```

## 시 시스템

- 3-pass: 이미지 → pressure vectors → semantic distance → 10줄 시 (EN 4 + KO 4 + 고정 종결 2줄)
- 활성 프롬프트: pass3_poem_v7 (sample_v2 생성 당시 기준)
- 한글: 학교안심 바른바탕 Bold + Times New Roman 합성글꼴 (multilingual.js v2)

## 로컬에서 보기

```bash
python3 -m http.server 8421
# → http://localhost:8421
```
