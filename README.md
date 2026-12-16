# WebCanvas Studio Pro (PWA)

웹페이지 이미지 추출·PNG/ICO/PDF 변환, 전체 스크롤 캡처, 구간 발췌 및 이어붙이기 스튜디오.
GitHub Pages에 올리면 PC(Chrome/Edge)와 모바일(Android Chrome·삼성 인터넷, iOS Safari)에 앱처럼 설치됩니다.

## GitHub Pages 배포
1. GitHub에서 새 저장소(Repository) 생성 (예: `webcanvas-studio`)
2. 이 폴더의 **모든 파일과 폴더 구조 그대로** 업로드 (`.nojekyll` 포함)
   - 웹: **Add file > Upload files** 로 폴더째 드래그
3. 저장소 **Settings > Pages > Build and deployment**
   - Source: `Deploy from a branch` / Branch: `main` / 폴더: `/ (root)` → Save
4. 1~2분 후 `https://<계정명>.github.io/<저장소명>/` 접속

## 설치 방법
- **PC (Chrome/Edge)**: 주소창 오른쪽 설치 아이콘 → 설치
- **Android (Chrome)**: 메뉴 ⋮ → 앱 설치 / 홈 화면에 추가
- **Android (삼성 인터넷)**: 메뉴 ≡ → 현재 페이지 추가 → 홈 화면
- **iPhone/iPad (Safari)**: 공유 → 홈 화면에 추가

## 파일 구성
| 파일 | 설명 |
|---|---|
| `index.html` | 앱 본체 |
| `manifest.json` | 설치 정보(이름·아이콘·테마색) |
| `sw.js` | 서비스 워커(오프라인 캐시) |
| `assets/` | Tailwind CSS, Lucide, JSZip (로컬 내장 → 오프라인 실행) |
| `icons/` | PNG 아이콘 (192/512/maskable/apple-touch) |

## 업데이트할 때
`index.html` 등을 수정해 다시 올린 뒤 `sw.js`의 `VERSION` 숫자를 올려 주세요(`v3` → `v4`). 설치된 앱은 다음 실행 시 새 버전으로 교체됩니다.

## 참고
- 이미지 추출 기능은 외부 프록시(allorigins)를 사용하므로 인터넷 연결이 필요합니다. 앱 화면·변환·캡처 편집은 오프라인에서도 동작합니다.
- 폰트(Pretendard/Inter)는 처음 한 번 온라인에서 받아 캐시되며, 없으면 시스템 폰트로 대체됩니다.
