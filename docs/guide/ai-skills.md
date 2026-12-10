# AI & Skills

If you use AI coding agents, `vue-virtual-scroller` ships a package skill that discovery tools can pick up from the installed npm package.

## One-off usage with `npx skills sync`

After installing `vue-virtual-scroller` in your project:

```bash
pnpm add vue-virtual-scroller
npx skills sync -y
```

This is the quickest way to expose the bundled skill to supported agents.

## Repeatable setup

If you want the skill links to stay up to date after installs, add [`skills`](https://github.com/vercel-labs/skills) to your project:

```bash
npm i -D skills
```

Add a `prepare` script in your project:

```json
{
  "scripts": {
    "prepare": "skills sync -y"
  }
}
```

## Useful options

- `-a, --agent <agents...>` selects which agent directories to link into
- `-r, --recursive` also reads the dependencies of workspace packages in a monorepo
- `--dry-run` previews the plan without installing or removing skills
- `--copy` copies the skill files instead of linking them
- `-y, --yes` skips confirmation prompts

You can learn more about `skills sync` [in its documentation](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-sync).

## Migrating from `skills-npm`

`skills-npm` is deprecated and has been merged into the `skills` CLI as `skills sync`. If your project still uses it, run `npx skills-npm migrate` to switch your `package.json` scripts and dependency over, or replace `skills-npm` with `skills sync -y` by hand. `skills sync` does not read `skills-npm.config.ts`, so move any options from that file to flags in your `prepare` script.

## Notes

- Run `skills sync` from the consumer project root, not from this package repository.
- `skills sync` records the skills it manages in `skills-lock.json` and, by default, adds the linked skill paths to `.gitignore`. Pass `--no-gitignore` to leave `.gitignore` untouched.
- The published `vue-virtual-scroller` package includes its `skills/` directory so discovery tools can find the bundled skill.
