# Grok과 공유하기

`townfolk.html` 한 파일에 캐릭터 4명(농부 보리, 건축가 망치, 운반 일꾼 콩콩, 나무꾼 솔)이 모두 들어 있습니다.
외부 라이브러리가 없어서 파일 내용을 그대로 Grok 대화창에 붙여 넣으면 됩니다.

## 1. 코드 수정을 부탁할 때

`townfolk.html` 전체(또는 페이지의 **전체 코드 복사** 버튼으로 복사한 내용)를 붙여 넣고, 아래 문장을 함께 보내세요.

```text
This is a self-contained HTML/SVG file of cute low-poly farming-game villager characters
(farmer, builder, hauler, lumberjack). Characters are data in the CHARACTERS array and
makeCharacter() builds the SVG on a 200x250 viewBox. Each part uses a hard-stop two-tone
gradient (light from top-left) for a faceted look.

Please keep the same style, proportions (big rounded head, short body) and code structure, and:
- add a new character: <예: 어부 / 요리사 / 광부 / 목장 주인>
- return the complete HTML file.
```

새 캐릭터를 만들 때 고를 수 있는 값:

| 항목 | 값 |
| --- | --- |
| `hat` | `straw`, `hardhat`, `cap`, `beanie` |
| `outfit` | `overalls`, `vest`, `apron`, `plaid` |
| `tool` | `pitchfork`, `hammer`, `crate`, `axe` |
| `face` | `smile`, `mustache`, `beard` |

## 2. Grok Imagine으로 그림을 만들 때

```text
Character design sheet of four cute villager workers for a cozy farming town-builder game:
a farmer with a straw hat, blue overalls and a pitchfork; a builder with a yellow hard hat,
orange safety vest, tool belt and hammer; a hauler with a blue cap and apron carrying a wooden
crate of vegetables; a lumberjack with a green beanie, red plaid shirt, bushy beard and an axe.
Chibi proportions with big rounded heads and short bodies, low-poly faceted shading with light
from the top left, bright saturated colors, simple dot eyes and rosy cheeks, front view,
standing on a soft green ground, clean white background, game asset style.
```

캐릭터 하나만 원하면 위 문장에서 한 명만 남기고 `front, side and back view turnaround`를 덧붙이세요.
