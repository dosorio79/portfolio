# AGENTS.md

This repository is a personal portfolio built with Astro and deployed to GitHub Pages from `main`. Keep it static, content-first, and easy to maintain.

## Site and content

- Use Astro pages, components, and layouts. Keep rendering at build time and add browser JavaScript only when the task explicitly requires it.
- Prioritize readable typography, simple navigation, and restrained styling. Reuse shared components and styles before adding dependencies or changing the design.
- Add projects and publications as Markdown under `src/content/projects/` and `src/content/publications/`. Match the schemas in `src/content.config.ts` and preserve existing copy unless the task calls for editing it.
- Preserve published URLs when editing content. Use the existing path helpers in `src/utils/paths.ts` for internal links and assets that need the GitHub Pages base path.

## Branches, commits, and pushes

- Check the current branch, working tree, and relevant remote refs before making changes. Preserve existing work and stage only files or hunks that belong to the current task.
- Use `dev` as the integration branch. Start feature work from up-to-date `dev` on a focused branch. Target `dev` with feature PRs and promote `dev` to `main` through a release PR.
- Commit often, at logical checkpoints. Each commit should represent one reviewable change and include any tests, documentation, or lockfile changes it needs. Keep unrelated fixes, repository rules, and setup changes in separate commits.
- Use short, descriptive commit subjects. Review the staged diff and run relevant checks before committing.
- Push each feature branch after its changes have been verified. Push related commits together and keep unrelated local work out of the branch. Honor any request to keep work local.
- In PRs, summarize the problem, the change, and the checks run. Include screenshots for visible changes and call out any verification gaps. Ask before merging, deploying, force-pushing, or rewriting shared history unless the user has already authorized the action.

## Verification

- Use the Node version in `.nvmrc` and install from the committed lockfile with `npm ci`.
- For site changes, run the same checks as CI from the repository root.

  ```sh
  npm run check
  npm run build
  npm run check:links
  ```

- For dependency or security updates, also run `npm audit`. Keep `package.json` and `package-lock.json` in sync, and verify that the build still works on the pinned Node version.
- For documentation-only changes, review the rendered structure and run `git diff --check`. Report any check that could not be run.
