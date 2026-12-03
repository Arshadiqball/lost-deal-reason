# lost-deal-reason

People recording why a deal died.

The reason is copied from the loss note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/lost-deal-reason
```

Manual:

```bash
cp -r skills/lost-deal-reason ~/.claude/skills/lost-deal-reason
```

## Command

```bash
python skills/lost-deal-reason/scripts/check.py check skills/lost-deal-reason/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
