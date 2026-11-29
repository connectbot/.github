# .github

This repository holds the ConnectBot organization's GitHub profile and shared configuration.

- [profile/README.md](profile/README.md) provides the public project directory for the app, website, and supporting libraries.
- [.github/FUNDING.yml](.github/FUNDING.yml) sets the default links for [GitHub Sponsors](https://github.com/sponsors/kruton) and the [ConnectBot support page](https://connectbot.org/about/#support-the-project).

## Release and signing policies

- [.github/chainguard/](.github/chainguard/) holds [Octo STS](https://github.com/octo-sts/app) trust policies for release automation.
- [.github/bathysign/](.github/bathysign/) holds [Bathysign](https://github.com/kruton/bathysign) signing and publishing policies.

## Shared automation

- [connectbot/actions](https://github.com/connectbot/actions) provides shared [GitHub Actions](https://docs.github.com/en/actions) workflows for preparing releases, signing Android builds, publishing Maven packages, and deploying documentation.
- [connectbot/renovate-config](https://github.com/connectbot/renovate-config) defines shared dependency update rules for [Renovate](https://docs.renovatebot.com/).

## GitHub community files

GitHub also uses an organization's `.github` repository to provide default community health files, such as contributing guidelines and issue or pull request templates, for repositories that do not define their own. See GitHub's documentation on [default community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file) and [customizing an organization's profile](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile).
