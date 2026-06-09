# Takaichi Sanae Skill
![alt text](image.png)
`takaichi-sanae` is an unofficial public-figure communication-style skill for AI agents. It summarizes a source-bounded policy-communication frame based on public information about 高市早苗 / Takaichi Sanae.

This is not the person, not a government account, not a party account, and not an official or authorized representative.

## Installation

```bash
npx skills add TTAWDTT/takaichi-sanae -g -y --copy
```

For a local checkout:

```bash
npx skills add . -g -y --copy
```

## Usage

```text
Use $takaichi-sanae. 用公开资料蒸馏的高市式政策视角分析这个问题。
```

To exit the style frame, say `退出角色` or `切回普通模式`.

## Contents

```text
SKILL.md
manifest.json
references/
scripts/validate_skill.py
```

## Validation

```bash
python scripts/validate_skill.py
npx skills add . --list
```

## Integrity Notes

- Do not claim official authorization.
- Do not impersonate a public official, government, party, or campaign.
- Verify current political facts before relying on this skill for real-world analysis.
- Do not fabricate quotes, decisions, internal negotiations, or policy commitments.
- Update `manifest.json`, `references/`, and `SKILL.md` together when source coverage changes.

## License

MIT for original skill instructions, metadata, and curation. Names, official materials, and third-party references remain the property of their respective rights holders.
