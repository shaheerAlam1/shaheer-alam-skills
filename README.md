# Skills Catalog

Reusable personal AI skills for coding workflows.

This repository is designed to be:
- easy to clone and use in other projects
- easy to contribute to as open source
- simple to extend with focused, composable skills

## Catalog

- `skills/consise`: ultra-brief response formatting behavior
- `skills/ai-dev-concepts-playbook`: concise feature/code explanation framework

## Repository Structure

```text
skills-catalog/
├── skills/
│   ├── consise/
│   │   └── SKILL.md
│   └── ai-dev-concepts-playbook/
│       └── SKILL.md
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── pull_request_template.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
└── LICENSE
```

## Install / Use

1. Clone this repository.
2. Copy a skill folder into your preferred skills location (project or user scope).
3. Keep folder name and frontmatter `name` aligned and kebab-case.

## Authoring Rules for This Repo

- One skill per folder.
- Each skill must include `SKILL.md` with YAML frontmatter:
  - `name`
  - `description` (must include when to use)
- Keep `SKILL.md` focused. Move large references to sibling docs as needed.
- Prefer explicit workflow steps and expected output format.

## Inspiration

- [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)

## Contributing

See `CONTRIBUTING.md`.

## Security

See `SECURITY.md`.

## License

MIT - see `LICENSE`.
