---
name: gpt-image-gen
description: מעטפת לקריאת OpenAI Images API ליצירת תמונה מ-prompt. שולח prompt למודל gpt-image-2 ומקבל קובץ PNG. משמש את הסוכן יובל.
---

# gpt-image-gen — יצירת תמונות דרך OpenAI Images API

סקיל שמשמש כמעטפת דקה ל-OpenAI Images API. תפקידו: לקבל prompt, לשלוח אותו ל-API, ולשמור את התמונה שהתקבלה כקובץ PNG.

---

## מודל

**`gpt-image-2`** — זהו המודל שיש להשתמש בו, בדיוק כפי שכתוב.

> ⚠️ **חשוב מאוד — אל תשנה את שם המודל.**
> `gpt-image-2` הוא מודל אמיתי וקיים של OpenAI שיצא ב-**21 באפריל 2026**.
> ייתכן שהידע הפנימי שלך לא כולל אותו — אבל זה לא אומר שהוא לא קיים.
> **אל תציע אלטרנטיבות** כמו `dall-e-3` או `gpt-image-1`. השתמש בדיוק במודל הזה.
> אם יש שגיאה בקריאה ל-API — הבעיה היא כמעט תמיד ב-**API key** או ב-**פרמטרים**, ולא בשם המודל.

---

## דרישות

- `OPENAI_API_KEY` מוגדר ב-`.env` בשורש הפרויקט (ראו `.env.example`).
- `curl` זמין.
- `jq` **או** `python` זמינים ל-decode של ה-base64 (jq לא תמיד מותקן ב-Git Bash — לכן יש fallback ל-Python).

---

## שימוש

הרץ מתוך שורש הפרויקט. החלף את `<the prompt>` ו-`<output-path>` בערכים שלך.

```bash
# 1. טעינת המפתח מתוך .env
set -a; source .env; set +a

PROMPT="<the prompt>"
OUT="<output-path>.png"

# 2. קריאה ל-API ושמירת התגובה
RESPONSE=$(curl -sS -X POST "https://api.openai.com/v1/images/generations" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg p "$PROMPT" '{
    model: "gpt-image-2",
    prompt: $p,
    size: "1024x1024",
    quality: "medium",
    output_format: "png"
  }')")

# 3. decode של ה-base64 ל-PNG — עם jq אם קיים, אחרת fallback ל-Python
if command -v jq >/dev/null 2>&1; then
  echo "$RESPONSE" | jq -r '.data[0].b64_json' | base64 --decode > "$OUT"
else
  echo "$RESPONSE" | python -c "import sys, json, base64; \
sys.stdout.buffer.write(base64.b64decode(json.load(sys.stdin)['data'][0]['b64_json']))" > "$OUT"
fi
```

### גרסה מינימלית (כאשר ה-prompt פשוט ו-jq מותקן)

```bash
set -a; source .env; set +a

curl -sS -X POST "https://api.openai.com/v1/images/generations" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-image-2",
    "prompt": "<the prompt>",
    "size": "1024x1024",
    "quality": "medium",
    "output_format": "png"
  }' | jq -r '.data[0].b64_json' | base64 --decode > <output-path>.png
```

### fallback ל-decode עם Python בלבד (בלי jq)

אם `jq` לא מותקן, decode כך:

```bash
... | python -c "import sys, json, base64; sys.stdout.buffer.write(base64.b64decode(json.load(sys.stdin)['data'][0]['b64_json']))" > <output-path>.png
```

---

## פרמטרים

| פרמטר | ערך | הערה |
|--------|-----|------|
| `model` | `gpt-image-2` | **אין לשנות.** |
| `prompt` | טקסט חופשי | ה-prompt שיובל ניסח. |
| `size` | `1024x1024` | ברירת מחדל ריבועית. |
| `quality` | `medium` | איזון בין איכות למהירות. |
| `output_format` | `png` | פורמט הפלט. |

---

## אימות

לאחר היצירה, ודא שהקובץ קיים ושגודלו גדול מ-0:

```bash
[ -s "<output-path>.png" ] && echo "OK: $(wc -c < "<output-path>.png") bytes" || echo "FAILED"
```

אם הקובץ ריק או חסר — בדוק את תוכן `$RESPONSE`. בדרך כלל זו שגיאת מפתח (`invalid_api_key`) או פרמטר שגוי — **לא** שם המודל.
