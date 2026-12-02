# pg-conflict-choice

People handling a conflict the design already chose.

The action is one of the design choices.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pg-conflict-choice
```

Manual:

```bash
cp -r skills/pg-conflict-choice ~/.claude/skills/pg-conflict-choice
```

## Command

```bash
python skills/pg-conflict-choice/scripts/check.py check skills/pg-conflict-choice/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
