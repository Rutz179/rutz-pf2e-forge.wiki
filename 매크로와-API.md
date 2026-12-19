# 매크로와 API

월드가 준비되면 `game.rutzForge`를 씁니다.

| 호출 | |
|---|---|
| `durability(actor, itemId)` | 그 캐릭터(와 물건)로 내구도 창을 엽니다. 둘 다 비워도 됩니다. |
| `staffMaker(item)` | GM: 스태프 제작기를 엽니다. 비어 있거나, 스태프(아이템 또는 uuid)를 불러옵니다. |
| `workbench(actor, mode)` | 제작대를 엽니다. `mode`: `"craft"`, `"smith"`, `"runes"`. |
| `upkeep()` | 플레이어 캐릭터들로 정비 창을 엽니다. |
| `projects(actor)` | 캐릭터의 제작 프로젝트. |
| `start(actor, item, qty)` | 아이템의 프로젝트를 시작합니다. |
| `check(actor, projectId)` | 프로젝트의 제작 판정을 굴립니다. |
| `work(actor, projectId, days)` | 프로젝트 하나에 작업 날을 더합니다. |
| `workAll(actor, days)` | 캐릭터의 첫 진행 중 프로젝트에 작업 날을 더합니다. 진행 중인 프로젝트 수를 돌려줍니다. |
| `finish(actor, projectId)` | 나머지를 내고 완성합니다. |
| `abandon(actor, projectId)` | 포기합니다. |
| `clockMode()` | 지금 작업 날을 세는 방식: `"plan"`, `"time"`, `"manual"`. |
| `repairsGone()` | 부서진 장비도 수리할 수 있으면(하우스 룰 설정) `true`. |

모듈 API, `game.modules.get("rutz-pf2e-forge").api`:
- `openStaffMaker(item)` — 같은 스태프 제작기 열기
- `openCraft(actor)` — 제작대의 제작 탭(Rutz's PF2e Days가 제작을 선언할 때 씀)

훅: `rutzForgeReady`(API) — 준비되었을 때.

예 — 고른 토큰의 내구도 창:
```js
const actor = canvas.tokens.controlled[0]?.actor;
game.rutzForge.durability(actor);
```

예 — 고른 토큰의 캐릭터에게 작업 하루:
```js
const actor = canvas.tokens.controlled[0]?.actor;
if (actor) await game.rutzForge.workAll(actor, 1);
```
