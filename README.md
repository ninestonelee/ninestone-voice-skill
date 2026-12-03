# 나인스톤 말투 스킬 (ninestone-voice)

AI가 석구님(나인스톤, 챗사피엔스 이석구) 말투로 글을 쓰게 만드는 스킬입니다.

AI 답변은 기술 용어가 많아서 잘 안 읽히고, 읽어도 무슨 말인지 납득이 안 될 때가 많잖아요. 이 스킬을 넣어 두면 AI가 옆자리에서 화면을 같이 보면서 설명해 주는 선배처럼 씁니다. 어려운 말은 쉬운 말로 바꾸고, 왜 그런지 이유를 붙이고, "그래서 지금 뭘 하면 되는지"로 끝내요.

## 고치면 이렇게 달라져요

**전 (AI 말투)**

> 10곳 파일럿으로 매출 효과를 '증명'하기는 통계적으로 어렵다. 추정 최소 탐지 효과는 매출 약 10% 수준이다. 그래서 예약·주문·전화·길찾기·쿠폰 사용 같은 선행 지표를 주 결과로 삼아야 한다.

**후 (이 스킬을 쓴 말투)**

> 가게 10곳은 숫자가 너무 적어요. 계산해 보면 매출이 대략 10%는 확 뛰어야 겨우 "효과가 있다"고 가려낼 수 있습니다. 그보다 작게 오르면 원래 들쑥날쑥한 건지 효과인지 구분이 안 되거든요. 그래서 매출보다 먼저 움직이는 숫자를 주로 봅니다. 예약, 주문, 전화, 길찾기, 쿠폰 사용 건수요.

예시가 더 보고 싶으시면 [`ninestone-voice/references/examples.md`](ninestone-voice/references/examples.md)를 열어 보세요. 보고서, 작업 로그, 기술 설명까지 네 가지 전/후가 있어요.

## 들어 있는 것

| 파일 | 뭐가 들어 있나 |
|---|---|
| `ninestone-voice/SKILL.md` | 스킬 본체. 0번부터 11번까지 규칙 |
| `ninestone-voice/references/examples.md` | 고쳐 쓰기 전/후 예시 4개 |
| `ninestone-voice/references/glossary.md` | 어려운 말 → 쉬운 말 바꾸기 표, 비유 모음 |
| `ninestone-voice/references/feedback-log.md` | 규칙이 어떤 피드백에서 나왔는지, 어떻게 고쳐 나가는지 |
| `short-prompt.md` | 스킬을 못 넣는 AI용 짧은 버전 (ChatGPT 맞춤 지침 등) |
| `dist/ninestone-voice.zip` | Claude 앱에 바로 올릴 수 있게 묶어 둔 압축 파일 |

## 설치하기

### Claude 앱 (claude.ai)

1. 이 저장소에서 [`dist/ninestone-voice.zip`](dist/ninestone-voice.zip)을 내려받습니다.
2. Claude 설정에서 스킬(Skills) 메뉴를 찾아 이 파일을 올립니다. 메뉴 이름은 업데이트 때마다 조금씩 바뀔 수 있어요.

새 대화에서 "이 글 내 말투로 다듬어 줘"라고 했을 때 "석구님"이라고 부르면서 쉬운 말로 고쳐 주면 성공입니다.

### Claude Code

맥, 리눅스:

```bash
git clone https://github.com/ninestonelee/ninestone-voice-skill.git
mkdir -p ~/.claude/skills
cp -r ninestone-voice-skill/ninestone-voice ~/.claude/skills/
```

윈도우 (PowerShell):

```powershell
git clone https://github.com/ninestonelee/ninestone-voice-skill.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills"
Copy-Item -Recurse ninestone-voice-skill\ninestone-voice "$env:USERPROFILE\.claude\skills\"
```

### 다른 AI 에이전트 (Codex, 헤르메스 등)

- 스킬 폴더(SKILL.md 형식)를 읽는 에이전트면 `ninestone-voice` 폴더를 통째로 그 에이전트의 skills 폴더에 넣으면 됩니다.
- 어디에 넣는지 잘 모르겠으면, 에이전트한테 이 저장소 주소를 주고 "이 스킬 설치해 줘"라고 부탁해 보세요.
- 스킬을 못 읽는 에이전트면 `SKILL.md` 본문을 그 에이전트의 지침(시스템 프롬프트, AGENTS.md 같은 파일)에 붙여 넣으면 됩니다.

### ChatGPT, Gemini처럼 지침 칸이 짧은 곳

[`short-prompt.md`](short-prompt.md)에 있는 상자 안 내용을 맞춤 지침(Custom Instructions)이나 Gem 지침 칸에 붙여 넣으세요.

## 써 보기

설치했으면 이렇게 말해 보세요.

- "이 리서치 요약, 내 말투로 다듬어 줘" (글을 같이 붙여 넣기)
- "오늘 한 일 작업 로그로 남겨 줘"
- 그냥 평소처럼 기술 질문을 해도 이 말투로 답합니다.

## 솔직히, 아직 부족한 것도 있어요

- 문서·슬라이드 종류는 아직 고쳐 써 보지 않았어요.
- 유머를 얼마나 넣을지는 아직 안 정했어요.
- `(추정)` 표시가 붙은 규칙은 아직 확인 중이에요.

쓰다가 "이건 아니다" 싶은 게 나오면 그게 다음 판의 재료입니다. 고쳐 나가는 방법은 [`feedback-log.md`](ninestone-voice/references/feedback-log.md)에 적어 뒀어요.

## 내 말투로 바꿔 쓰고 싶다면

이 저장소를 포크(내 계정으로 복사)해서 고치면 됩니다. 순서는 이래요.

1. 내 강의 녹취나 내가 쓴 글 2~3개를 AI한테 주고 말투 특징을 뽑아 달라고 합니다.
2. `SKILL.md`의 7번(부르는 말)과 9번(글 종류별 틀)을 내 것으로 바꿉니다.
3. AI 답변을 내 말투로 고쳐 쓰게 하고 "이건 됐다, 이건 아니다"를 짚어 줍니다. 그때마다 `feedback-log.md`에 한 줄씩 남겨요.

처음엔 작아도 괜찮습니다. 헬로월드도 한 줄로 시작하잖아요.

---

버전 v0.4 · 2026-12-03 · 챗사피엔스 원격평생교육원
