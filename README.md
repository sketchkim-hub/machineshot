# 기계 작동 소개 영상

이 저장소에는 Remotion 컴포지션 세 개가 있습니다.

| 컴포지션 | 내용 |
| --- | --- |
| `TrowelIntro` | 승용식 쌍발 트로웰 작동 소개 (Blender 3D 렌더) |
| `ShredderGuide` | 산업용 2축 파쇄기: 작동 원리, HS 코드, 자율안전확인과 세관장 확인, 수입 일정과 창고 예약, 안전 수칙 (CAD 도면 스타일, 약 3분) |
| `FreezerGuide` | 산업용 나선형 급속 냉동기 수입: 구조와 원리, 공장 배치도, 냉동 능력·냉매, 세관장 확인(전기·전파 인증), 고압가스 안전검사 (CAD 도면 스타일, 약 3분) |

**게임**: `game/` 폴더에는 Blender 로우폴리 에셋으로 만든 화훼 절화 농장 3D 게임 **꽃길농장**이 있습니다. 실행 방법과 디자인 문서는 [`game/README.md`](game/README.md)에 있습니다.

파쇄기와 냉동기 영상은 SVG로 그린 도면 애니메이션이라 Blender 렌더가 필요 없습니다. 냉동기 대본은 `narration/freezer_script.json`(`--name freezer`)입니다.

```bash
TTS_MODEL_DIR=... python3 narration/tts.py --script narration/shredder_script.json --name shredder
npx remotion render src/index.ts ShredderGuide out/shredder_guide.mp4
```

- 대본: `narration/shredder_script.json`. 자막과 읽는 문장이 다르면 `say`, 문장별 속도는 `speed`로 지정합니다.
- 특정 문장만 다시 만들기: `--only hscode_2,kcs_1`
- 발음 검증(`--verify`): 문장마다 여러 번 생성해서 받아쓰기 오류가 가장 적은 결과를 고릅니다.
- HS 코드와 일정은 예시입니다. 실제 수입 전에 관세사 상담이나 품목분류 사전심사로 확인하세요.

---

## 승용식 쌍발 트로웰

Blender로 렌더한 3D 모델과 한국어 TTS 나레이션을 Remotion으로 합성해 약 2분 30초 분량의 1080p 소개 영상을 만듭니다.

## 구성

| 경로 | 내용 |
| --- | --- |
| `blender/trowel3d.py` | 트로웰 3D 모델과 렌더 모드(턴테이블, 아래에서 본 뷰, 클로즈업 컷, 라벨 좌표 추출) |
| `narration/script.json` | 대본(장면별 문장)과 목소리 설정 |
| `narration/tts.py` | 오프라인 TTS(sherpa-onnx + Supertonic 3)로 문장별 음성과 `src/narration.json` 타임라인 생성 |
| `narration/music.py` | 잔잔한 배경음을 numpy로 합성 (`public/music.wav`) |
| `src/` | Remotion 영상. 장면 길이는 나레이션 길이에 맞춰 자동으로 계산 |
| `scripts/build.sh` | 전체 파이프라인 한 번에 실행 |

장면 순서: 인트로 → 주요 구성 → 작동 원리(로터 반대 회전) → 작업 전 점검 → 시동과 조작 → 마감 작업 순서 → 안전 수칙 → 마무리

## 만들기

```bash
npm install
pip install bpy==4.2.0 sherpa-onnx soundfile numpy scipy

# TTS 모델 (약 140MB)
curl -LO https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/sherpa-onnx-supertonic-3-tts-int8-2026-05-11.tar.bz2
tar xjf sherpa-onnx-supertonic-3-tts-int8-2026-05-11.tar.bz2 -C models/

TTS_MODEL_DIR=models/sherpa-onnx-supertonic-3-tts-int8-2026-05-11 ./scripts/build.sh
```

- 대본을 고친 경우에는 `narration/tts.py`만 다시 실행하면 됩니다. 영상 타이밍은 자동으로 따라갑니다.
- 목소리는 `narration/script.json`의 `voice.sid`로 바꿉니다(0–4는 여성, 5–9는 남성). `speed` 값이 클수록 말이 빨라집니다.
- 미리보기: `npm run dev`
- Chromium을 따로 받을 수 없는 환경이라면 `REMOTION_BROWSER=/path/to/headless_shell`을 지정합니다.
- 렌더 이미지(`public/render/`)와 배경음은 용량 문제로 저장소에 넣지 않았습니다. `build.sh`를 실행하면 다시 만들어집니다.

## 라이선스 메모

- 폰트: Noto Sans KR (SIL OFL, `public/fonts/OFL.txt`)
- TTS: Supertonic 3 (Supertone) ONNX 모델, sherpa-onnx 런타임
