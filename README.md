# 방또샵 (BangTToShop)

포토샵처럼 레이어로 작업하는 무료 이미지 편집 프로그램입니다.

**100% 무료 · 가정용·상업용 모두 사용 가능 · 광고 없음 · 정보 수집 없음**

새 버전 확인 때만 GitHub에 접속하며, Help 메뉴(Check for Updates on Startup)에서 끌 수 있습니다.

## 다운로드

오른쪽 **Releases**에서 최신 버전을 받으세요.

| 운영체제 | 파일 |
|---|---|
| Windows 10 / 11 (64비트) | `BangTToShop-Setup.exe` |
| macOS (Apple 실리콘) | `BangTToShop-arm64.dmg` |

- 코드 서명이 없어서 Windows에서 처음 실행할 때 "Windows의 PC 보호" 창이 뜰 수 있습니다. **[추가 정보] → [실행]**을 누르세요.
- macOS에서는 Apple 공증을 받지 않아 처음 실행할 때 "BangTToShop을(를) 열 수 없음" 창이 뜹니다. **[완료]**로 닫고(휴지통으로 옮기지 마세요) **시스템 설정 → 개인정보 보호 및 보안** 맨 아래의 **[그래도 열기]**를 누른 뒤 암호를 입력하세요. 버튼이 보이지 않으면 터미널에서 `xattr -cr /Applications/BangTToShop.app`을 한 번 실행한 뒤 다시 여세요.

## 특징

- PSD 파일을 레이어 그대로 열고 저장
- 레이어, 마스크, 레이어 스타일, 조정, 필터
- 선택·자르기·변형·브러시·텍스트·도형 등 편집 도구
- RGB·CMYK·인덱스 색상(최대 256색) 모드, 팔레트를 고르는 GIF 내보내기
- 사진, 디자인 파일, 카메라 RAW까지 폭넓은 형식 지원
- 모든 작업을 내 컴퓨터에서 처리

## 지원 형식

- 열기: PSD, PNG, JPG, WebP, GIF, BMP, AVIF, SVG, ICO, TIFF, TGA, DDS, PCX, PBM/PGM/PPM, HEIC/HEIF, PDF, AI
- 카메라 RAW: DNG, CR2, CR3, NEF, ARW, RW2, RAF, ORF, PEF, SRW 등
- 저장·내보내기: PSD, PNG, JPG, WebP, TIFF, TGA, BMP, GIF, ICO, PDF, SVG

## 라이선스

방또샵은 개인·가정·기업·학교 등 어디서든 무료로 사용할 수 있습니다.
원본 그대로 무료 재배포는 가능하지만 판매나 변조 배포는 할 수 없습니다. 전문은 [LICENSE.txt](LICENSE.txt)를 보세요.

### 포함된 오픈소스

- **Electron** — MIT License (https://github.com/electron/electron)
- **Chromium** — BSD 계열 라이선스 (설치 폴더의 LICENSES.chromium.html)
- **ag-psd** (PSD) — MIT License (https://github.com/Agamnentzar/ag-psd)
- **PDF.js** (PDF, AI) — Apache License 2.0 (https://github.com/mozilla/pdf.js)
- **UTIF.js** (TIFF) — MIT License (https://github.com/photopea/UTIF.js)
- **fflate** — MIT License (https://github.com/101arrowz/fflate)
- **Material Symbols** (창 버튼 아이콘) — Apache License 2.0 (https://github.com/google/material-design-icons)
- **LibRaw-Wasm** (카메라 RAW) — ISC License (https://github.com/ybouane/LibRaw-Wasm)
  - LibRaw: GNU LGPL v2.1 또는 CDDL v1.0 (https://github.com/LibRaw/LibRaw)
- **libheif-js** (HEIC, libheif·libde265 포함) — GNU LGPL v3 ([LGPL-3.0.txt](LGPL-3.0.txt))
  - 소스 코드: https://github.com/catdad-experiments/libheif-js
  - libheif: https://github.com/strukturag/libheif
  - libde265: https://github.com/strukturag/libde265
