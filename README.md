# PHINDOL 3D 스튜디오

PHINDOL CREW 캐릭터 GLB 모델을 웹 브라우저에서 구동해 보는 3D 뷰어입니다.
Three.js 기반이며, 걷기 애니메이션 자동 재생, 드래그 회전, 스크롤/핀치 줌,
재생·일시정지, 속도 조절(0.5×/1×/1.5×), 자동 회전, 시점 초기화, 전체 화면을 지원합니다.

UI는 PHINDOL OFFICE와 같은 Liquid Glass 스타일(큰 패널만 블러, 작은 버튼은 틴트·림·반사광,
젤리 프레스, 물방울 탭 인디케이터, 동작 줄이기 대응)이며 모바일 우선으로 설계했습니다.

## 현재 크루

| 캐릭터 | 역할 | 상태 |
|---|---|---|
| PHIN | 대표 | 준비 완료 (`models/PHIN.glb`, 웹용 경량본 · 텍스처 JPEG q95) |
| PULSE | 엑서봇 | 제작 중 |
| NEX | 테크봇 | 제작 중 |
| SAVOR | 냠부장 | 제작 중 |
| MIMIC | 밈봇 | 제작 중 |

모델이 없는 슬롯은 "제작 중 · Coming soon" 빈 상태로 표시되고, 컨트롤은 비활성화됩니다.

## 실행 방법

### GitHub Pages
`https://phindol00.github.io/Phindol-3d-preview/` 에서 열립니다.

### 로컬
GLB 로딩 때문에 `file://` 로는 열리지 않습니다. 정적 서버로 띄워주세요.

```bash
cd Phindol-3d-preview
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000
```

## 캐릭터 추가 방법

1. 걷기 애니메이션이 포함된 GLB를 `models/` 폴더에 넣습니다. (예: `models/PHIN.glb`)
   - GitHub 업로드 제약으로 base64 텍스트로 올릴 때는 `models/PHIN.glb.b64.1`, `.b64.2`, … 조각
     (또는 `models/PHIN.glb.b64` 한 개)으로 두면 뷰어가 자동으로 디코딩합니다.
2. `index.html`의 `ROSTER` 배열에서 해당 캐릭터의 `file: null` 을 경로로 바꿉니다.

```js
{ id: 'PHIN', label: 'PHIN (대표)', role: '대표', color: '#c9962e', file: 'models/PHIN.glb' },
```

실제 `.glb` 파일이 있으면 그쪽을 우선 사용합니다. 애니메이션 클립 이름에 `walk`가 들어가면
그 클립을 우선 재생하고, 없으면 첫 번째 클립을 재생합니다.

## 이전 버전

리디자인 전 버전(PHIN·SAVOR 모델 포함)은 git 태그 `pre-redesign` 에 보관되어 있습니다.

## 라이선스

- 뷰어 코드: [MIT](LICENSE)
- 캐릭터 모델: PHINDOL 프로젝트의 캐릭터입니다. 코드와 달리 모델의 권리는 제작자에게 있으며, 무단 상업 이용은 허용되지 않습니다.
