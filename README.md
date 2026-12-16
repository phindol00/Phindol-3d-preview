# PHINDOL 3D 스튜디오

PHINDOL CREW 캐릭터 GLB 모델을 웹 브라우저에서 구동해 보는 3D 뷰어입니다.
Three.js 기반이며, 걷기 애니메이션 자동 재생, 드래그 회전, 스크롤/핀치 줌,
재생·일시정지, 속도 조절(0.5×/1×/1.5×), 자동 회전, 시점 초기화, 전체 화면을 지원합니다.

UI는 PHINDOL OFFICE와 같은 Liquid Glass 스타일(큰 패널만 블러, 작은 버튼은 틴트·림·반사광,
젤리 프레스, 물방울 탭 인디케이터, 동작 줄이기 대응)이며 모바일 우선으로 설계했습니다.

## 현재 크루

| 캐릭터 | 역할 | 뷰어가 쓰는 파일 (압축본) | 원본 |
|---|---|---|---|
| PHIN R1 (기본 선택) | 대표 | `models/opt/PHIN.glb` | `models/dot-revision/PHIN.glb` |
| SAVOR R1 | 냠부장 | `models/opt/SAVOR.glb` | `models/dot-revision/SAVOR.glb` |
| MIMIC R2 | 밈봇 | `models/opt/MIMIC-R2.glb` | `models/dot-revision/MIMIC-R2.glb` |
| NEX R1 | 테크봇 | `models/opt/NEX-R1.glb` | `models/dot-revision/NEX-R1.glb` |
| PULSE R3 | 엑서봇 | `models/opt/PULSE-R3.glb` | `models/dot-revision/PULSE-R3.glb` |
| 포메 카트 | 카트 | `models/opt/POME-CART-360.glb` | `models/dot-revision/POME-CART-360.glb` |
R1·R2·R3 모델에는 `Walking` 클립이 포함됩니다. 대기와 쪼그려앉기는 기존 뷰어가 뼈로 만드는 동작입니다. PULSE R3는 전용 대기 자세를 쓰며, 쪼그려앉을 때 오른손의 카메라 쥐는 자세를 유지합니다.

이전 원본 PHIN·SAVOR(`models/PHIN.glb`, `models/SAVOR.glb`)는 R1로 대체되어 삭제했습니다(git 태그 `pre-perf-greet` 에 남아 있음).
`?char=PHIN_R1|SAVOR_R1|MIMIC_R2|NEX_R1|PULSE_R3|POME_CART` 로 시작 캐릭터를 고를 수 있고, 마지막 선택은 저장됩니다. 없는 ID는 PHIN R1 로 열립니다.

포메 카트는 `Cart_Circle_360`(7.5초)을 한 번 재생한 뒤 멈춥니다. 재생 버튼으로 처음부터 다시 볼 수 있으며, 사람용 쪼그려앉기나 발소리는 적용하지 않습니다.

### 모델 압축
`models/opt/` 는 원본과 같은 해상도의 텍스처를 WebP(q92)로, 지오메트리를 Draco로 압축한 사본입니다
(gltf-transform `webp --quality 92` → `draco`). 디코더는 three 0.160 과 같은 CDN 버전에서 불러옵니다.
원본 GLB를 수정했다면 같은 명령으로 `models/opt/` 를 다시 만들어 주세요.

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

## 포토 스튜디오 조명

우측 하단 전구 버튼(단축키 **L**)으로 조명 패널을 엽니다.

- **프리셋 9종** — 기본 스튜디오 · 렘브란트 · 버터플라이 · 루프 · 스플릿 · 클램셸 · 림·백라이트 · 골든아워 · 네온. 키/필/림 2개/배경광 조합이며 약 0.5초 동안 부드럽게 전환됩니다.
- **수동 조절** — 키 방위(다이어그램 드래그), 고도, 세기, 색온도(2700–7500K), 부드러움, 키:필 비율, 림 on/off·세기. 값을 바꾸면 "커스텀"으로 표시됩니다.
- **조명 위치 보기** — 3D 장면에 소프트박스 기즈모 표시 · **초기화** · 마지막 설정은 localStorage에 저장됩니다.
- 그림자는 VSM 소프트 섀도(모바일 1024 / 데스크톱 2048), 모바일 DPR 상한 1.75. 모션 줄이기 설정을 존중합니다.
- 공유/테스트용으로 `?light=rembrandt` 같은 URL 파라미터도 지원합니다(저장값은 덮어쓰지 않음).

