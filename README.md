# PHINDOL 3D 미리보기

PHINDOL 캐릭터 GLB 모델을 웹 브라우저에서 실제로 구동해 보는 3D 뷰어입니다.
Three.js 기반이며, 걷기 애니메이션 자동 재생, 드래그 회전, 스크롤/핀치 줌,
재생·일시정지, 속도 조절(0.5×/1×/1.5×), 자동회전, 시점 리셋을 지원합니다.

현재 탑재 캐릭터:

| 캐릭터 | 역할 | 파일 |
|---|---|---|
| PHIN | 대표 | `models/PHIN.glb` |
| SAVOR | 냠부장 | `models/SAVOR.glb` |

MIMIC(밈봇)·PULSE(엑서봇)·NEX(테크봇)는 제작이 끝나면 같은 방식으로 추가됩니다.

## 실행 방법

### GitHub Pages
저장소 Settings → Pages에서 브랜치를 지정하면
`https://phindol00.github.io/phindol-3d-preview/` 에서 바로 열립니다.

### 로컬
GLB 로딩 때문에 `file://` 로는 열리지 않습니다. 정적 서버로 띄워주세요.

```bash
cd phindol-3d-preview
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000
```

## 캐릭터 추가 방법

1. 걷기 애니메이션이 포함된 GLB를 `models/` 폴더에 넣습니다. (예: `models/MIMIC.glb`)
2. `index.html`의 `ROSTER` 배열에 한 줄 추가합니다.

```js
{ id: 'MIMIC', label: 'MIMIC (밈봇)', file: 'models/MIMIC.glb' },
```

버튼과 숫자키 단축키가 자동으로 생성됩니다. 애니메이션 클립 이름에
`walk`가 들어가면 그 클립을 우선 재생하고, 없으면 첫 번째 클립을 재생합니다.

## 모델 파일에 대해

- 원본 GLB(약 17~19MB)에서 텍스처만 JPEG로 재인코딩한 웹용 경량본(약 6MB)입니다.
  지오메트리·리깅·애니메이션은 원본과 동일합니다.
- 이 저장소에는 GitHub 업로드 방식의 제약으로 모델이 base64 텍스트
  (`models/*.glb.b64`)로 들어 있습니다. 뷰어가 자동으로 디코딩해 로드합니다.
  실제 `.glb` 파일을 같은 위치에 두면 그쪽을 우선 사용합니다.

## 라이선스

- 뷰어 코드: [MIT](LICENSE)
- 캐릭터 모델(PHIN, SAVOR 등 PHINDOL 캐릭터): PHINDOL 프로젝트의 캐릭터입니다.
  코드와 달리 모델의 권리는 제작자에게 있으며, 무단 상업 이용은 허용되지 않습니다.
