# punch-item-list

Buyers turning an inspection into a short list.

Every item is a phrase from the report.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/punch-item-list
```

Manual:

```bash
cp -r skills/punch-item-list ~/.claude/skills/punch-item-list
```

## Command

```bash
python skills/punch-item-list/scripts/check.py check skills/punch-item-list/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
