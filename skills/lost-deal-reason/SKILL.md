---
name: lost-deal-reason
description: "Copies the loss reason from the loss note. Use when writing a lost-deal note, a win-loss line, or a CRM loss reason."
license: MIT
---

# Lost deal reason

The reason is copied from the loss note.

This is for People recording why a deal died. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the loss note. Copy the reason they gave.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "note": "They chose a vendor that already sits in their stack.",
  "lines": [
    "They chose a vendor that already sits in their stack"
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

Show the reason.

Ask: Ship it, or change it?
