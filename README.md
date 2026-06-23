# TypeScript Scaffold

A production-ready TypeScript project scaffold with Biome, Husky, commitlint, and lint-staged.

## Stack

| Tool | Purpose |
| --- | --- |
| **Bun** | Runtime & package manager |
| **TypeScript** | Type-safe JavaScript (strict mode) |
| **Biome** | Formatter + linter (replaces ESLint + Prettier) |
| **Husky** | Git hooks |
| **lint-staged** | Run linters on staged files |
| **commitlint** | Conventional Commits with mandatory emoji |

## Quick Start

```bash
bun install
bun run dev
```

## Scripts

| Command | Description |
| --- | --- |
| `bun run dev` | Run with watch mode |
| `bun run build` | Build for production |
| `bun run typecheck` | Type check without emitting |
| `bun run lint` | Lint & auto-fix |
| `bun run lint:check` | Check without fixing |

## Commit Convention

All commits must follow [Conventional Commits](https://www.conventionalcommits.org/) with a mandatory emoji prefix:

```
✨ feat: add new feature
🐛 fix: resolve bug
📚 docs: update readme
🔨 refactor: simplify logic
```

| Type | Emoji |
| --- | --- |
| feat | ✨ |
| fix | 🐛 |
| docs | 📚 |
| style | 🎨 |
| refactor | 🔨 |
| perf | 📈 |
| test | 🧪 |
| build | 📦 |
| ci | 👷 |
| chore | 🔧 |
| revert | ⏪ |

## License

MIT
