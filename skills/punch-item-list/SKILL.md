---
name: punch-item-list
description: "Checks a punch list against the inspection report. Use when writing a repair request after a home inspection."
license: MIT
---

# Inspection punch list

Every item is a phrase from the report.

This is for Buyers turning an inspection into a short list. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the allowed list from the source document, then the items you want to keep.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "allowed": [
    "loose outlet",
    "drip under sink",
    "cracked tile",
    "sticky door"
  ],
  "picked": [
    "loose outlet",
    "drip under sink",
    "cracked tile"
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
