# Ink Registry

Official package registry for [Polpo](https://github.com/lumea-labs/polpo) — the open-source AI agent orchestration framework.

## Install

```bash
polpo ink add lumea-labs/ink-registry
```

This discovers and installs all packages from this repo. You can also install selectively — the CLI will prompt you to choose.

## What's included

### Playbooks

| Name | Description |
|------|-------------|
| `rest-api-scaffold` | REST API with Express, JWT auth, Prisma ORM, and tests |
| `fullstack-app` | Full-stack app with Next.js, tRPC, and PostgreSQL |
| `landing-page` | Conversion-optimized landing page with React and Tailwind |

### Agents

| Name | Role |
|------|------|
| `senior-backend-dev` | Backend developer — Node.js, Python, APIs, databases |
| `react-specialist` | Frontend specialist — React, Next.js, accessibility |
| `devops-engineer` | DevOps — Docker, CI/CD, cloud deployment |

### Companies

| Name | Description |
|------|-------------|
| `saas-starter` | 3-agent engineering team (backend, frontend, devops) |
| `content-agency` | 4-agent content team (researcher, writer, editor, SEO) |

## File conventions

Polpo discovers packages by file structure — no manifest needed:

```
playbooks/<name>/playbook.json   → PlaybookDefinition
agents/<name>.json               → AgentConfig
companies/<name>/polpo.json      → PolpoFileConfig
```

## Create your own

Any GitHub repo with the right file structure works as an Ink package. No publish step, no account needed.

```bash
# Anyone can install from any repo
polpo ink add your-username/your-repo
```

See the [Ink docs](https://docs.polpo.sh/features/ink) for details.

## License

MIT