## 발소리 (신발별 걷기 사운드)

하단 바의 스피커 버튼(단축키 **S**, 끄고 켜기 **M**)으로 발소리를 켭니다. 기본값은 **꺼짐**이며, 첫 탭에서 오디오가 잠금 해제됩니다(iOS 대응). 켜짐 상태·볼륨·바닥 재질은 localStorage에 저장됩니다.

- **접지 감지** — 모델을 불러올 때 걷기 클립을 120Hz로 샘플링해 좌/우 발(`mixamorig:*Foot` / `*ToeBase`)의 월드 높이를 읽고, 스윙 정점 뒤 바닥으로 내려오는 시점을 접지로 찾습니다. 재생 중 AnimationMixer 시간을 따라가며 접지 시각을 AudioContext 시계에 미리 예약하므로 0.5×/1×/1.5×에서도 맞고, 일시정지 중엔 무음이며 루프 경계에서 이중 발사가 없습니다.
- **신발 프로파일** (ROSTER의 `shoe`) — `crocs` 크록스 · `sneaker` 스니커즈 · `trail` 트레일 스니커즈 · `dress` 구두 · `boots` 부츠 · `barefoot` 맨발 · `slippers` 슬리퍼 · `sandal` 샌들. PHIN = 크록스, SAVOR = 트레일 스니커즈(밑창이 두툼한 러그솔 스니커즈).
- **소리** — 샘플 없이 Web Audio로 실시간 합성합니다(저음 몸통 + 필터 노이즈 + 공명/딸깍 + 확률적 마찰음). 걸음마다 피치·음량·음색·좌우 패닝이 달라집니다. 외부 샘플은 사용하지 않아 별도 라이선스 표기가 필요 없습니다.
- **공간(바닥)** — 스튜디오 · 돌길 · 흙길 · 나무데크 · 잡초 풀길. 소리는 신발 프로파일 × 바닥 조합으로 달라지고(예: 크록스+나무데크=속 빈 고무 퉁, 풀길=먹먹한 사각거림, 흙길=보슬한 부스럭, 돌길=또각+잔 자갈), 잔향·흡음도 바닥별로 다릅니다. 기본 음량은 은은하게(약 0.25 게인) 맞췄습니다.
- 새 캐릭터 신발 추가: SHOES에 프로파일을 추가하고 ROSTER 항목에 `shoe: '...'` 지정.

## 공간(바닥) × 조명 연동

발소리 패널의 **공간** 칩(또는 `S` 키)으로 바닥을 고르면 ① 바닥 텍스처(전부 코드로 생성한 절차적 텍스처 — 외부 이미지/라이선스 없음) ② 환경 조명 ③ 발소리 재질이 함께 바뀝니다.

- 환경 조명은 사진 프리셋/수동 값 **위에 얹히는 오버레이**입니다. 프리셋 슬라이더·다이어그램 값은 그대로이고, 환경이 하는 일은 배경·수평선 색조를 환경 쪽으로 기울이기(밝기는 프리셋 그대로 유지 → 로우키/네온 같은 어두운 프리셋의 분위기가 깨지지 않음), 반구광의 바닥 쪽 색을 바닥 재질 색으로(돌=무채 회색, 흙=갈색, 데크=따뜻한 나무색, 풀=초록), 바닥에서 올라오는 약한 바운스 라이트 추가, 키 색온도 소폭 보정, 바닥 반사율에 맞춘 노출 보정입니다. 조명 패널 요약에 `환경 … 보정` 이 표시됩니다.
- 스튜디오(기본)는 보정 0 — 기존 룩과 동일합니다(오버레이가 아무것도 바꾸지 않음). 환경은 0.5초 동안 부드럽게 전환됩니다(reduce-motion이면 즉시).
- 저장/URL: 바닥은 localStorage(`phindol3d.snd.v1`)에 저장되고 `?ground=stone|dirt|deck|grass|studio` 로 임시 지정할 수 있습니다(저장되지 않음). 조명은 기존대로 `?light=<프리셋>`.

