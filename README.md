# 너튜브 — 세종뉴스 8

강성은 영상 작업의 시청 페이지입니다. 화면 속 방송사, 사건, 인물은 모두 허구입니다.

## 구성

```
index.html        페이지 (HTML·CSS·JS 한 파일)
assets/video.mp4  영상 (H.264, 1280×720, 25초)
assets/poster.jpg 재생 전 화면
assets/thumb.jpg  링크 미리보기 이미지 (1200×630)
assets/s*.jpg     장면 썸네일
.nojekyll         GitHub Pages가 파일을 그대로 서빙하도록
```

## GitHub Pages로 올리기

1. 새 저장소 `neotube`를 만들고 이 폴더 안의 파일을 전부 올립니다.
2. Settings → Pages → Source: `Deploy from a branch`, Branch: `main` / `(root)` → Save.
3. 1~2분 뒤 `https://USERNAME.github.io/neotube/` 에서 열립니다.
4. `index.html` 11번째 줄의 `USERNAME`을 본인 GitHub 아이디로 바꿔야 카톡 미리보기 이미지가 뜹니다.
   (미리보기 이미지는 전체 주소여야 합니다. 저장소 이름이 다르면 `neotube`도 바꿔 주세요.)
5. 카톡 미리보기가 예전 것으로 뜨면 https://developers.kakao.com/tool/clear/og 에서 주소를 넣고 초기화합니다.

## 수정할 곳 (index.html)

- 제목·조회수·구독자·설명: `<div class="info">` 안의 텍스트
- 장면 목록: 스크립트 맨 위 `const SC=[...]` (시간 `t`는 초 단위)
- 영상 교체: `assets/video.mp4`를 같은 이름으로 덮어쓰기
