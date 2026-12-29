# Change risk

How risky a change to `bmorri13/github_nextjs_portfolio` is, and so how much of a person's attention it gets. Written for dependency updates first. A triage agent reads this file; the owner owns it.

The site is a static export: a merge to `main` builds it and publishes it to GitHub Pages, and no dependency runs on a server afterwards. The agent merges what a low rule marks `merge`, once every check in its own code passes. A person merges everything else.

## Tiers

| Risk | What it looks like here | Agent does | Person does |
|---|---|---|---|
| Low | npm patches and minors, most of them build tools that never reach the visitor (#52, #54, #55) and Next.js patches (#51), and majors of the packages only the linter uses (#53). The `Build check` workflow builds the site on the pull request, and the deploy builds it again before it publishes. | Checks the change against the release notes and this file, merges it, checks the deploy, and opens a revert if that failed | Nothing, unless the agent finds a reason to ask. Merges the revert if there is one |
| Medium | Minors of the packages that draw the page: Next.js, React and Tailwind. The build can pass and the page still look different. | Reads the release notes, checks this repository's settings against the new version, and comments what to watch after the merge | Reviews, looks at the page, then merges |
| High | Any other major, and anything that changes a workflow: the deploy holds the permission to publish the site. | Writes up what breaks and the steps to roll it out by hand. Never recommends merging unread | Reviews, merges and does the rollout |

## Rules

A change gets the highest tier of every rule that matches it. A change no rule matches is **medium**. The agent may raise a tier when it finds a reason to, never lower one. `Path` is a glob over the files the change touches, `Package` a glob over the package name, `Update` is `*` or a list of `digest`, `patch`, `minor`, `major`, `lock`. `Agent` is `comment`, `merge` or `rollback`: `merge` lets the agent merge what a low rule matches, `rollback` lets it merge the revert as well when the update then fails its checks.

| Tier | Path | Package | Update | Why | Agent | Only while | After merge |
|---|---|---|---|---|---|---|---|
| high | `.github/workflows/**` | `*` | * | The deploy workflow holds the permission to publish the site, and nothing runs a changed deploy before the merge. | comment | | |
| high | `package.json, package-lock.json` | `*, !minimatch, !brace-expansion, !balanced-match, !typescript-eslint, !@typescript-eslint/*, !eslint-plugin-*` | major | A major can need changes to the code or the configuration, and Tailwind is held at 3 on purpose. The packages left out have their own rule below. ESLint itself is not left out: its majors change the configuration. | comment | | |
| medium | `package.json, package-lock.json` | `next, react, react-dom, tailwindcss` | minor | These draw the page. The build check shows that it builds, not that it looks the same. | comment | | |
| low | `package.json, package-lock.json` | `*` | patch, minor | The `Build check` workflow installs, lints and builds the site on the branch and checks the exported page. The deploy builds it again and publishes nothing when that fails, and a revert publishes the previous versions. | merge | | `Deploy Next.js site to Pages` / `deploy` |
| low | `package.json, package-lock.json` | `minimatch, brace-expansion, balanced-match, typescript-eslint, @typescript-eslint/*, eslint-plugin-*` | major | Only the linter uses these, as long as `package-lock.json` has nothing but ESLint and `eslint-config-next` depending on them. They are not in the built site, and the `Build check` workflow runs the linter with the new version. | merge | | `Deploy Next.js site to Pages` / `deploy` |

## Checks

What can show that an update to each component is safe: what runs before the merge, what to look at after it to say the component came back, and how to back out. A gap is the reason a component cannot yet earn a lower tier. Corrected by hand: discovery does not recognise a GitHub Pages deploy, so `refresh` would overwrite the last three columns.

| Component | Before merge | After merge | Back out | Gaps |
|---|---|---|---|---|
| `.` | Workflow: Build check | The `Deploy Next.js site to Pages` workflow passes on the merge commit<br>Answers: `www.bryanmorrison.tech` | Revert the merge: the deploy publishes the previous version | nothing compares how the page looks |
| `.github/workflows` | None | The `Deploy Next.js site to Pages` workflow passes on the merge commit | Revert the merge | nothing runs on a pull request: a changed deploy first runs after the merge |
