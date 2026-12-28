# PICKNOTE012 링크 모음

`https://picknote012.github.io/` — 네이버 블로그 '고르고, 쓰고, 남기는 곳'(picknote012)의 상품 리뷰·여행 글 링크를 모아 보여 주는 정적 페이지입니다. GitHub Pages로 배포합니다.

## 항목 추가·수정 방법

- `items.json`을 편집합니다. 각 항목은 `cat`(`item` 또는 `travel`), `num`, `img`(이미지 경로), `title`, `desc`, `url`로 구성됩니다.
- 새 이미지는 `img/` 폴더에 넣고 `img` 값에 경로를 적습니다. (권장: 1:1 정사각형)
- 수정 후 커밋하고 `main` 브랜치에 푸시하면 1~2분 안에 반영됩니다.

```bash
git add .
git commit -m "Update items"
git push origin main
```

## 클릭 통계

- `config.js`의 `PICKNOTE_CONFIG`에 ID를 넣으면 클릭 통계가 자동으로 집계됩니다.
  - `goatcounterCode`: GoatCounter 사이트 코드 (예: `"picknote012"`, 무료·쿠키 없음 — https://www.goatcounter.com)
  - `ga4MeasurementId`: Google Analytics 4 측정 ID (예: `"G-XXXXXXXXXX"`)
- 비워 두면 통계 스크립트는 로드되지 않습니다.
