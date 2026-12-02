# advisor — skill بتوفّر الـ tokens

الفكرة: الشغل اليومي يمشي على model أرخص، والـ model الغالي (Fable في Claude، أو GPT-6 Astra في Codex)
يتنادى بس في الـ complex tasks: قرارات الـ architecture، bug بيرجع كل شوية، refactor كبير، أو مراجعة قبل الـ ship.
الـ model الغالي بيخطّط، والأرخص بينفّذ.

## Claude Code
1. انسخ الفولدر `claude-code/advisor` لـ `~/.claude/skills/advisor/`
2. شغّل:
   ```
   /model sonnet
   /advisor fable
   ```
   (الـ Fable محتاج يكون متاح في الـ plan بتاعتك؛ لو مش متاح استخدم `/advisor opus`)

## Codex
1. انسخ الفولدر `codex/advisor` لـ `~/.codex/skills/advisor/`
2. اعمل restart لـ Codex
3. استخدمه بـ `$advisor` أو سيبه يختاره لوحده

— @ahmedm.shalash
