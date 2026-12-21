# my-site-design

Claude Code에서 웹사이트를 새로 만들거나 기존 사이트의 디자인을 고칠 때 쓰는 단계별 스킬입니다.
질문 → 방향(시안) → 제작 → 움직임 → 다듬기 → 화면 점검 순서로 진행하고, 단계마다 멈춰서 확인을 받습니다.

## 특징

- **다른 스킬을 넣어 두지 않습니다.** 1단계에서 사이트 종류와 바꿀 정도가 정해지면, 그 작업에 필요한 디자인 스킬만 원래 저장소에서 설치합니다. 설치하기 전에 목록을 보여 주고 확인을 받습니다.
- **디자인 방향은 [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)로 먼저 잡습니다.** 모든 모드에서 필수로 설치하며, 업종, 분위기, 피할 것, 접근성 기준, 색·글꼴 후보를 정리한 뒤 중심 스킬이 시안을 만듭니다. "다듬기만"과 "점검만"에서는 지금 색과 글꼴을 비교하는 기준으로만 씁니다.
- 새 사이트에서 정해 둔 기술이 없으면 **Next.js + TypeScript + Tailwind CSS + shadcn/ui**를 화면 쪽으로, **Next.js 안의 백엔드 + PostgreSQL(Drizzle/Prisma) 또는 Supabase + Auth.js**를 백엔드 쪽으로 추천합니다. 함께 쓰는 스킬 대부분이 이 조합에 맞춰져 있어서입니다. 원하는 기술을 적으면 그것이 먼저이고, 서버가 PHP처럼 다른 기술만 되면 그 기술로 만들고 스킬 예제를 옮겨 씁니다.
- 중심 스킬은 사이트 종류에 따라 하나만 고릅니다. hallmark나 Taste를 쓰면 시안 4개(추천 색·글꼴 2개, 자유 2개), 나머지는 2~3개를 만듭니다.

| 사이트 종류 | 중심 스킬 |
|---|---|
| 소개, 홍보, 랜딩 | [hallmark](https://github.com/Nutlope/hallmark) 또는 [Taste](https://github.com/leonxlnx/taste-skill) |
| 블로그, 포트폴리오, 일반 | [frontend-design](https://github.com/anthropics/skills) |
| 관리자, 대시보드, 업무 도구 | [frontend-design-direction](https://github.com/affaan-m/ECC) |

- 함께 쓰는 스킬: [Emil Kowalski skills](https://github.com/emilkowalski/skills)(움직임, 세부 다듬기), [Impeccable](https://github.com/pbakaus/impeccable)(글꼴·색·여백, 디자인 점검), [web-design-guidelines](https://github.com/vercel-labs/agent-skills), ECC `frontend-a11y`(접근성)

## 설치

```bash
npx skills add H2C-9/my-site-design --skill my-site-design -g -a claude-code
```

또는 `my-site-design` 폴더를 `~/.claude/skills/`에 복사하세요.

필요한 것: Node.js 22 이상, Python 3(ui-ux-pro-max 검색용). 화면 확인에 Playwright를 쓰며, 없으면 스킬이 설치할지 묻습니다.

## 사용

```
/my-site-design 새 사이트
/my-site-design 기존 사이트
/my-site-design 점검만
```

## 주의

- 운영 서버에는 접속하거나 올리지 않습니다. 내 PC의 작업 폴더에서만 고칩니다.
- 보안, 속도, 서버 점검은 하지 않습니다.
- 함께 쓰는 스킬은 각 저장소의 라이선스를 따릅니다.
