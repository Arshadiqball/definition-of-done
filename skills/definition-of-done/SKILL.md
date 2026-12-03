---
name: definition-of-done
description: "The test, the note, and the review are done. Use when closing a ticket, a story, or a chore."
license: MIT
---

# Definition of done

Every required check is marked done.

This is for People saying a ticket is done. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Mark each required check done only after you did it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "checks": [
    {
      "id": "test",
      "done": true
    },
    {
      "id": "note",
      "done": true
    },
    {
      "id": "review",
      "done": true
    }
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

Show the checks. Do not deploy from this note.

Ask: Ship it, or change it?
