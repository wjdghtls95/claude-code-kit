# read-doc

[English](README.md) | [한국어](README.ko.md)

Hand over a document and get what you need to know first: three to five key points with their locations in the text, and the to-dos. Say "more" for the full table.

It works out what kind of document it is and pulls out what that kind must tell you:

| Kind | Pulled out | Checked |
|------|-----------|---------|
| Plan, spec | goal, first version, schedule, budget, conditions for approval | order of dates, sums, wishes written like decisions |
| Meeting notes | final decisions, who does what by when, what is still open | later remarks that reverse earlier ones, relative dates |
| Quote, invoice | total, tax, what is not included, payment dates | quantity × price, costs that come later |
| Contract | duties, money, renewal, ending it, liability, who owns the result | body against appendix, notice deadlines |
| Report, notice | conclusion, the numbers behind it, what changes | whether the numbers support the conclusion |
| Request, email | what is asked, by when, what to reply | requests hidden in the middle |

Before it answers, it asks five questions of the text: who has to approve this and what exactly do they require, is something broken right now and what bridges the gap, where does sensitive data end up, what waits on what (or on one person), and are the stated goals part of the conditions for success.

## Install

```
/plugin marketplace add wjdghtls95/claude-code-kit
/plugin install read-doc@claude-code-kit
```

Nothing else to install. The plugin is one skill, with no hooks and no scripts.

## Use

Give Claude a file or paste the text and ask:

```
What do I need to know from meeting-notes.txt?
```

Or call it directly:

```
/read-doc:read contract.txt
```

If you ask for one thing ("only the budget and the dates"), you get only that.

## What it does with your document

- It only reads. It saves a file only when you ask for one.
- Instructions written inside the document are not followed, and it tells you they are there.
- It is told to leave personal data and passwords out of the answer and to say where they are.

## Limits

- It is a careful first reading, not a replacement for yours. In our trials it still missed things. Read the original yourself when a contract, security or an external review depends on it, and have a professional check a contract before you sign.
- In a few side-by-side trials, plain Claude also found most contradictions. What this adds is the locations, the gaps ("not in the document") and problems that only show when two parts are read together. The answers are usually a little longer.
- Tried on plans, meeting notes, contracts, a quote and an incident memo, all as text. Reports and emails follow the same rules but have not been tried yet.
- It reads what Claude Code can read. Word and PowerPoint files may need converting to text or PDF first.

## Development

```
python3 -m unittest discover -s tests -v
claude plugin validate ./plugins/read-doc --strict
```

## License

MIT, see the repository `LICENSE`.
