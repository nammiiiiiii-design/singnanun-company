# 신나는컴퍼니 공식 로고 (B안)

**S + 상승 곡선 + SING Yellow 별빛** — 2026-12-13 확정. 홈페이지 헤더·푸터·파비콘·공유 이미지와
같은 도형을 씁니다. 글자는 모두 패스로 변환되어 있어 어느 기기·프로그램에서도 같은 형태로 보입니다.

| 파일 | 배경 | 쓰는 곳 |
| --- | --- | --- |
| `singnanun-logo-mark-light.svg` / `.png` | 밝은 배경 (투명) | 흰 종이·아이보리 배경의 명함, 교안, 제안서, 문서 머리 |
| `singnanun-logo-mark-dark.svg` / `.png` | 어두운 배경 (투명) | 남색·사진 위, 어두운 표지, 영상 자막 |
| `singnanun-logo-full-light.svg` / `.png` | 밝은 배경 (투명) | 회사 이름까지 함께 넣는 가로 조합 — 제안서 표지, 서명, 프로필 상단 |
| `favicon.svg` | 남색 사각 | 브라우저 탭 아이콘 (홈페이지에는 인라인으로 들어가 있음) |

## 색

| 이름 | 값 | 역할 |
| --- | --- | --- |
| Deep Navy | `#1B2336` | S와 상승 곡선 (밝은 배경) |
| Warm Ivory | `#F7F5F0` | S와 상승 곡선 (어두운 배경) |
| SING Yellow | `#FFD900` | 별빛 — 로고에서 유일한 노랑. 크기를 키우거나 다른 요소에 쓰지 않습니다 |

## PNG 사양

- `mark-light` / `mark-dark` : 1535 × 1110 px, RGBA(투명 배경)
- `full-light` : 5146 × 1201 px, RGBA(투명 배경)

인쇄용으로 더 큰 파일이 필요하면 SVG를 그대로 넘기거나 아래로 다시 뽑습니다.

```bash
python3 tools/render_svg_png.py assets/logo/singnanun-logo-mark-light.svg out.png 2400
```

## 쓰지 말 것

- 별빛을 키우거나 뚱뚱한 4각 스파클로 바꾸지 않습니다. (AI 서비스 아이콘처럼 보입니다)
- S의 비율을 늘이거나 기울이지 않습니다.
- 로고 뒤에 그라데이션·그림자를 깔지 않습니다. (홈페이지의 아주 옅은 drop-shadow 정도만)
- 노랑을 다른 요소의 강조색으로 확장하지 않습니다.

## 다시 만들기

```bash
python3 tools/make_logo_assets.py                    # SVG 3종 재생성
python3 tools/render_svg_png.py <svg> <png> <가로px>  # PNG 렌더
```

별빛 크기·허리·곡선은 `tools/logo_build.py` 의 `DEFAULT_STAR`(cx·cy·rx·ry·waist)와 `DEFAULT_CURVE`에서 조정합니다.
