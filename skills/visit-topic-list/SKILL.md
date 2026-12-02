---
name: visit-topic-list
description: "Checks a visit agenda against the care plan. Use when preparing questions for a caregiver visit."
license: MIT
---

# Visit topics

Every topic is on the care plan. No diagnosis.

This is for Families choosing what to discuss from a care plan. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the allowed list from the source document, then the items you want to keep.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "allowed": [
    "meals",
    "walks",
    "mail",
    "appointment ride"
  ],
  "picked": [
    "meals",
    "walks",
    "mail"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the kept items. Anything not on the source list stays off.

Ask: Ship it, or change it?
