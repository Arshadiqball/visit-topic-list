# visit-topic-list

Families choosing what to discuss from a care plan.

Every topic is on the care plan. No diagnosis.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/visit-topic-list
```

Manual:

```bash
cp -r skills/visit-topic-list ~/.claude/skills/visit-topic-list
```

## Command

```bash
python skills/visit-topic-list/scripts/check.py check skills/visit-topic-list/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
