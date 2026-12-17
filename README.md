# GitHub PR Stacks

A small browser extension that makes GitHub stacked pull requests easy to spot in PR lists.

On any `/pulls` list (for example **Authored by me**), pull requests that belong to a stack are:

- **Color-coded** per stack, with a thin colored rail and a light tint on each row. Colors come from GitHub's own palette, so they follow your light or dark theme.
- **Grouped** under a header with the stack number, how many of its PRs are in the list and the base branch. The stack number links to the stack view.
- **Collapsible**: click a stack header (or its chevron) to fold the stack away. Each stack remembers whether it is open or closed across reloads.

Two checkboxes sit above the list, and both choices are remembered:

- **Group stacks** turns grouping off. PRs then keep GitHub's original order and only get the rail and tint.
- **Stacks on top** moves every stack above the PRs that are not in a stack. It is shown only while grouping is on.

The extension adds nothing GitHub already shows: PR state and the `1/3` stack position stay in GitHub's own columns.

It also works on the **Closed** tab, so merged stacks are recognised too.

## Premade filters

The pull request sidebar, both on a repository's Pull requests page and on the github.com/pulls dashboard, gets extra items under **Authored by me**, styled like GitHub's own:

- **Open, not draft**: your open pull requests that are not drafts (`is:pr author:@me state:open archived:false draft:false`).

The item shows as selected while the search box holds exactly that query. A repository's **Pull requests** tab in the top bar opens this filter too; the **Pull requests** item in the sidebar still lists every open PR. To add another filter, add an entry to `FILTERS` in [`extension/content.js`](extension/content.js).

## Screenshots

Stacks grouped under a header, each with its own color (dark theme):

![Stacks grouped under colored headers](docs/screenshots/grouped-dark.png)

With **Group stacks** off, PRs keep GitHub's order and only get the colored rail and position badge:

![Group stacks turned off](docs/screenshots/ungrouped-dark.png)

The Closed tab, where merged stacks are recognised too:

![Closed tab with merged stacks](docs/screenshots/closed-tab.png)

_Screenshots were taken with v1.0.0 on a real PR list, with PR titles replaced by placeholder text. v1.1.0 drops the PR chain, position badge and **Open stack** button shown there, and adds collapsible headers and **Stacks on top**._

## Install

Works in Chrome, Edge, Brave, Arc, Helium and other Chromium browsers.

1. Download `github-pr-stacks-vX.Y.Z.zip` from the [latest release](https://github.com/balazstasi/github-pr-stacks/releases/latest) and unzip it.
2. Open `chrome://extensions` (or `helium://extensions`, `edge://extensions`, ...).
3. Turn on **Developer mode**.
4. Click **Load unpacked** and select the unzipped folder (the one containing `manifest.json`).
5. Reload your GitHub PR page.

Keep the unzipped folder somewhere permanent. The browser loads the extension from it.

To update, download the new release, replace the folder contents and click the reload icon on the extension card.

## How it works

GitHub already exposes stack data as JSON:

- `/{owner}/{repo}/stacks` lists a repository's stacks (`?state=completed` for merged ones).
- `/{owner}/{repo}/stack/{number}` returns the ordered member PRs of one stack.

The content script fetches these with your existing GitHub session, matches PRs in the list by number, and decorates the rows. Nothing is sent anywhere else, no tokens are used, and the only permission requested is `storage` (to remember the toggles and which stacks are collapsed). Results are cached for 60 seconds per repository.

These are GitHub's internal page endpoints, not a public API, so they may change. If the extension stops working after a GitHub UI update, please open an issue.

## Development

There is no build step. Edit the files in [`extension/`](extension) and reload the extension from `chrome://extensions`.

To build a release zip:

```sh
cd extension && zip -r ../github-pr-stacks-v$(grep -m1 '"version"' manifest.json | sed -E 's/.*"([0-9.]+)".*/\1/').zip . -x '.*'
```

## License

[MIT](LICENSE)