- 삭제된 프리셋: 하이키·로우키는 제거되었습니다(9종). 저장값이나 URL의 light 파라미터에 예전 값이 남아 있으면 기본 스튜디오로 대체됩니다.
- 지형 선택 칩(스튜디오·돌길·흙길·나무데크·풀길)은 하단 메뉴 맨 위 줄에 항상 보입니다. 발소리 패널에는 켜기/끄기·볼륨·신발 정보만 남습니다.

## 바닥 디테일 (실사 PBR 텍스처 · CC0)

돌길·흙길·나무데크·풀길은 **Poly Haven**의 CC0 PBR 텍스처를 씁니다(상업적 이용·재배포 자유, 출처 표기 불필요하지만 기록해 둡니다). 라이선스: CC0 1.0 — https://polyhaven.com/license

| 바닥 | Poly Haven 에셋 | 제작자 | 링크 |
|---|---|---|---|
| 돌길 | `grey_stone_path` | Amal Kumar | https://polyhaven.com/a/grey_stone_path |
| 흙길 | `forest_ground_04` | Rob Tuytel · Rico Cilliers | https://polyhaven.com/a/forest_ground_04 |
| 나무데크 | `weathered_brown_planks` | Dimitrios Savva · Rico Cilliers | https://polyhaven.com/a/weathered_brown_planks |
| 풀길 | `leafy_grass` | Charlotte Baglioni | https://polyhaven.com/a/leafy_grass |

- 1K(1024²)로 줄여 WebP로 저장했습니다: `textures/<바닥>_diff.webp(albedo, sRGB) · _nor.webp(normal, OpenGL) · _arm.webp(R=AO, G=Roughness). 4종 합계 약 3.1MB이고, **선택한 바닥의 3장만 지연 로딩**합니다(처음 열 땐 0장). 로딩 전·실패 시엔 코드로 만든 절차적 텍스처가 그대로 보입니다.
- 타일 반복 방지: 삼각 격자 셀마다 무작위 오프셋을 주는 **hex-tiling**(셀 경계는 가중 블렌딩, 데크는 널빤지 방향으로만 이동) + 저주파 색 변화. 이방성 필터링 최대, 컬러스페이스는 albedo=sRGB / normal·ARM=linear.
- 3D 디테일(`InstancedMesh`): 돌길·흙길은 자갈/돌멩이(데스크톱 700·900개, 모바일은 40%), 풀길은 풀잎 덤불 9,000개 + 키 큰 잡초 덤불 260개(모바일 33~40%)와 바람 흔들림(reduce-motion이면 정지). 캐릭터 발밑(반경 약 1.4 이내 큰 자갈, 0.6 이내 풀)은 비워 두고 바닥 자체는 완전히 평평해서 **발이 묻히지 않습니다**. 가장자리는 크기를 줄이며 배경으로 녹아듭니다.
- 널빤지 틈·옹이·나뭇결은 노멀·AO 맵으로 표현합니다(못 머리는 원본 텍스처에 있는 것만). 변위(displacement)는 쓰지 않았습니다(발 겹침 방지).

## 동작 (대기 · 걷기 · 쪼그려앉기)

하단 메뉴의 지형 줄 바로 아래에 **동작** 줄이 있습니다. 기본은 **대기**(똑바로 서서 아주 약하게 숨쉬는 정도)이고, 대기 중에는 발소리가 나지 않습니다.

- **걷기**: 기존 걷기 클립과 발소리. 재생/일시정지·속도 버튼은 걷기에서 동작합니다.
- **쪼그려앉기**: 메시·리깅·디자인은 그대로 두고 뼈만 움직여 만든 동작입니다. 약 0.7초 동안 부드럽게 내려가며, 다리 2본 IK로 발은 바닥에 고정됩니다. 선택된 동작을 다시 누르면 대기로 돌아갑니다.
- 저장: localStorage(`phindol3d.motion.v1`)와 `?motion=idle|walk|squat`. 캐릭터를 바꿔도 선택한 동작은 유지됩니다.

포메 카트는 한 바퀴를 시작 위치와 방향에서 마칩니다. 기본 카메라는 주행 범위 전체를 보여 주며, 핀치/스크롤 확대와 시점 초기화도 사용할 수 있습니다.
