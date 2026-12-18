# AGENTS.md

Bengaluru Metro Intelligence Map: a React and Vite web map of Namma Metro, deployed to GitHub Pages at https://03shraddha.github.io/blr-metro/.

Read [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md) first. It holds the commands, the workflow and how the pieces fit. The docs hold the rest:

- [docs/data-pipeline.md](docs/data-pipeline.md): the Python scripts and the data files
- [docs/changelog.md](docs/changelog.md): changes by date

## Rules

- Run `npm run lint` and `npm run build` before you hand work back.
- Keep the default branch name `master`: the deploy workflow runs on pushes to it.
- Keep `base: '/blr-metro/'` in `vite.config.js` in step with the repository name.
- The map reads its data from `public/data/`. Regenerate those files with the scripts in `scripts/`, never by hand.
- Match stations by the code in the station codes table, never by name. Several stations were renamed.
- The population grid is synthetic. Say so when you change or describe it.
- Do not add analytics or a key. The page calls only the map tile host and its own data files.
