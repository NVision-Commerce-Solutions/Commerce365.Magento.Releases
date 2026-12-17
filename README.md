<div align="center">

# Commerce 365 for Magento

**Microsoft Dynamics 365 Business Central ↔ Magento (Adobe Commerce) integration**

[![Latest release](https://img.shields.io/github/v/release/NVision-Commerce-Solutions/Commerce365.Magento.Releases?label=latest%20release&sort=date)](https://github.com/NVision-Commerce-Solutions/Commerce365.Magento.Releases/releases/latest)
[![Release date](https://img.shields.io/github/release-date/NVision-Commerce-Solutions/Commerce365.Magento.Releases)](https://github.com/NVision-Commerce-Solutions/Commerce365.Magento.Releases/releases)
[![NuGet feed](https://img.shields.io/badge/NuGet-GitHub%20Packages-004880?logo=nuget)](https://github.com/orgs/NVision-Commerce-Solutions/packages/nuget/package/Commerce365.Magento)

[Releases](https://github.com/NVision-Commerce-Solutions/Commerce365.Magento.Releases/releases) ·
[Release notes archive](https://nvision.freshdesk.com/support/solutions/folders/80000693419) ·
[Product page](https://n.vision/products/commerce-365-for-magento/)

</div>

---

## About

**Commerce 365 for Magento** by [n.vision](https://n.vision) connects Microsoft Dynamics 365 Business Central with Magento. It keeps items, prices, stock, customers, orders, shipments and invoices in sync, so Business Central stays the single source of truth for your webshop. An optional **B2B module** adds business-to-business features on top of the core integration.

This repository is the public distribution point for the product. It holds:

- **On-premises runtime packages** for every supported Business Central version, published as [GitHub Releases](https://github.com/NVision-Commerce-Solutions/Commerce365.Magento.Releases/releases).
- **A NuGet feed** with the same packages, for automated deployments and CI/CD pipelines.

> [!NOTE]
> The source code of Commerce 365 for Magento is not in this repository. The packages here are runtime packages for Business Central **on-premises** installations.

## Contents

- [Supported Business Central versions](#supported-business-central-versions)
- [Downloading a release](#downloading-a-release)
- [Installing on Business Central on-premises](#installing-on-business-central-on-premises)
- [Using the NuGet feed](#using-the-nuget-feed)
- [Release notes](#release-notes)
- [Support and feedback](#support-and-feedback)
- [License](#license)

## Supported Business Central versions

Commerce 365 for Magento is released for several Business Central major versions. Each release contains one zip per supported version, shown in the file name (for example `BC29`). See [Releases](https://github.com/NVision-Commerce-Solutions/Commerce365.Magento.Releases/releases) for the versions currently available.

## Downloading a release

1. Open [Releases](https://github.com/NVision-Commerce-Solutions/Commerce365.Magento.Releases/releases).
2. Pick the Commerce 365 version you want to install.
3. Under **Assets**, download the zip that matches **your Business Central major version**. Assets follow this naming pattern:

   ```text
   Commerce.365.for.Magento.BC<major>.RunTime.v<version>.zip
   ```

> [!IMPORTANT]
> Packages are compiled for one specific Business Central major version and will not install on another. Always match the `BC<major>` part of the file name to your environment.

> [!NOTE]
> Up to version 102.3.974, every Business Central major version has its own release, with the version in the title and tag (for example `v102.3.974.0-BC29`).

You can also download from the command line with the [GitHub CLI](https://cli.github.com/). Replace `<version>` with the release version, and `BC29` with your Business Central version:

```powershell
gh release download "v<version>" --repo NVision-Commerce-Solutions/Commerce365.Magento.Releases --pattern "*.BC29.*.zip"
```

### Tags and versioning

| Part | Example | Meaning |
| :--- | :------ | :------ |
| `v<major>.<minor>.<build>.0` | `v102.1.938.0` | Commerce 365 for Magento version |
| `-BC<nn>` | `-BC29` | Target Business Central major version. Only in release tags up to 102.3.974, and in NuGet package versions |

The same Commerce 365 version is usually released for several Business Central versions at once, as separate zips in one release.

### Retention

This repository keeps only **the most recent releases**. Older release notes stay available in the release notes archive.

## Installing on Business Central on-premises

The zip holds **runtime** `.app` packages. Install them with the standard Business Central Administration Shell cmdlets. A typical install or upgrade of a single app looks like this:

```powershell
$ServerInstance = "BC"
$AppFile        = "C:\Install\Commerce365\<app file>.app"

Publish-NAVApp           -ServerInstance $ServerInstance -Path $AppFile -SkipVerification
$app = Get-NAVAppInfo    -Path $AppFile
Sync-NAVApp              -ServerInstance $ServerInstance -Name $app.Name -Version $app.Version
# New installation:
Install-NAVApp           -ServerInstance $ServerInstance -Name $app.Name -Version $app.Version
# Or, when upgrading an installed version:
Start-NAVAppDataUpgrade  -ServerInstance $ServerInstance -Name $app.Name -Version $app.Version
```

Things to keep in mind:

- **Order matters.** Publish and install apps in dependency order: an app's dependencies must be installed before the app itself.
- **Read the release notes before upgrading.** They point out changes that need action, such as new or changed permission sets.
- **Test first.** Upgrade a sandbox or test environment before production.
- After upgrading, unpublish the previous version with `Unpublish-NAVApp` once you've confirmed everything works.

## Using the NuGet feed

Releases are also available from GitHub Packages as the NuGet package [`Commerce365.Magento`](https://github.com/orgs/NVision-Commerce-Solutions/packages/nuget/package/Commerce365.Magento). Each Business Central major version has its own package version. It is handy for scripted deployments, Docker-based BC containers and CI/CD pipelines.

| | |
| :--- | :--- |
| **Feed URL** | `https://nuget.pkg.github.com/NVision-Commerce-Solutions/index.json` |
| **Package ID** | `Commerce365.Magento` |
| **Version format** | `<major>.<minor>.<build>-BC<nn>`, for example `102.1.938-BC29` |
| **Contents** | All `.app` files for that Business Central version, in the `apps/` folder of the package |

GitHub Packages requires authentication, even for public packages. Use a GitHub [personal access token (classic)](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-nuget-registry#authenticating-to-github-packages) with the `read:packages` scope:

```powershell
dotnet nuget add source "https://nuget.pkg.github.com/NVision-Commerce-Solutions/index.json" --name nvision --username <github-user> --password <token>
```

```powershell
nuget install Commerce365.Magento -Version 102.1.938-BC29 -Source nvision -OutputDirectory .\packages
```

The `.app` files are then in `.\packages\Commerce365.Magento.102.1.938-BC29\apps\`.

> [!TIP]
> Because the BC version is part of the package version, pin the exact version in your pipeline instead of resolving "latest". Otherwise you may pick up a package built for a different Business Central version.

## Release notes

- **Current releases:** each GitHub release carries its own release notes in the description, split into the **Core module** and the **B2B module**, covering enhancements, features and fixes. Where available, an Excel overview of all published integration events is included as well.
- **Older releases:** see the release notes archive.

To get notified of new versions, click **Watch → Custom → Releases** at the top of this repository.

## Support and feedback

| Need | Where to go |
| :--- | :---------- |
| Help with installation, configuration or a problem | [NVision support portal](https://help.n.vision/support/home) |
| Product information, licensing and sales | [n.vision/products/commerce-365-for-magento](https://n.vision/products/commerce-365-for-magento/) |

When you report an issue, include the Business Central version, the Commerce 365 version and your Magento version. Since version 102.1, the **Create support file** action on Synchronization Log Entries generates a ZIP with the request, response and system information, with sensitive values removed. Attaching it speeds up diagnosis considerably.

## License

Commerce 365 for Magento is commercial software from **NVision Commerce Solutions B.V.** Using it requires a valid license agreement with NVision. Downloading packages from this repository grants no license. For licensing questions, see the [product page](https://n.vision/products/commerce-365-for-magento/).

---

<div align="center">
<sub>© NVision Commerce Solutions B.V. · <a href="https://n.vision">n.vision</a></sub>
</div>
