# definition-of-done

People saying a ticket is done.

Every required check is marked done.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/definition-of-done
```

Manual:

```bash
cp -r skills/definition-of-done ~/.claude/skills/definition-of-done
```

## Command

```bash
python skills/definition-of-done/scripts/check.py check skills/definition-of-done/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
