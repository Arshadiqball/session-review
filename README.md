# session-review

People reviewing which fields a session record stores.

Every field is on the session schema.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/session-review
```

Manual:

```bash
cp -r skills/session-review ~/.claude/skills/session-review
```

## Command

```bash
python skills/session-review/scripts/check.py check skills/session-review/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
