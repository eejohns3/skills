# Agent Skills

Agent Skills are folders of instructions, scripts, and resources that AI agents can discover and use to perform specific tasks. Write once, use everywhere.

Codex uses skills to help package capabilities that teams and individuals can use to complete specific tasks in a repeatable way. This repository catalogs skills for use and distribution with Codex.

## What is a Skill?

A skill is a self-contained package that teaches an AI agent how to perform a specific task. Each skill contains a `SKILL.md` file with instructions and metadata, along with optional supporting resources like scripts, reference documentation, and assets. When an agent encounters a task that matches a skill's description, it can use the skill's instructions and resources to complete the task effectively.

Skills follow the open [Agent Skills standard](https://agentskills.io), making them portable across different AI agent platforms and tools.

## Repository Structure

This repository organizes skills into three categories:

**System Skills** ([`skills/.system/`](skills/.system/)) contain core functionality that is automatically installed with Codex. These include the `skill-installer` for adding new skills and the `skill-creator` for building custom skills.

**Curated Skills** ([`skills/.curated/`](skills/.curated/)) are production-ready skills that have been reviewed and tested. These cover a wide range of use cases including CI/CD debugging (`gh-fix-ci`), design implementation (`figma`, `figma-implement-design`), deployment (`vercel-deploy`, `netlify-deploy`, `cloudflare-deploy`, `render-deploy`), documentation (`doc`, `pdf`), media generation (`imagegen`, `sora`, `speech`, `transcribe`), project management integrations (`linear`, `notion-*`), security analysis (`security-best-practices`, `security-threat-model`, `security-ownership-map`), testing (`playwright`), and more.

**Experimental Skills** ([`skills/.experimental/`](skills/.experimental/)) contain skills that are in development or testing. These may change frequently and are not guaranteed to be stable.

## Skill Anatomy

Each skill directory typically contains:

- `SKILL.md` - The main instruction file with YAML frontmatter (name, description, metadata) followed by detailed usage instructions
- `LICENSE.txt` - The license for the skill
- `agents/` - Agent-specific configurations (optional)
- `scripts/` - Helper scripts that the skill can invoke (optional)
- `assets/` - Images, templates, or other static resources (optional)
- `references/` - Additional documentation or reference materials (optional)

## Installing a Skill

Skills in [`.system`](skills/.system/) are automatically installed in the latest version of Codex.

To install [curated](skills/.curated/) or [experimental](skills/.experimental/) skills, use the `$skill-installer` inside Codex.

Curated skills can be installed by name (defaults to `skills/.curated`):

```
$skill-installer gh-address-comments
```

For experimental skills, specify the skill folder. For example:

```
$skill-installer install the create-plan skill from the .experimental folder
```

Or provide the GitHub directory URL:

```
$skill-installer install https://github.com/openai/skills/tree/main/skills/.experimental/create-plan
```

After installing a skill, restart Codex to pick up new skills.

## Creating Custom Skills

You can create your own skills using the `$skill-creator` system skill. Custom skills follow the same structure as the skills in this repository and can be shared with your team or the community.

For detailed guidance on creating skills, see [Create custom skills in Codex](https://developers.openai.com/codex/skills/create-skill).

## Learn More

- [Using skills in Codex](https://developers.openai.com/codex/skills)
- [Create custom skills in Codex](https://developers.openai.com/codex/skills/create-skill)
- [Agent Skills open standard](https://agentskills.io)

## Contributing

We welcome contributions to the skills repository. Please see [contributing.md](contributing.md) for guidelines on community values and how to report security concerns.

## License

The license of an individual skill can be found directly inside the skill's directory in the `LICENSE.txt` file.
