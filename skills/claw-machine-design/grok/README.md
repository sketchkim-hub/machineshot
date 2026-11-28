# 그록(Grok)에서 이 스킬 쓰기

이 폴더(`skills/claw-machine-design/`)는 `SKILL.md` + `references/` 구조의 에이전트 스킬 형식입니다. 스킬 폴더를 직접 읽는 도구(Claude Code 등)는 폴더를 그대로 넣으면 되고, 그록처럼 지침과 파일 첨부로 동작하는 챗봇은 아래 방법 중 하나를 씁니다.

## 방법 1. 그록 프로젝트 (권장)

1. grok.com에서 새 프로젝트를 만듭니다(예: "인형뽑기 게임").
2. 프로젝트 지침(instructions)에 `grok/system-prompt.md` 내용을 통째로 붙여 넣습니다.
3. 프로젝트 파일로 다음을 올립니다.
   - `references/tokens.css`, `references/tokens.json`
   - `references/components.md`, `references/motion.md`, `references/balance.md`, `references/sound.md`, `references/checklist.md`
   - `references/3d.md` (3D 뷰 규칙)
   - `assets/demo.html` (2D 기준 구현), `assets/demo3d.html` (3D 기준 구현)
4. 프로젝트 안에서 대화를 시작합니다.

```
첨부한 demo3d.html을 출발점으로 인형을 50개로 늘리고, 쉬운 난이도에서는
집게 아래 바닥에 조준점을 보여 줘. 3d.md 규칙을 지켜 줘.
```

```
첨부한 demo.html을 출발점으로, 캐비닛 색을 민트 테마로 바꾸고
특대 인형을 잡으면 수집함에 금색 테두리로 진열되게 해 줘.
```

## 방법 2. 사용자 지정 지침

설정의 사용자 지정 지침(Customize / Custom Instructions)에 `system-prompt.md`를 붙여 넣습니다. 모든 대화에 적용되므로 인형뽑기 작업을 할 때만 켜 두는 것이 좋습니다. 글자 수 제한에 걸리면 `[사운드]`, `[접근성]` 단락부터 지우고, 3D를 쓰지 않으면 `[3D 뷰]` 단락도 지웁니다.

## 방법 3. xAI API로 만든 봇

자체 봇(디스코드·텔레그램·웹 등)에서 xAI API를 부른다면 `system-prompt.md`를 system 메시지로 넣습니다.

```python
from pathlib import Path
from openai import OpenAI  # xAI API는 OpenAI 호환 엔드포인트를 제공

client = OpenAI(base_url="https://api.x.ai/v1", api_key="XAI_API_KEY")
system = Path("skills/claw-machine-design/grok/system-prompt.md").read_text(encoding="utf-8")
tokens = Path("skills/claw-machine-design/references/tokens.css").read_text(encoding="utf-8")

resp = client.chat.completions.create(
    model="grok-4",  # 쓰는 계정에서 사용할 수 있는 최신 Grok 모델 이름으로 바꾸세요
    messages=[
        {"role": "system", "content": system + "\n\n[tokens.css 원본]\n" + tokens},
        {"role": "user", "content": "세로형 인형뽑기 게임을 HTML 하나로 만들어 줘"},
    ],
)
print(resp.choices[0].message.content)
```

모델 이름과 엔드포인트는 xAI 문서에서 최신 값을 확인하세요.

## 잘 쓰는 요령

- 그록에게 "디자인 시스템 점검표대로 확인해 줘"라고 하면 `checklist.md` 기준으로 결과를 다시 봅니다.
- 색을 바꾸고 싶으면 개별 색이 아니라 "캐비닛 테마를 하늘색으로"처럼 토큰 단위로 요청합니다.
- 그록이 새 색이나 시간을 지어내면 "토큰에 없는 값은 쓰지 말고, 필요하면 토큰에 먼저 추가해 줘"라고 바로잡습니다.
