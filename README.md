# dynamo-index-allow

People querying an index that exists.

Every index is on the table.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/dynamo-index-allow
```

Manual:

```bash
cp -r skills/dynamo-index-allow ~/.claude/skills/dynamo-index-allow
```

## Command

```bash
python skills/dynamo-index-allow/scripts/check.py check skills/dynamo-index-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
