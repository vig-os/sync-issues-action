---
type: issue
state: open
created: 2026-07-24T16:59:55Z
updated: 2026-12-22T22:56:19Z
author: renovate[bot]
author_url: https://github.com/renovate[bot]
url: https://github.com/vig-os/sync-issues-action/issues/146
comments: 0
labels: none
assignees: none
milestone: none
projects: none
parent: none
children: none
synced: 2026-12-23T08:24:44.193Z
---

# [Issue 146]: [Dependency Dashboard](https://github.com/vig-os/sync-issues-action/issues/146)

This issue lists Renovate updates and detected dependencies. Read the [Dependency Dashboard](https://docs.renovatebot.com/key-concepts/dashboard/) docs to learn more.<br>[View this repository on the Mend.io Web Portal](https://developer.mend.io/github/vig-os/sync-issues-action).

## Open

The following updates have all been created. To force a retry/rebase of any, click on a checkbox below.

 - [ ] <!-- rebase-branch=renovate/npm-dev-dependencies -->[build(npm): update npm dev dependencies](../pull/207) (`@types/node`, `@typescript-eslint/eslint-plugin`, `@typescript-eslint/parser`, `@vercel/ncc`, `eslint`, `globals`, `prettier`, `ts-jest`, `tsx`, `typescript-eslint`)
 - [ ] <!-- rebase-branch=renovate/major-npm-dev-dependencies -->[build(npm): update dependency @types/node to v26](../pull/219)
 - [ ] <!-- rebase-branch=renovate/lock-file-maintenance -->[build(npm): lock file maintenance](../pull/218)
 - [ ] <!-- rebase-all-open-prs -->**Click on this checkbox to rebase all open PRs at once**

## Detected Dependencies

<details><summary>github-actions (6)</summary>
<blockquote>

<details><summary>.github/workflows/dist-check.yml (4)</summary>

 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `ubuntu 26.04`
 - `ubuntu 26.04`

</details>

<details><summary>.github/workflows/integration-test.yml (18)</summary>

 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `ubuntu 26.04`
 - `ubuntu 26.04`
 - `ubuntu 26.04`
 - `ubuntu 26.04`
 - `ubuntu 26.04`
 - `ubuntu 26.04`
 - `ubuntu 26.04`
 - `ubuntu 26.04`
 - `ubuntu 26.04`

</details>

<details><summary>.github/workflows/js-quality.yml (4)</summary>

 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `ubuntu 26.04`
 - `ubuntu 26.04`

</details>

<details><summary>.github/workflows/prepare-release-extension.yml (1)</summary>

 - `ubuntu 26.04`

</details>

<details><summary>.github/workflows/publish-release-extension.yml (2)</summary>

 - `ubuntu 26.04`
 - `ubuntu 26.04`

</details>

<details><summary>.github/workflows/release-extension.yml (7)</summary>

 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/attest v4.2.2@1e69f48acb82d1966a394da916b4c1698aa569d6`
 - `ubuntu 26.04`
 - `ubuntu 26.04`
 - `ubuntu 26.04`

</details>

</blockquote>
</details>

<details><summary>npm (1)</summary>
<blockquote>

<details><summary>package.json (17)</summary>

 - `@actions/core ^3.0.1`
 - `@actions/github ^9.1.1`
 - `@octokit/auth-app ^8.0.0`
 - `@eslint/js ^10.0.1`
 - `@types/jest ^30.0.0`
 - `@types/node ^25.5.0` → [Updates: `lock file @ 25.9.13`, `^26.0.0`]
 - `@typescript-eslint/eslint-plugin ^8.57.2` → [Updates: `lock file @ 8.77.0`]
 - `@typescript-eslint/parser ^8.57.2` → [Updates: `lock file @ 8.77.0`]
 - `@vercel/ncc ^0.45.0` → [Updates: `lock file @ 0.45.1`]
 - `eslint ^10.1.0` → [Updates: `lock file @ 10.17.0`]
 - `globals ^17.4.0` → [Updates: `lock file @ 17.15.1`]
 - `jest ^30.3.0`
 - `prettier ^3.8.1` → [Updates: `lock file @ 3.10.3`]
 - `ts-jest ^29.4.6` → [Updates: `lock file @ 29.4.15`]
 - `tsx ^4.7.0` → [Updates: `lock file @ 4.23.16`]
 - `typescript ^6.0.0`
 - `typescript-eslint ^8.57.2` → [Updates: `lock file @ 8.77.0`]

</details>

</blockquote>
</details>

---

- [ ] <!-- manual job -->Check this box to trigger a request for Renovate to run again on this repository
> [!IMPORTANT]
Mend-hosted Renovate will be moving to a proxy for Maven Central in early 2027.
>
>Learn more [about why we're making the change, and the dates we're currently targeting in the announcement thread](https://redirect.github.com/renovatebot/renovate/discussions/48599).
<hr>

