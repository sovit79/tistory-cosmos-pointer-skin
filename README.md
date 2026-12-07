# 우주 심해 포인터 — 티스토리 모션그래픽 다크 스킨

[![license: MIT](https://img.shields.io/badge/license-MIT-22d3ee)](LICENSE)
[![platform: Tistory](https://img.shields.io/badge/platform-Tistory-0ea5e9)](https://tistory.github.io/document-tistory-skin/)
[![v1.0](https://img.shields.io/badge/version-1.0-f59e0b)](dist/cosmos-deep-pointer-skin_v1.0.zip)

![preview1600](docs/images/preview1600.jpg)

이 저장소는 **티스토리 모션그래픽 우주심해 포인터 스킨**의 배포 파일과 설치 절차를 담는다. 스킨은 실제 블로그(sovit79.tistory.com)에 적용·검증된 버전이다.

## 무엇이 움직이나

| 레이어 | 내용 |
|---|---|
| 별 | 110개(모바일 55) twinkling starfield, 깊이별 시차 |
| 성운 | 보라·청·핑크 3색 오로라 글로우가 느리게 유영, 마우스 방향에게 기움 |
| 3D 구름 | 깊이별 크기·속도·bob으로 떠다니는 의사 3D 구름 9장 |
| 신스웨이브 격자 | 지평선 글로우와 함께 무한 전진하는 원근 격자, 소실점이 마우스를 따라감 |
| 부유 글리프 | `기록 실행 개발 성장 AI </> ✦` 등이 회전하며 floats |
| 유성 | 4~12초 간격 별똥별 |
| **포인터** | **마우스를 즉시 추종하는 링 + 스포트라이트**(콘텐츠 위 오버레이 레이어) |
| UI 정합 | 다크 헤더 블러, 검색 알약, 다크 스크롤바, 카드형 '카테고리 다른 글', 광고 톤다운(숨김 아님), 읽기 쉬운 네비 명도 |

모션은 `prefers-reduced-motion` 정적 프레임 폴백, 라이트 테마 자동 감쇠, 터치 디바이스는 탭 추종.

## 설치 (표준)

1. [`dist/cosmos-deep-pointer-skin_v1.0.zip`](https://raw.githubusercontent.com/sovit79/tistory-cosmos-pointer-skin/main/dist/cosmos-deep-pointer-skin_v1.0.zip) 다운로드
2. 티스토리 관리 → **스킨** → 스킨 변경 → **업로드** → zip 선택 → 적용
3. 적용 후 `Ctrl+F5`

## 설치 (업로드 불가 계정 대안)

1. 저장소의 [`SKIN/skin.html`](SKIN/skin.html) 내용을 복사
2. 관리 → **스킨편집** → HTML 편집 → 전체 교체 → 저장
3. `style.css`는 스텁이다 — 모든 테마 레이어는 skin.html 내부 `<style>` 블록에 들어 있다

## 파일 구조 (공식 규격)

```
SKIN ─┬─ index.xml        ← 스킨 정보(이름/버전/제작자/기본값, contentWidth 740)
      ├─ skin.html        ← 본문 템플릿 + ux 테마 레이어 3블록(ux-css/ux2/ux3)
      ├─ style.css        ← 스텁(스타일은 skin.html 내장)
      ├─ preview.gif      ← 112x84
      ├─ preview256.jpg   ← 256x192
      ├─ preview560.jpg   ← 560x420
      └─ preview1600.jpg  ← 1600x1200
```

규격 출처: [티스토리 스킨 공식 문서](https://tistory.github.io/document-tistory-skin/common/files.html)

## 커스터마이즈

- `skin.html` 끝의 `<style id="ux3-css">`/`<script id="ux3-js">` 블록이 우주 씬 전부.
- 색: `ux3-js` 상단 `AUR`/`SPOT` 스프라이트 RGB 값(`110,92,255` 등)만 바꾸면 팔레트가 바뀐다.
- 격자 높이: `horizon()`의 `.62` 값. 글리프 목록: `GLYPHS` 문자열.
- **금칙**: `.main`, `.area-view`, `.wrap-right` 등 조상에 `position:relative`를 주면 안 된다. 히어로(`.article-header`)가 absolute 레이어라 앵커가 옮겨가며 제목이 화면 밖으로 날아간다(실제로 겪은 버그). 오버레이가 필요하면 `isolation:isolate`를 쓸 것.

## 라이선스

MIT + 출처 표기(킨쿤 / sovit79). 자유롭게 수정·재배포하되 저작권 표시는 남긴다.
