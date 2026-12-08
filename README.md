# Awesome Exponential [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of the Exponential CMS repositories, extensions and tools of 7x: the kernel, Exponential Layouts, Velocity, SDKs, extensions by area, installers and the upstream projects 7x keeps alive.

Exponential is a PHP content management system with more than twenty years of history, maintained by 7x. This list is built from the public metadata of each repository by a script in this repository and rebuilt every week. Every entry shows its official status; open an entry to read its summary. The whole list at the end shows every repository of every 7x account on one outline.

## Contents

- [Status legend](#status-legend)
- [Kernel and distributions](#kernel-and-distributions)
- [Exponential Layouts](#exponential-layouts)
- [Velocity and servers](#velocity-and-servers)
- [SDKs and npm packages](#sdks-and-npm-packages)
- [Installers and tooling](#installers-and-tooling)
- [Documentation and community](#documentation-and-community)
- [Extensions](#extensions)
  - [Site packages and site projects](#site-packages-and-site-projects)
  - [Content, datatypes and workflows](#content-datatypes-and-workflows)
  - [Admin UI and editing](#admin-ui-and-editing)
  - [Commerce](#commerce)
  - [Newsletter and mail](#newsletter-and-mail)
  - [Security and users](#security-and-users)
  - [Search and SEO](#search-and-seo)
  - [AI and MCP](#ai-and-mcp)
  - [Themes and designs](#themes-and-designs)
  - [Developer, API and performance](#developer-api-and-performance)
- [Forks of upstream projects](#forks-of-upstream-projects)
  - [Platform, Ibexa and Netgen bundles](#platform-ibexa-and-netgen-bundles)
  - [Libraries and frameworks](#libraries-and-frameworks)
- [Whole list](#whole-list)

## Status legend

The status of each entry comes from the public metadata of its repository: the GitHub topics `supported`, `approved`, `community` or `deprecated`, else `extra.exponential.status` in composer.json, else `<status>` in extension.xml. Official means the label 7x, CJW and the Exponential project give a package on their Official Status List. Installed by default means the composer.json of the kernel or of its PHP floor metapackage requires the package.

✅ Officially Supported · ☑️ Officially Approved · 🤝 Official Community Project · ⛔ Officially Deprecated · 📦 Installed by default · ⏳ Status pending (no public status label yet)

## Kernel and distributions

The Exponential kernel, its libraries and the ready-to-run distributions built on it: Exponential 6, the Platform lines (Legacy, Nexus, DXP) and their starters. Install the kernel with Composer or with the one-command installer.

- [cjw-exponential-media-site-data](https://github.com/se7enxweb/cjw-exponential-media-site-data) - CJW Exponential Platform Nexus - JAC Example site installation data - Used By Exponential Platform Nexus and CJW Exponential Platform Nexus (Starter).

  <details><summary>⏳ Status pending</summary>

  Composer: `se7enxweb/cjw-exponential-media-site-data` · PHP ^7.1.3 or ^8.0 · License: GPL-2.0-only

  </details>

- [cjw-exponential-platform-nexus](https://github.com/se7enxweb/cjw-exponential-platform-nexus) - CMS is Platform Legacy Netgen Media-Site + Layouts + PHP 8.5 + Composer vendor files included by default. Fork this distro of Exponential which supports a 7x Exponential Nexus v1.0.0.0.3 - Based Symfony 3.4 Kernel ...

  <details><summary>⏳ Status pending</summary>

  "Please Note: This project is not associated with the original Exponential software or its original developer, eZ Systems or Ibexa".

  Exponential Platform has made it beyond it's end of life in 2022 and survived. Current releases are primarily aimed at easing the requirements to support current versions of the PHP language like PHP 8.3, 8.4, 8.5 and beyond php9

  7x is the North American corporation driving The Continued General Use, Support, Development, Hosting, Design of Exponential Platform Enterprise Open Source Content Management System in 2026.

  Composer: `se7enxweb/cjw-exponential-platform-nexus` · PHP ^7.1.3 or ^7.2 or ^7.4 or ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 or ^8.5 or ^8.6 · License: GPL-2.0-or-later · PHP

  </details>

- [cjw-exponential-platform-nexus-starter](https://github.com/se7enxweb/cjw-exponential-platform-nexus-starter) - This CJW Exponential Platform Nexus Starter is a ready to run installation of Exponential Platform Nexus 1.0.0.6 (Fine tuned for SQLite Database Usage). Now Stable. Please Fork and Develop With This Software in Freedom!

  <details><summary>⏳ Status pending</summary>

  "Please Note: This project is not associated with the original Exponential software or its original developer, eZ Systems or Ibexa".

  Exponential Platform has made it beyond it's end of life in 2022 and survived. Current releases are primarily aimed at easing the requirements to support current versions of the PHP language like PHP 8.3, 8.4, 8.5 and beyond php9

  7x is the North American corporation driving The Continued General Use, Support, Development, Hosting, Design of Exponential Platform Enterprise Open Source Content Management System in 2026.

  Composer: `se7enxweb/cjw-exponential-platform-nexus` · PHP ^7.1.3 or ^7.2 or ^7.4 or ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 or ^8.5 or ^8.6 · License: GPL-2.0-or-later · PHP

  </details>

- [exponential](https://github.com/se7enxweb/exponential) - 7x Exponential CMS Version 6.0.15-alpha11. Stable release in 2026/Q4. Please Fund Our Work with a GitHub Sponsor Subscription.

  <details><summary>⏳ Status pending</summary>

  Exponential is an open source content management system and PHP application platform: a CMS, a digital experience platform and an e-commerce system in one installation.

  New here? Read Introducing Exponential for the whole story (what it is, its history, features, editions, architecture and community) and Getting Started for the first hour: install, sign in, a tour of the administration, first content, upgrades and help.

  Composer: `se7enxweb/exponential` · PHP ^7.4 or ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 or ^8.5 or ^8.6 or ^8.7 or ^8.8 · License: GPL-2.0-or-later · PHP · Fork of `netgen/ezpublish-legacy`

  </details>

- [exponential-basic-platform](https://github.com/se7enxweb/exponential-basic-platform) - CMS v2.4.0.2 Beta / Incomplete / Unstable but is the free software fork to use to integreate Exponential 2 Legacy + eZ Platform + Symfony 3.4 Style Dual Kernel Implementation to serve as a reference for future ...

  <details><summary>⏳ Status pending</summary>

  Exponential Basic is an open-source project to modernize the classic Exponential 2.x CMS, bringing its functionality up-to-date with PHP 8 standards while retaining its simplicity and community-focused design.

  This project is led by 7x and aims to ensure the long-term viability of Exponential 2.x for community portal solutions and their future portability (export to another cms).

  "Please Note: This project is not associated with the original Exponential software or its original developer, eZ Systems or Ibexa".

  Composer: `se7enxweb/exponentialbasic` · PHP ^8.2 · License: GPL-2.0-or-later · PHP

  </details>

- [exponential-kernel](https://github.com/se7enxweb/exponential-kernel) - Kernel (Repository, MVC layer, REST) for Exponential Platform.

  <details><summary>⏳ Status pending</summary>

  No package metadata.

  </details>

- [exponential-kernel-legacy](https://github.com/se7enxweb/exponential-kernel-legacy) - Exponential Kernel (PHP Classes; Private PHP Classes) for Exponential Kernel.

  <details><summary>⏳ Status pending</summary>

  No package metadata.

  </details>

- [exponential-lib-legacy](https://github.com/se7enxweb/exponential-lib-legacy) - Exponential Kernel Libraries (ezdb, ezdbschema, ezdiff, ezfile, ezi18n, ezimage, ezlocale, ezmath, ezpdf, ezsession, ezsoap, eztemplate, ezutils, version.php, ezfile, ezhttptool) for Exponential.

  <details><summary>⏳ Status pending</summary>

  No package metadata.

  </details>

- [exponential-php-floor](https://github.com/se7enxweb/exponential-php-floor) - PHP-version floor metapackage for Exponential 6.0.15+: selects dependency versions that work on each PHP from 7.4 to 8.5.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  A Composer metapackage that lets Exponential 6.0.15 and later install on every PHP version it runs on, with Composer's security blocking left on.

  Exponential's kernel is usable on PHP 7.4, without support. Some of the extensions it installs by default, and some of the libraries they use, need a newer PHP.

  The numbers are chosen to read in PHP order: a higher minor version always means a higher PHP floor. Composer installs the highest version whose PHP requirement the running PHP meets (1.0.3 rather than 1.0.2, 1.0.1 or 1.0.0 on PHP 7.4).

  Composer: `se7enxweb/exponential-php-floor` · PHP )=8.4 · License: GPL-2.0-or-later

  </details>

- [exponential-platform](https://github.com/se7enxweb/exponential-platform) - 7x Exponential Platform 3.2.9 CMS / DXP based on the last free versions of eZ Platform. Symfony / New Stack Only. No Exponential 6.x Legacy Support for this see Exponential Platform Legacy v3.x and v4.x and v5.x.

  <details><summary>⏳ Status pending</summary>

  This is an independent, 7x + community-driven continuation of the platform. The Exponential Platform codebase is stewarded and evolved by 7x (se7enx.com) and the open-source community of developers and integrators who have relied on it for decades.

  7x is the North American corporation driving the continued general use, support, development, hosting, and design of Exponential Platform Open Source Content Management System.

  Composer: `se7enxweb/exponential-platform` · PHP ^7.3 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · Shell · Fork of `ezsystems/ezplatform`

  </details>

- [exponential-platform-dxp](https://github.com/se7enxweb/exponential-platform-dxp) - 7x Exponential Platform DXP Meta Package (v5/v4; Maintained by 7x; Provides Freedom Enabled Version of Ibexa DXP OSS) /.

  <details><summary>⏳ Status pending</summary>

  This is a metapackage for Symfony Flex-based Eponential Platform DXP (Stable; Open Source) installation.

  Learn more about our commercial product - 7x Eponential DXP.

  A - Ibexa Business Use License Agreement Ibexa BUL, version 2.4 or later versions as license terms may be updated from time to time Ibexa BUL is granted by having a valid Ibexa DXP formerly eZ Platform Enterprise subscription, as described at: For the full ...

  Composer: `se7enxweb/exponential-platform-dxp` · PHP )=8.3 · License: (GPL-2.0-or-later or proprietary)

  </details>

- [exponential-platform-dxp-php-floor](https://github.com/se7enxweb/exponential-platform-dxp-php-floor) - PHP-version floor metapackage for Exponential Platform DXP 4.6 skeletons (pulls patched graphql-php on PHP 7.4).

  <details><summary>⏳ Status pending</summary>

  A Composer metapackage that lets the Exponential Platform DXP 4.6 projects (the DXP 4.6 skeletons and Exponential Platform Legacy 4.6) install on every PHP version they declare, from PHP 7.4 on, with Composer's security blocking on. It holds no code.

  A project requires "se7enxweb/exponential-platform-dxp-php-floor": "^1.0". Because the fork replaces webonyx/graphql-php at its own version, Packagist reports the upstream advisories against it: the project lists their ids under ...

  Composer: `se7enxweb/exponential-platform-dxp-php-floor` · PHP )=8.0 · License: GPL-2.0-or-later

  </details>

- [exponential-platform-dxp-skeleton](https://github.com/se7enxweb/exponential-platform-dxp-skeleton) - 7x Exponential Platform DXP 2.0.0.2 (Skeleton; v5; Maintained by 7x; Provides Ibexa DXP OSS 5.0.6) Ready right now for installation, general use and website / store / blog / app development projects -.

  <details><summary>⏳ Status pending</summary>

  This is a website skeleton for Exponential Platform DXP (Stable; Platform v5; Open Source). No LegacyBridge, no classic legacy kernel — just the clean, forward-only Symfony 7.4 LTS new stack running the full Exponential Platform v5 OSS DXP content engine.

  This is an independent, 7x + community-driven continuation of the platform. The Exponential Platform DXP codebase is stewarded and evolved by 7x (se7enx.com) and the open-source community of developers and integrators who have relied on it for decades.

  Composer: `se7enxweb/exponential-platform-dxp-skeleton` · PHP )=8.3 · License: (GPL-2.0-or-later or proprietary) · PHP

  </details>

- [exponential-platform-dxp-starter](https://github.com/se7enxweb/exponential-platform-dxp-starter) - 7x : Exponential Platform DXP Starter Distribution - EPDSD - The ready to run installation (Fine tuned for SQLite Database Usage With Composer vendor directory requirements provided). Currently In Public Beta. Stable.

  <details><summary>⏳ Status pending</summary>

  This is a website skeleton for Exponential Platform DXP (Stable; Platform v5; Open Source). No LegacyBridge, no classic legacy kernel — just the clean, forward-only Symfony 7.4 LTS new stack running the full Exponential Platform v5 OSS DXP content engine.

  This is an independent, 7x + community-driven continuation of the platform. The Exponential Platform DXP codebase is stewarded and evolved by 7x (se7enx.com) and the open-source community of developers and integrators who have relied on it for decades.

  Composer: `se7enxweb/exponential-platform-dxp-skeleton` · PHP )=8.3 · License: (GPL-2.0-or-later or proprietary) · PHP

  </details>

- [exponential-platform-legacy](https://github.com/se7enxweb/exponential-platform-legacy) - A clean distribution of Exponential Platform. Your supported if you start with v2, v3, v4, v5 GPL Stable with Exponential (Legacy) Included (now with SQLite support). Please fork this repository yourself!

  <details><summary>⏳ Status pending</summary>

  This is a website skeleton for Exponential Platform Legacy (Stable; Open Source).

  This is an independent, 7x + community-driven continuation of the platform. The Exponential Platform Legacy codebase is stewarded and evolved by 7x (se7enx.com) and the open-source community of developers and integrators who have relied on it for decades.

  Composer: `se7enxweb/exponential-platform-legacy` · PHP ^7.1.3 or ^8.0 · License: GPL-2.0-or-later · PHP · Fork of `emodric/ezplatform-legacy`

  </details>

- [exponential-platform-legacy-alpha1](https://github.com/se7enxweb/exponential-platform-legacy-alpha1) - Sources that include vendor dir in first draft at tracking changes required to boot this powerful simple Symfony based cms with PHP 8.2+ (Testing surrounds this version for initial compatiblity) all features tested as ...

  <details><summary>⏳ Status pending</summary>

  VCL

  </details>

- [exponential-platform-legacy-starter](https://github.com/se7enxweb/exponential-platform-legacy-starter) - 7x : Exponential Platform Legacy Starter Distribution - EPLSD - The ready to run installation of Exponential Platform v5 (Fine tuned for SQLite Database Usage With Composer vendor directory requirements provided).

  <details><summary>⏳ Status pending</summary>

  This is the DXP v5 Starter Skeleton with full Legacy Bridge support by default — the recommended starting point for all new Exponential Platform Legacy v5 projects.

  This Starter Distribution is Powered By SQLite Database Default Configuration which works imeediatly in the browser upon installation.

  This is an independent, 7x + community-driven continuation of the platform. The Exponential Platform Legacy codebase is stewarded and evolved by 7x (se7enx.com) and the open-source community of developers and integrators who have relied on it for decades.

  Composer: `se7enxweb/exponential-platform-legacy` · PHP )=8.3 · License: (GPL-2.0-or-later or proprietary) · PHP

  </details>

- [exponential-platform-nexus](https://github.com/se7enxweb/exponential-platform-nexus) - 7x Exponential Platform Nexus (CMS/DXP) is Platform v2/v3/v4/v5 + Exponential v6.x (Legacy) + Netgen Media Site + NG Layouts + Symfony 7.4/5.4/3.4 PHP 8.0-8.5 Compatibility.

  <details><summary>⏳ Status pending</summary>

  "Please Note: This project is not associated with the original Exponential software or its original developer, eZ Systems or Ibexa".

  Exponential Platform has made it beyond it's end of life in 2022 and survived. Current releases are primarily aimed at easing the requirements to support current versions of the PHP language like PHP 8.3, 8.4, 8.5 and beyond php9

  7x is the North American corporation driving The Continued General Use, Support, Development, Hosting, Design of Exponential Platform Enterprise Open Source Content Management System in 2026.

  Composer: `se7enxweb/exponential-platform-nexus` · PHP ^7.1.3 or ^7.2 or ^7.4 or ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 or ^8.5 or ^8.6 · License: GPL-2.0-or-later · PHP

  </details>

- [exponential-platform-nexus-starter](https://github.com/se7enxweb/exponential-platform-nexus-starter) - 7x : Exponential Platform Nexus Starter Distribution - EPNSD - The ready to run installation of Exponential 6.0.13 (Fine tuned for SQLite Database Usage With Composer vendor directory requirements provided).

  <details><summary>⏳ Status pending</summary>

  This skeleton is developed and maintained by 7x (se7enx.com) and is used as the canonical starting point for client projects built on Exponential Platform v5 OSS with the Netgen Media Site technology stack.

  The Nexus v5 skeleton targets: - Symfony 7.4 LTS new-stack kernel - PHP 8.4+ (PHP 8.5 is the tested and recommended runtime) - Ibexa DXP 5.x Open Source Edition - Netgen Layouts 2.0.x with Ibexa Site API integration - Netgen Media Site content model and demo ...

  PHP )=8.4 · License: proprietary · Twig

  </details>

- [exponential-platform-v4x-dxp-skeleton](https://github.com/se7enxweb/exponential-platform-v4x-dxp-skeleton) - 7x Exponential Platform v4.6.x DXP (Skeleton; v4; Maintained by 7x; Provides Ibexa DXP OSS v4.6.x) Ready for installation, general use and web development projects -.

  <details><summary>⏳ Status pending</summary>

  This is a website skeleton for Exponential Platform DXP (Stable; Open Source).

  This is an independent, 7x + community-driven continuation of the platform. The Exponential Platform DXP codebase is stewarded and evolved by 7x (se7enx.com) and the open-source community of developers and integrators who have relied on it for decades.

  Composer: `se7enxweb/exponential-platform-v4x-dxp-skeleton` · PHP ^7.4 or ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 or ^8.5 · License: (GPL-2.0-or-later or proprietary)

  </details>

- [exponential-starter](https://github.com/se7enxweb/exponential-starter) - 7x : Exponential Starter Distribution - ESD - The ready to run installation of Exponential 6.0.13 (Fine tuned for SQLite Database Usage With Composer vendor directory requirements provided). Currently In Public Beta.

  <details><summary>⏳ Status pending</summary>

  "Please Note: This project is not associated with the original Exponential software or its original developer, eZ Systems or Ibexa".

  Exponential has made it beyond it's end of life in 2021 and survived. Current releases are primarily aimed at easing the requirements to support current versions of the PHP language like PHP 8.2, 8.3, 8.4, 8.5, 8.6 and beyond php9

  7x is the North American corporation driving The Continued General Use, Support, Development, Hosting, Design of Exponential Enterprise Open Source Content Management System in 2025.

  Composer: `se7enxweb/exponential` · PHP ^8.1 or ^8.2 or ^8.3 or ^8.4 or ^8.5 or ^8.6 or ^8.7 or ^8.8 · License: GPL-2.0-or-later · PHP

  </details>

- [exponentialbasicplatformlaravel](https://github.com/se7enxweb/exponentialbasicplatformlaravel) - Exponential Basic CMS v2.4.0.0.0.0 alpha fork to use to integreate Exponential 5 Legacy + eZ Platform + Ibexa OSS (Legacy Enabled Versions) + Symfony 7 Style Dual Kernel Implementation using Larvel instead as a basis ...

  <details><summary>⏳ Status pending</summary>

  Exponential Basic is an open-source project to modernize the classic Exponential 2.x CMS, bringing its functionality up-to-date with PHP 8 standards while retaining its simplicity and community-focused design.

  This project is led by 7x and aims to ensure the long-term viability of Exponential 2.x for community portal solutions and their future portability (export to another cms).

  Composer: `se7enxweb/ezpublishbasic` · PHP ^8.2 · License: GPL-2.0-or-later · PHP

  </details>

- [prime](https://github.com/se7enxweb/prime) - 7x Prime v2.9.0.x - The official continuation of the original Symfony v2.x Framework maintained by 7x. For general use for end user website development with PHP 8.x.

  <details><summary>⏳ Status pending</summary>

  The Symfony 2.8.52 codebase was the final upstream release of the Symfony 2.x line. Thousands of production applications built on this component library remained in active use because the architecture — a composable component system, powerful routing, full DI ...

  7x Prime (v2.9) is the first release branch that brings this codebase fully into the PHP 8.x era.

  7x is a North American web software corporation with over 24 years of experience building and maintaining PHP web applications and content platforms.

  Composer: `se7enxweb/prime` · PHP ^8.0 · License: MIT · PHP

  </details>

## Exponential Layouts

Exponential Layouts is the visual page builder of Exponential: layouts, zones, blocks and mapping rules, edited in a modern admin app and rendered by the kernel. These repositories are the engine, its admin UI and API, the content browser, the standard blocks, the query handlers and the site API it builds on.

- [explayouts](https://github.com/se7enxweb/explayouts) - Exponential Layouts: the layout, zone, block and rule engine for Exponential CMS, by 7x.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Exponential Layouts (explayouts) is a visual page builder for Exponential 6 / Exponential Legacy. It is the main integration extension of the Exponential Layouts suite: it owns the explayouts_* database tables, renders layouts, zones and blocks on the ...

  It is an Exponential Legacy port inspired by the netgen/layouts-ibexa package. Instead of Symfony services and Doctrine, it uses eZPersistentObject value classes, INI-driven block/layout type definitions (explayouts.ini) and legacy module views.

  Composer: `se7enxweb/explayouts` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · PHP

  </details>

- [explayouts_api](https://github.com/se7enxweb/explayouts_api) - Public PHP API adapters bridging Exponential content to Exponential Layouts for Exponential 6.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Exponential Layouts API (explayouts_api) provides the public PHP API adapters bridging Exponential content to Exponential Layouts for Exponential 6.

  It is an Exponential Legacy port inspired by the netgen/layouts-ibexa package: it covers the roles of that bundle's content providers, value converters/loaders, URL generators and validators as plain PHP classes without a Symfony service container.

  Composer: `se7enxweb/explayouts-api` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · PHP

  </details>

- [explayouts_content_browser](https://github.com/se7enxweb/explayouts_content_browser) - Content browser backend for selecting content items in Exponential Layouts on Exponential Legacy / Exponential 6.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Exponential Layouts Content Browser (explayoutscontentbrowser) is the content browser backend for Exponential Layouts on Exponential Legacy / Exponential 6.

  It is used by the Exponential Layouts admin UI, the sibling content browser extensions (explayoutscontentbrowsercore, explayoutscontentbrowserui) and the collection query extensions (explayoutsrelationlistquery, explayoutstagsquery, explayoutssite_api) to let ...

  Composer: `se7enxweb/explayouts-content-browser` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · PHP

  </details>

- [explayouts_content_browser_core](https://github.com/se7enxweb/explayouts_content_browser_core) - Content browser core backend services for Exponential Layouts on Exponential Legacy / Exponential 6.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Exponential Layouts Content Browser Core (explayoutscontentbrowser_core) provides the content browser core backend services for Exponential Layouts on Exponential Legacy / Exponential 6.

  Composer: `se7enxweb/explayouts-content-browser-core` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · PHP

  </details>

- [explayouts_content_browser_ui](https://github.com/se7enxweb/explayouts_content_browser_ui) - Server-rendered content browser UI for Exponential Layouts on Exponential Legacy / Exponential 6, replacing the React content-browser-ui package.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Exponential Layouts Content Browser UI (explayoutscontentbrowserui) is the server-rendered content browser UI for Exponential Layouts on Exponential Legacy / Exponential 6.

  Composer: `se7enxweb/explayouts-content-browser-ui` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · PHP

  </details>

- [explayouts_core](https://github.com/se7enxweb/explayouts_core) - Core domain layer of Exponential Layouts for Exponential CMS.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Exponential Layouts Core (explayouts_core) is the core domain service layer of the Exponential Layouts suite for Exponential 6 / Exponential Legacy.

  It is an Exponential Legacy port inspired by the netgen/layouts-core package. The services are intentionally thin: they use the Exponential Legacy environment (database, cache, permissions) rather than the Doctrine/Symfony stack of the upstream package.

  Composer: `se7enxweb/explayouts-core` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · PHP

  </details>

- [explayouts_relation_list_query](https://github.com/se7enxweb/explayouts_relation_list_query) - Relation list collection query handlers for Exponential Layouts on Exponential Legacy / Exponential 6, replacing netgen/layouts-ibexa-relation-list-query.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Exponential Layouts Relation List Query (explayoutsrelationlist_query) provides relation list collection query handlers for Exponential Layouts on Exponential Legacy / Exponential 6.

  Composer: `se7enxweb/explayouts-relation-list-query` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · PHP

  </details>

- [explayouts_site_api](https://github.com/se7enxweb/explayouts_site_api) - Site API bridge between Exponential Layouts and expsite_api on Exponential Legacy / Exponential 6, replacing netgen/layouts-ibexa-site-api.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Exponential Layouts Site API (explayoutssiteapi) is the Site API bridge between Exponential Layouts and expsite_api on Exponential Legacy / Exponential 6.

  Composer: `se7enxweb/explayouts-site-api` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · PHP

  </details>

- [explayouts_standard](https://github.com/se7enxweb/explayouts_standard) - Standard block handler set of Exponential Layouts for Exponential CMS.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Exponential Layouts Standard (explayoutsstandard) is the standard block handler set for Exponential Layouts on Exponential 6 / Exponential Legacy.

  It is an Exponential Legacy port inspired by the netgen/layouts-standard package. Note that the explayouts extension also ships its own built-in handler set (expLayouts*BlockHandler); the default explayouts.ini wires those built-ins, and this extension offers ...

  Composer: `se7enxweb/explayouts-standard` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · PHP

  </details>

- [explayouts_tags_query](https://github.com/se7enxweb/explayouts_tags_query) - Tags collection query handler for Exponential Layouts on Exponential Legacy / Exponential 6, replacing netgen/layouts-ibexa-tags-query.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Exponential Layouts Tags Query (explayoutstagsquery) provides the tags collection query handler for Exponential Layouts on Exponential Legacy / Exponential 6.

  Composer: `se7enxweb/explayouts-tags-query` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · PHP

  </details>

- [explayouts_ui](https://github.com/se7enxweb/explayouts_ui) - Exponential Layouts UI - Admin user interface for Exponential Layouts.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Exponential Layouts UI (explayouts_ui) is the admin user interface extension for Exponential Layouts on Exponential 6 / Exponential Legacy.

  It is an Exponential Legacy port inspired by the netgen/layouts-ui package. Its module views (one class per view under classes/runnable/views/explayoutsui/) are thin controllers over the explayoutscore services and the explayouts value objects; its own ...

  Composer: `se7enxweb/explayouts-ui` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · PHP

  </details>

- [explayouts_ui_api](https://github.com/se7enxweb/explayouts_ui_api) - JSON HTTP API and SPA shell for the Exponential Layouts admin UI, served under /explayouts_ui_api/app.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Exponential Layouts UI API (explayoutsuiapi) is the JSON HTTP API and SPA shell for the Exponential Layouts admin UI on Exponential 6 / Exponential Legacy.

  It is an Exponential Legacy port inspired by the netgen/layouts-ui package (and the app endpoints of netgen/layouts-core).

  Composer: `se7enxweb/explayouts-ui-api` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · JavaScript

  </details>

- [expquery_translator](https://github.com/se7enxweb/expquery_translator) - Galach search query parser and node filter for Exponential CMS. Ported from netgen/query-translator.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  The lib/ directory is the upstream netgen/query-translator library, unmodified. Only the expQueryTranslator adapter in classes/ is custom. Tags (#tag) are mapped to content class identifiers because that is the most common filtering need in this legacy stack.

  Composer: `se7enxweb/expquery-translator` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · PHP

  </details>

- [expsite_api](https://github.com/se7enxweb/expsite_api) - Exponential Site API. Replaces Netgen's Ibexa Site API with simple PHP services over the native eZ content tree.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  The service/value-object split mirrors netgen/ibexa-site-api (LoadService, FilterService, Content and Location values), reimplemented directly on eZContentObject and eZContentObjectTreeNode with no Symfony dependencies.

  Query key defaults: parentid 2, limit 25, offset 0, sortby array( 'name', true ). contenttypeidentifier becomes ClassFilterType=include + ClassFilterArray. findContent() always uses depth 1; only findLocations() honours depth.

  Composer: `se7enxweb/expsite-api` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · PHP

  </details>

- [expsite_app](https://github.com/se7enxweb/expsite_app) - Exp site application design override and per-project customization holder.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Exponential Site App (extension name: expsiteapp) is the application-level glue for Exponential CMS (Exponential) sites: the designated place for per-project design overrides and installation customizations, layered over the simple site design shipped by ...

  How it fits in: sevenxthemessimple provides the composer-managed, read-only simple design. expsite_app sits on top of it in the design cascade so that a project can override any simple template without touching managed code.

  Composer: `se7enxweb/expsite-app` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · PHP

  </details>

- [expsite_core](https://github.com/se7enxweb/expsite_core) - Site helper classes (breadcrumb path, redirect, mail) for Exponential CMS. Ported from netgen/site-bundle.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  The helpers mirror the behaviour of the netgen/site-bundle MailHelper, PathHelper and RedirectHelper services, with no Symfony dependencies - they are plain PHP classes usable from any module, template operator, cronjob or block handler.

  settings/design.ini.append.php registers expsite_core as a design extension. The path helper reads the breadcrumb root from content.ini (NodeSettings) RootNode.

  Composer: `se7enxweb/expsite-core` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · PHP

  </details>

- [expsite_data_media](https://github.com/se7enxweb/expsite_data_media) - Exponential site data media pack - feature-ripped from netgen/media-site-data.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Exponential Site Data Media (extension name: expsitedatamedia) is the media demo content data pack for Exponential CMS (Exponential), feature-ripped from netgen/media-site-data.

  The pack is a fork of netgen/media-site-data, stripped of templates and refactored into a plain data pack (SQL delta + storage payload) for the Exponential simple site installation.

  Composer: `se7enxweb/expsite-data-media` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · PHP

  </details>

- [expsite_installer](https://github.com/se7enxweb/expsite_installer) - 7x Site Installer - one-click bootstrap for hourly site developers using Exp Layouts ports.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  CLI entry point: bin/php/install.php (kernel eZScript bootstrap, runs runFullInstall()).

  Each phase is public and can be used on its own, so custom deployment scripts can compose the individual steps with extra phases in between.

  Composer: `se7enxweb/expsite-installer` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · PHP

  </details>

## Velocity and servers

Velocity (vc) is the persistent PHP application server of Exponential: pre-warmed workers, a response cache and an Apache-style configuration tree. These repositories hold Velocity and the server pieces around it.

- [exponential-velocity](https://github.com/se7enxweb/exponential-velocity) - 7x Exponential Velocity - The Pure-PHP Web server (Originally based on Qbix-Webserver engine). Outperforms traditional webservers like Apache, nginx or PHP-FPM, FrankenPHP. Handle over 100x more traffic!

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  A pure PHP web server. No nginx, no Apache, no php-fpm. One process serves static files, PHP scripts, WebSocket connections, and a live dashboard.

  Velocity is a PHP web server for real production work. It began as a fork of the Qbix web server engine, and the two projects have since drifted far apart: Velocity keeps the engine's copy-on-write worker model, WebSockets and live dashboard — and your PHP ...

  Current version: v0.0.4.87 (see the Changelog; binaries and packages are attached to each GitHub release).

  Composer: `se7enxweb/exponential-velocity` · PHP )=8.0 · License: MIT · PHP · Fork of `Qbix/webserver`

  </details>

## SDKs and npm packages

TypeScript SDKs for building front ends on Exponential: a typed GraphQL client, a query builder, rich text, forms, commerce, live updates and integrations for React, Vue, Svelte, Angular, Next.js, Nuxt, Astro, mobile and desktop frameworks. Published on npm under `@exponentialcms`; scaffold a new app with `create-exponentialcms`.

- [create-exponentialcms](https://github.com/se7enxweb/create-exponentialcms) - Scaffolds a React or Vue (Vite) app on the Exponential CMS that renders a typed query in about ten lines, and starts Exponential 6 with Velocity in a container for local development.

  <details><summary>⏳ Status pending</summary>

  Start a front end on the Exponential CMS in five minutes: a React or Vue app on Vite and TypeScript that renders a typed query in about ten lines, full-stack starters for Next.js, Nuxt, SvelteKit and Astro server rendering, cache tags, a webhook route, draft ...

  Nothing to install: npm create fetches the newest version each time.

  TypeScript

  </details>

- [exponential-editor-assets](https://github.com/se7enxweb/exponential-editor-assets) - The browser libraries of Exponential Code (Monaco Editor, codicons, xterm.js, Yjs, CodeMirror 6), pinned and checksummed, as an Exponential extension.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  The browser libraries of Exponential Code (extension expcode), as an Exponential extension (exponentialeditor_assets): Monaco Editor 0.57.0, codicons 0.0.36, xterm.js 6.0.0 with its fit addon 0.11.0, unchanged npm releases pinned and checked against the ...

  Composer: `se7enxweb/exponential-editor-assets` · License: MIT or CC-BY-4.0 · JavaScript

  </details>

- [exponentialcms-ai-tools](https://github.com/se7enxweb/exponentialcms-ai-tools) - Typed tools for AI agents on the Exponential CMS: read tools, Exponential Tron's tools and their types, adapters for the Vercel AI SDK, LangChain.js and Mastra.

  <details><summary>⏳ Status pending</summary>

  Typed tools for AI agents on Exponential, for developers who build agents with the Vercel AI SDK, LangChain.js or Mastra on a server: read tools on the GraphQL client (read a node, list the content below one, search, list the content classes); the tools of ...

  Exponential 6.0.15 or later (main) with the GraphQL API for the read tools; for tron's tools, the tron extension with its HTTP transport (tron.ini (HTTPSettings)). Node.js 20.3 or later.

  No site at hand? npm run build && npm run examples runs 13 examples against a mock site and a mock tron.

  TypeScript

  </details>

- [exponentialcms-angular](https://github.com/se7enxweb/exponentialcms-angular) - Angular integration for the Exponential CMS: the client as a provider, queries that hydrate through TransferState, the page's purge tags (@exponentialcms/angular).

  <details><summary>⏳ Status pending</summary>

  Angular integration for the Exponential CMS, for Angular developers who render Exponential content in an Angular application, with or without SSR: the client as a provider, queries that run once on the server and hydrate in the browser (TransferState), the ...

  Peer dependencies: @angular/core and @angular/common 19 or later, @exponentialcms/client ^1.0.0, @exponentialcms/richtext ^1.0.0 (used by ExpRichTextComponent).

  TypeScript

  </details>

- [exponentialcms-api](https://github.com/se7enxweb/exponentialcms-api) - The typed client of the Exponential feature sets, generated from the kernel's reference OpenAPI document.

  <details><summary>⏳ Status pending</summary>

  The typed TypeScript client of the feature sets of the Exponential API contract that a default installation exposes, for applications and servers that call an Exponential site over REST: health, search, media, languages, SEO, URL aliases, webhooks, accounts ...

  No peer dependencies. Node.js 20 or later, or any runtime with a standard fetch see Runtime compatibility. The site needs Exponential 6.0.15 or later main with the content API and the feature sets you call switched on: rest.ini (ApiOperationSettings) ...

  JavaScript

  </details>

- [exponentialcms-astro](https://github.com/se7enxweb/exponentialcms-astro) - Astro integration for the Exponential CMS: content loader, webhook endpoint and cache tag header (@exponentialcms/astro).

  <details><summary>⏳ Status pending</summary>

  The Astro integration for Exponential, the maintained PHP CMS, for Astro developers who build a site on Exponential content: a content loader that turns the content below a node into a collection of Astro's content layer, the webhook endpoint that drops ...

  Peer dependencies: @exponentialcms/client ^1.0.0, astro 5 or later, and @exponentialcms/richtext ^1.0.0 (needed only by RichText.astro and @exponentialcms/astro/components; optional otherwise).

  TypeScript

  </details>

- [exponentialcms-auth](https://github.com/se7enxweb/exponentialcms-auth) - Sign users of an Exponential site, or any OpenID Connect provider, into apps: authorization code with PKCE where the site's own web form does login and two-step sign-in, single-flight token refresh, a browser redirect ...

  <details><summary>⏳ Status pending</summary>

  Sign the users of an Exponential site into your app, or sign them in with any OpenID Connect provider. For developers of single-page apps, native and desktop apps and server-rendered apps (Next, Nuxt, SvelteKit, Astro, Remix, Hono ...).

  docs/design.md lists every missing piece with the endpoint proposed for it; detectKernelPieces(site) finds the ones a site offers.

  TypeScript

  </details>

- [exponentialcms-ci](https://github.com/se7enxweb/exponentialcms-ci) - Shared CI for the @exponentialcms TypeScript packages: the reusable package workflow, the cross-repo version and type sync check, and the internal pin updates.

  <details><summary>⏳ Status pending</summary>

  The shared CI of the Exponential TypeScript SDK. Every @exponentialcms/* package keeps its own repository, releases and docs; this repository holds what must stay the same in all of them.

  release.json holds the version every package is published at next; repos.json the repositories. Every package is released at the same version, and every internal dependency range is ^ .

  JavaScript

  </details>

- [exponentialcms-client](https://github.com/se7enxweb/exponentialcms-client) - Typed, dependency-free TypeScript client for the Exponential CMS GraphQL API (@exponentialcms/client).

  <details><summary>⏳ Status pending</summary>

  The typed, dependency-free client for the GraphQL API of Exponential, the maintained PHP CMS, for anyone building a front end, a build step, a worker or a script on top of an Exponential site.

  No peer dependencies and no runtime dependencies. The server is Exponential 6.0.15 or later (main) with the GraphQL API switched on in the siteaccess (./console exp:graphql:enable --siteaccess=site --apply); the full server checklist is docs/server-setup.md.

  No site at hand? npm run build && npm run examples runs 18 examples against a mock site.

  TypeScript

  </details>

- [exponentialcms-codegen](https://github.com/se7enxweb/exponentialcms-codegen) - TypeScript types for the content classes of an Exponential CMS siteaccess (@exponentialcms/codegen).

  <details><summary>⏳ Status pending</summary>

  Generates TypeScript types for the content classes of an Exponential siteaccess from its GraphQL API, for developers who query Exponential from TypeScript and want the compiler to know their content model: one interface per class, the union and map of ...

  No peer dependencies. The command needs Node.js 20 or later; @exponentialcms/datatypes is needed only by the generated module, at type level.

  No site at hand? npm run build && npm run examples runs 11 examples against a mock site.

  TypeScript

  </details>

- [exponentialcms-commerce](https://github.com/se7enxweb/exponentialcms-commerce) - The shop of an Exponential site for any front end: exact money with the kernel's rounding, VAT per country, prices of ezprice and ezmultiprice fields, a basket, checkout, order and business-customer client over the ...

  <details><summary>⏳ Status pending</summary>

  The shop of an Exponential site for any front end, for developers who build a storefront in React, Vue, Next.js, Nuxt, Astro, SvelteKit or plain TypeScript: exact money with the kernel's rounding, VAT per country, prices of ezprice and ezmultiprice fields ...

  No runtime dependencies. Node.js 20 or later, or any runtime with the standard fetch, Request, Response and Web Crypto (see Runtime compatibility).

  TypeScript

  </details>

- [exponentialcms-datatypes](https://github.com/se7enxweb/exponentialcms-datatypes) - Field value types and mutation value formats of the Exponential CMS GraphQL API (@exponentialcms/datatypes).

  <details><summary>⏳ Status pending</summary>

  Types and helpers for the field values of the GraphQL API of Exponential, the maintained PHP CMS, for developers who read content into a typed front end or write it back with mutations: the value types of the schema, the GraphQL type of every built-in ...

  No peer dependencies and no runtime dependencies. The formats are those of Exponential 6.0.15 or later (main); the package itself needs no server. To send the values, use @exponentialcms/write or @exponentialcms/client.

  TypeScript

  </details>

- [exponentialcms-deno-fresh](https://github.com/se7enxweb/exponentialcms-deno-fresh) - Fresh 2 (Deno) integration for the Exponential CMS: a middleware with a query function on ctx.state that tags responses with the purge tags of every answer, the webhook handler and the draft preview handlers.

  <details><summary>⏳ Status pending</summary>

  Exponential CMS integration for Fresh 2 on Deno, for developers of Fresh sites that serve Exponential content: a middleware that puts a query function on ctx.state and tags every response with the purge tags of the answers it used, the webhook handler that ...

  or deno add npm:@exponentialcms/client npm:@exponentialcms/deno-fresh. Without an import map, import npm:@exponentialcms/deno-fresh directly.

  TypeScript

  </details>

- [exponentialcms-devtools](https://github.com/se7enxweb/exponentialcms-devtools) - Developer tools for the Exponential CMS TypeScript SDK, without a browser extension: a client middleware that records each request (cache tags, schema hash, request id, cache state, rate limit, error codes), an overlay ...

  <details><summary>⏳ Status pending</summary>

  Developer tools for the Exponential CMS TypeScript SDK, without a browser extension: a client middleware that records each request operation, document hash, status, duration, retries, cache tags, schema hash, request id, cache state, rate limit, GraphQL ...

  Peer dependency: @exponentialcms/client ^1.0.0 the client whose requests are recorded. Most apps install both as development dependencies npm i -D @exponentialcms/client @exponentialcms/devtools; install the devtools as a regular dependency only if a ...

  TypeScript

  </details>

- [exponentialcms-docusaurus](https://github.com/se7enxweb/exponentialcms-docusaurus) - Docusaurus 3 integration for the Exponential CMS: a plugin that loads content into global data, and an exporter that writes Markdown docs with escaped frontmatter and MDX-safe bodies, removing only files it wrote, after ...

  <details><summary>⏳ Status pending</summary>

  Docusaurus 3 integration for the Exponential CMS, for developers who publish Exponential content in a Docusaurus site: a plugin that loads content into global data, an exporter that writes content as Markdown docs with escaped frontmatter and MDX-safe bodies ...

  Peer dependencies: @exponentialcms/client, @exponentialcms/query and @exponentialcms/richtext ^1.0.0 required; @docusaurus/core ^3.0.0 optional: never imported; @exponentialcms/react ^1.0.0 and react 18 or later for the /react entry only optional; every ...

  TypeScript

  </details>

- [exponentialcms-edge](https://github.com/se7enxweb/exponentialcms-edge) - Edge runtime integration for the Exponential CMS (Cloudflare Workers, Vercel and Netlify edge functions, Deno Deploy): the webhook fetch handler, query answers cached in the Cache API by purge tag, and tag purges for ...

  <details><summary>⏳ Status pending</summary>

  Exponential on edge runtimes, for developers who serve an Exponential site from Cloudflare Workers, Vercel or Netlify edge functions or Deno Deploy, all on Web Request and Response: query answers cached in the Cache API with their purge tags, the webhook end ...

  @exponentialcms/client ^1.0.0 is a peer dependency: install it once, so your code and this package share one copy. Node.js 20 or later for tooling and tests; pnpm, Yarn, Bun and Deno (npm:@exponentialcms/edge) in installation.

  TypeScript

  </details>

- [exponentialcms-electron](https://github.com/se7enxweb/exponentialcms-electron) - Electron integration for the Exponential CMS: the client and its API key stay in the main process, renderers run named operations of an allow-list over IPC, and the key is stored encrypted with safeStorage.

  <details><summary>⏳ Status pending</summary>

  Electron integration for the Exponential CMS, for developers of desktop apps that show or edit Exponential content: the client, and with it the API key, stays in the main process.

  Peer dependencies: @exponentialcms/client ^1.0.0 (required) and electron 28 or later (optional: the package never imports it, its objects are typed structurally). Exponential 6.0 or later with the GraphQL API switched on. More: docs/installation.md.

  Every export with its full TSDoc and a type-checked example: docs/api-reference.md.

  TypeScript

  </details>

- [exponentialcms-eleventy](https://github.com/se7enxweb/exponentialcms-eleventy) - Eleventy 3 integration for the Exponential CMS: rich text and image filters, an async shortcode, global data, and collections for _data files built on a cursor walk that fails the build instead of publishing a partial ...

  <details><summary>⏳ Status pending</summary>

  Eleventy 3 integration for the Exponential CMS, for developers who build static sites from Exponential content: filters for rich text and images, an async shortcode, global data from queries, and collections for _data files that read every page with cursors ...

  Peer dependencies: @exponentialcms/client ^1.0.0, @exponentialcms/query ^1.0.0, @exponentialcms/richtext ^1.0.0, and @11ty/eleventy ^3.0.0 (optional: the package never imports it). Exponential 6.0 or later with the GraphQL API switched on.

  TypeScript

  </details>

- [exponentialcms-ember](https://github.com/se7enxweb/exponentialcms-ember) - Ember integration for the Exponential CMS: plain-function template helpers for rich text and images, a deduplicating, tag-invalidated store for route model hooks, and live invalidation over subscriptions.

  <details><summary>⏳ Status pending</summary>

  Ember (Octane, 4.5 and later, and 5) integration for the Exponential CMS: plain-function template helpers for rich text and images, a store for route model() hooks that sends one request for the same query and drops answers by their cache tags, and live ...

  No runtime dependencies of its own. Exponential 6.0.15 or later (main) with the GraphQL API switched on serves the queries and the links of a rich text field; live updates need its subscriptions (Server-Sent Events) switched on.

  TypeScript

  </details>

- [exponentialcms-expo](https://github.com/se7enxweb/exponentialcms-expo) - Expo and React Native bindings for the Exponential CMS: native rich text, image sources and secure-store auth (@exponentialcms/expo).

  <details><summary>⏳ Status pending</summary>

  Expo and React Native bindings for Exponential, for app developers who show its content in a phone app: rich text rendered with native components, an image component for image aliases, and the visitor's token in the secure store.

  Peer dependencies: react 18 or later, @exponentialcms/client ^1.0.0, @exponentialcms/richtext ^1.0.0. For useQuery, add @exponentialcms/react ^1.0.0 (optional, not a peer).

  New here? The 5-minute Hello World runs Exponential 6 in a container and puts a typed query on a page.

  TypeScript

  </details>

- [exponentialcms-forms](https://github.com/se7enxweb/exponentialcms-forms) - Forms of an Exponential site (information collection) for any front end: per-class form definitions, Zod and Valibot schemas generated from the content classes, validation by the kernel's own rules, submit with typed ...

  <details><summary>⏳ Status pending</summary>

  The forms of an Exponential site in any front end, for developers who build a React, Vue, Solid or Qwik front end (or a server handler) on top of an Exponential site.

  The server's validation is authoritative. The browser's check spares the visitor a round trip; the site checks every value again, decides what is spam and what is stored.

  No runtime dependencies. The Qwik adapter uses structural types and imports nothing of Qwik.

  TypeScript

  </details>

- [exponentialcms-gatsby](https://github.com/se7enxweb/exponentialcms-gatsby) - Gatsby 5 source plugin for the Exponential CMS: ExponentialContent nodes from a cursor walk that deletes nothing when it fails, explicit base types, and incremental builds through the plugin cache.

  <details><summary>⏳ Status pending</summary>

  A Gatsby 5 source plugin for the Exponential CMS, for developers who build Gatsby sites from Exponential content: every content below a node becomes an ExponentialContent node.

  Peer dependencies: @exponentialcms/client ^1.0.0 and @exponentialcms/query ^1.0.0 (required); gatsby ^5.0.0 (optional: never imported); @exponentialcms/react ^1.0.0, @exponentialcms/richtext ^1.0.0 and react 18 or later for the /react entry only (optional).

  TypeScript

  </details>

- [exponentialcms-layouts](https://github.com/se7enxweb/exponentialcms-layouts) - Exponential Layouts (the page builder of the Exponential CMS) in React, Vue, Svelte and Astro: a typed layout, zone and block model, a block registry, zone linking and cache tags; and a click-to-edit overlay that writes ...

  <details><summary>⏳ Status pending</summary>

  Exponential Layouts, the page builder of Exponential, for front ends written in React, Vue, Svelte or Astro: a typed layout, zone and block model read through the GraphQL API, a block component registry with a fallback, zone linking as the kernel defines it ...

  ./svelte and ./astro need no compiler from this package: copy the components of examples/.

  TypeScript

  </details>

- [exponentialcms-lit](https://github.com/se7enxweb/exponentialcms-lit) - Lit integration for the Exponential CMS: a reactive controller for queries that aborts on disconnect and drops stale answers, and rich text and image templates.

  <details><summary>⏳ Status pending</summary>

  Lit integration for the Exponential CMS, for developers who build web components on its GraphQL API: a reactive controller that runs a query for an element, aborts it when the element leaves the page and drops stale answers, and rich text and image templates.

  Peer dependencies: lit ^3.0.0, @exponentialcms/client ^1.0.0, @exponentialcms/richtext ^1.0.0. Exponential 6.0 or later with the GraphQL API switched on. More: docs/installation.md.

  New here? The 5-minute Hello World runs Exponential 6 in a container and puts a typed query on a page.

  TypeScript

  </details>

- [exponentialcms-mock](https://github.com/se7enxweb/exponentialcms-mock) - An in-memory mock of Exponential's GraphQL API for unit and end-to-end tests: real GraphQL execution against the site's schema, fixture and generated content, mutations, cache tags, persisted queries, keys, faults ...

  <details><summary>⏳ Status pending</summary>

  An in-memory mock of the GraphQL API of the Exponential CMS, for unit and end-to-end tests of apps and of the SDK packages. It runs real GraphQL (graphql-js) against the schema of a site, so a query that a real site refuses is refused here too, with the same ...

  A real site answers these only in Exponential 6.0.15 or later, and only where the site has switched the feature set on per siteaccess in rest.ini; the mock answers them only with its option of the same name, so a test can check both cases.

  TypeScript

  </details>

- [exponentialcms-next](https://github.com/se7enxweb/exponentialcms-next) - Next.js App Router integration for the Exponential CMS: revalidation by cache tags and draft previews (@exponentialcms/next).

  <details><summary>⏳ Status pending</summary>

  Next.js App Router integration for Exponential, for Next.js developers who build a site on its GraphQL API: pages that stay cached until the content they show changes (cache tags and the webhook route that revalidates them), draft previews for editors, and ...

  Peer dependencies: @exponentialcms/client ^1.0.0, @exponentialcms/react ^1.0.0 and @exponentialcms/richtext ^1.0.0 (the components), react 18 or later; Next.js 14 or later (it is not a dependency: you pass its functions in).

  TypeScript

  </details>

- [exponentialcms-node](https://github.com/se7enxweb/exponentialcms-node) - Node server integration for the Exponential CMS: the webhook route that drops cached pages on content changes, draft previews and CDN cache tags for Express, Fastify, Hono and NestJS, on shared raw-body and Web Request ...

  <details><summary>⏳ Status pending</summary>

  Node server integration for Exponential, the maintained PHP CMS, for developers of Node web servers that serve Exponential content: the webhook route that purges cached pages when content changes, draft previews for editors, and CDN cache tags on every page ...

  Peer dependency: @exponentialcms/client ^1.0.0. Bring your own framework: Express 4 or 5, Fastify 4 or 5, Hono 4, or NestJS 10 or 11 (none is imported, the types are structural). Exponential 6.0 or later with the GraphQL API and webhooks set up.

  TypeScript

  </details>

- [exponentialcms-nuxt](https://github.com/se7enxweb/exponentialcms-nuxt) - Nuxt integration for the Exponential CMS: query composable on useAsyncData and a tag index for the Nitro cache (@exponentialcms/nuxt).

  <details><summary>⏳ Status pending</summary>

  Nuxt integration for Exponential, for Nuxt developers who render Exponential content on their pages: a query composable on useAsyncData, a tag index for the Nitro cache, the webhook route that drops cached answers when content changes, and the rich text and ...

  Nuxt 3 or 4 with Nitro. Exponential 6.0.15 or later (main) with the GraphQL API switched on serves the queries.

  TypeScript

  </details>

- [exponentialcms-query](https://github.com/se7enxweb/exponentialcms-query) - A typed query builder for the Exponential CMS GraphQL API (@exponentialcms/query).

  <details><summary>⏳ Status pending</summary>

  A typed query builder for the GraphQL API of Exponential, the maintained PHP CMS. It writes the documents for a node, its children and subtree, and searches with filters and facets, always with variables, so a value from a visitor (a URL alias, a search text) ...

  No dependencies and no peer dependencies. To send the queries you need a GraphQL client; the examples use @exponentialcms/client 1.x (npm i @exponentialcms/client), but anything with a request(document, variables) method works (RequestClient).

  TypeScript

  </details>

- [exponentialcms-qwik](https://github.com/se7enxweb/exponentialcms-qwik) - Qwik City integration for the Exponential CMS: queries in routeLoader$ with the purge tags of the page, the webhook end point as onPost and the draft preview routes as onGet.

  <details><summary>⏳ Status pending</summary>

  Exponential CMS integration for Qwik City, for Qwik developers who build a site on its GraphQL API: queries in routeLoader$ that tag the page for the CDN and keep drafts private, the webhook end point as onPost, the draft preview routes as onGet, and the ...

  Peer dependencies: @exponentialcms/client ^1.0.0, @exponentialcms/richtext ^1.0.0 and @builder.io/qwik ^1.0.0 (for the components; CI tests 1.20). Qwik City 1.x for the routes. Exponential 6.0 or later with the GraphQL API switched on.

  TypeScript

  </details>

- [exponentialcms-react](https://github.com/se7enxweb/exponentialcms-react) - React bindings for the Exponential CMS: provider, query hook, rich text and image components (@exponentialcms/react).

  <details><summary>⏳ Status pending</summary>

  React bindings for Exponential, for React developers who build a site or an app on its GraphQL API: a provider for the client, a query hook, a rich text renderer that builds React elements (no HTML strings), and an image component for image aliases.

  Peer dependencies: react 18 or later (CI tests React 19), @exponentialcms/client ^1.0.0 and @exponentialcms/richtext ^1.0.0. Exponential 6.0 or later with the GraphQL API switched on; the field links of rich text needs Exponential 6.0.15 or later (main).

  TypeScript

  </details>

- [exponentialcms-react-router](https://github.com/se7enxweb/exponentialcms-react-router) - React Router 7 (framework mode) and Remix integration for the Exponential CMS: queries in loaders with the purge tags of the page, header merging for routes, the webhook action and the draft preview loaders.

  <details><summary>⏳ Status pending</summary>

  Exponential CMS integration for React Router 7 (framework mode) and Remix, for developers who render an Exponential site with them: queries in loaders that return the purge tags of the page as headers, header merging for the headers export of a route, the ...

  Peer dependencies: @exponentialcms/client ^1.0.0, @exponentialcms/react ^1.0.0 and @exponentialcms/richtext ^1.0.0 (the components), react 18 or later. React Router 7 or Remix 2 (not a dependency). Exponential 6.0 or later with the GraphQL API switched on.

  TypeScript

  </details>

- [exponentialcms-realtime](https://github.com/se7enxweb/exponentialcms-realtime) - Live updates for front ends of an Exponential site: one shared SSE or WebSocket connection per tab or per browser, resumed with Last-Event-ID, and cache-tag invalidation that refetches exactly the queries an event made ...

  <details><summary>⏳ Status pending</summary>

  Live updates for front ends of an Exponential site. When an editor publishes, moves, hides or trashes content, every open page refetches exactly the queries that showed it, and nothing else.

  No runtime dependencies. The TanStack Query, SWR, Next.js, Nuxt and SvelteKit adapters take the framework's functions as arguments and import nothing from it.

  Exponential 6.0.15 or later (main) with the GraphQL API switched on in the siteaccess.

  TypeScript

  </details>

- [exponentialcms-richtext](https://github.com/se7enxweb/exponentialcms-richtext) - The rich text of the Exponential CMS as a typed tree, rendered to HTML, text or Markdown (@exponentialcms/richtext).

  <details><summary>⏳ Status pending</summary>

  The rich text of Exponential (the datatype ezxmltext) as a typed tree, and renderers to safe HTML, Markdown and plain text, with your own links, embeds and custom tags.

  No peer dependencies and no runtime dependencies. It reads the xml (and optionally links) of a RichText field, which any GraphQL client can fetch; @exponentialcms/client is the usual one.

  No site at hand? npm run build && npm run examples runs 13 examples on sample stored documents.

  TypeScript

  </details>

- [exponentialcms-solid](https://github.com/se7enxweb/exponentialcms-solid) - SolidJS and SolidStart integration for the Exponential CMS: a query resource that aborts stale requests and exposes cache tags, webhook and preview routes, cache-tag headers for server functions, and safe rich text and ...

  <details><summary>⏳ Status pending</summary>

  SolidJS and SolidStart integration for the Exponential CMS, for Solid developers who build a site on its GraphQL API: a query resource that aborts stale requests and exposes the cache tags of its answer, the webhook and preview routes of SolidStart, cache-tag ...

  Peer dependencies: solid-js ^1.8.0, @exponentialcms/client ^1.0.0, @exponentialcms/richtext ^1.0.0. SolidStart 1.x for the routes (not a dependency: the types are structural). Exponential 6.0 or later with the GraphQL API switched on.

  TypeScript

  </details>

- [exponentialcms-sveltekit](https://github.com/se7enxweb/exponentialcms-sveltekit) - SvelteKit integration for the Exponential CMS: queries in load functions with the page's purge tags, the webhook route and draft previews (@exponentialcms/sveltekit).

  <details><summary>⏳ Status pending</summary>

  SvelteKit integration for the Exponential CMS, for developers who build a SvelteKit 2 site on Exponential's GraphQL API: queries in load functions with SvelteKit's fetch and the purge tags of the page in one header, the webhook route that drops cached pages ...

  SvelteKit itself is not a dependency: the hooks and routes take structural types that accept SvelteKit 2's own.

  TypeScript

  </details>

- [exponentialcms-tauri](https://github.com/se7enxweb/exponentialcms-tauri) - Tauri integration for the Exponential CMS: the web view's client sends requests through a Tauri command that adds the API key from the OS keyring on the Rust side, so the key never reaches the web view.

  <details><summary>⏳ Status pending</summary>

  Tauri integration for the Exponential CMS, for developers of desktop apps that show Exponential content: the web view's client sends its requests through a Tauri command, and the command, on the Rust side, adds the API key from the OS keyring.

  Peer dependencies: @exponentialcms/client ^1.0.0 (required) and @tauri-apps/api ^2.0.0 (optional: the package never imports it, invoke is typed structurally). The Rust side needs Tauri 2. Exponential 6.0 or later with the GraphQL API switched on.

  TypeScript

  </details>

- [exponentialcms-vitepress](https://github.com/se7enxweb/exponentialcms-vitepress) - VitePress integration for the Exponential CMS: data loaders for *.data.ts files and dynamic route paths with rich text as Markdown that VitePress's Vue compiler cannot misread, built on a cursor walk that fails the ...

  <details><summary>⏳ Status pending</summary>

  VitePress integration for the Exponential CMS, for developers who build documentation or content sites from Exponential: a data loader for *.data.ts files and the routes of (slug).paths.ts files, with rich text as Markdown that VitePress cannot compile as a ...

  Peer dependencies: @exponentialcms/client ^1.0.0, @exponentialcms/query ^1.0.0, @exponentialcms/richtext ^1.0.0; vitepress ^1.0.0 and vue ^3.4.0 are optional (the root entry imports neither; the /vue entry needs vue, which every VitePress site has).

  TypeScript

  </details>

- [exponentialcms-vue](https://github.com/se7enxweb/exponentialcms-vue) - Vue 3 integration for the Exponential CMS: a plugin that provides the client, a query composable that follows reactive variables and drops stale answers, and rich text and image components built with render functions.

  <details><summary>⏳ Status pending</summary>

  Vue 3 integration for the Exponential CMS: a plugin that gives the client to the app, a query composable that follows reactive variables, aborts the request before and drops stale answers, and rich text and image components built with render functions.

  The package has no runtime dependencies of its own. Exponential 6.0.15 or later (main) with the GraphQL API switched on serves the queries; the links of a rich text field need that version too.

  TypeScript

  </details>

- [exponentialcms-web-components](https://github.com/se7enxweb/exponentialcms-web-components) - Framework-free custom elements for the Exponential CMS: fills a template with the text of a node, renders rich text safely and renders an image alias.

  <details><summary>⏳ Status pending</summary>

  Framework-free custom elements for the Exponential CMS, for anyone who wants content of an Exponential site in a page without a framework (or inside any framework): loads a node and fills a template of yours with its text, renders rich text safely, and ...

  Peer dependencies: @exponentialcms/client ^1.0.0, @exponentialcms/query ^1.0.0, @exponentialcms/richtext ^1.0.0. Exponential 6.0 or later with the GraphQL API switched on and CORS open for your origin. More: docs/installation.md.

  TypeScript

  </details>

- [exponentialcms-write](https://github.com/se7enxweb/exponentialcms-write) - Typed mutations of the Exponential CMS GraphQL API (@exponentialcms/write).

  <details><summary>⏳ Status pending</summary>

  The typed mutations of the GraphQL API of Exponential, the maintained PHP CMS: create content, write new versions, translate, publish drafts, make preview tokens and read drafts with them, move, hide, reveal, add locations, change sections and object states ...

  Every mutation runs the kernel's own operations under the policies of the user the request signs in as, with the workflows that hang on them: an approval answers PENDING, a workflow that cancels answers CANCELLED. Nothing here gets around a permission.

  TypeScript

  </details>

## Installers and tooling

Tools to install, upgrade and run Exponential: the one-command installer, Composer installers and plugins, the App Store and package registry, xne for verified upgrades, static site publishing and the in-browser developer workbench.

- [code-style](https://github.com/se7enxweb/code-style) - This package contains Ibexa Coding Standards which are aimed to include plugins for code style tools, plugins for CI, IDE settings, Git hooks, GitHub templates related to contributions, etc.

  <details><summary>⏳ Status pending</summary>

  This package doesn't follow strict SemVer BC promise due to maintenance reasons. Backward compatibility is guaranteed within a single minor release, instead of a major one.

  This ensures that composer will install v2.2.* patch releases only. Minor releases might receive configuration updates either needed by Ibexa DXP packages or other changes forced by PHP CS Fixer package itself.

  Composer: `ibexa/code-style` · PHP )=7.4 · License: (GPL-2.0-only or proprietary) · PHP · Fork of `ibexa/code-style`

  </details>

- [composer-authstore-plugin](https://github.com/se7enxweb/composer-authstore-plugin) - The AuthStore plugin gives you the ability to store the credentials in a separate file. That way you do not need to enter your credentials every time you run composer.

  <details><summary>⏳ Status pending</summary>

  Last year I was working on a PR for Composer which up to now is not merged in master. Kudos to Manuel Lemos from phpclasses.org for pointing out that the new Plugin API of Composer might help to apply the PR without patching Composer.

  { "config": { "basic-auth": { "satis.loc": { "username": "myusername", "password": "mypassword" } } } }

  Composer: `bitexpert/composer-authstore-plugin` · License: Apache-2.0 · PHP · Fork of `lolautruche/composer-authstore-plugin`

  </details>

- [exp_app_market](https://github.com/se7enxweb/exp_app_market) - The app market of Exponential: paid and free apps from partners, licenses, warranty, support and guarantees, payouts.

  <details><summary>✅ Officially Supported</summary>

  The paid side of the Exponential App Store, for the store sites only (appstore.exponential.earth for Exponential Partners, appstore.se7enx.com for 7x Partners). Every other site runs expappstore to browse and install; the registry is exppackageregistry.

  Composer: `se7enxweb/exp_app_market` · PHP )=7.4 · License: GPL-2.0-or-later · PHP

  </details>

- [exp_app_store](https://github.com/se7enxweb/exp_app_store) - The App Store of Exponential: find, install, update and roll back apps on every node, from the administration.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  The App Store tab of the Exponential administration: find apps for Exponential, see what the site has installed and what has an update, and install, update and roll back apps on every node of the site.

  The pages are built from the administration's shared components and tokens (light and dark mode, every admin design), with no inline CSS or script.

  Composer: `se7enxweb/exp_app_store` · PHP )=7.4 · License: GPL-2.0-or-later · PHP

  </details>

- [exp_code](https://github.com/se7enxweb/exp_code) - Exponential Code: a browser workbench for an Exponential installation's templates, settings and extensions.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  The code and template workbench of the Exponential administration, at visual/code, visual/templatelist and visual/templateedit/ : an explorer over several workspace roots, tabs, the Monaco editor (CodeMirror 6 on touch screens), a command palette, drafts per ...

  Composer: `se7enxweb/exp_code` · PHP )=8.0 · License: GPL-2.0-or-later · PHP

  </details>

- [exp_package_registry](https://github.com/se7enxweb/exp_package_registry) - Exponential package registry: a Packagist port with Composer v2 metadata, signed dist zips, private packages by license key, REST/GraphQL APIs, a web front and a CI hook per release.

  <details><summary>✅ Officially Supported</summary>

  The Exponential package registry: a Composer repository with a web front, ported from Packagist to an Exponential extension. It runs packages.exponential.earth and, with the same code, packages.se7enx.com.

  Then set (Registry) PublicURL and (Storage) DataDir (outside the web root) in settings/override/exppackageregistry.ini.append.php, and the vhost rules of doc/hosting.md.

  GNU General Public License v2.0 (or any later version). The version normalization follows composer/semver and the metadata minification composer/metadata-minifier (both MIT).

  Composer: `se7enxweb/exp_package_registry` · PHP )=8.0 · License: GPL-2.0-or-later · PHP

  </details>

- [exponential-basic-composer-installer](https://github.com/se7enxweb/exponential-basic-composer-installer) - Public Forked from se7enxweb/exponential-legacy-installer A custom composer installer for Exponential Basic (psudo legacy) extensions based on Netgen Software. An experiment.

  <details><summary>⏳ Status pending</summary>

  No package metadata.

  </details>

- [exponential-installer](https://github.com/se7enxweb/exponential-installer) - The one Internet network aware command to install Exponential. Quickstart by default. Works fast in minutes!

  <details><summary>⏳ Status pending</summary>

  One command to install Exponential: install, log in, go live.

  On a terminal you get five seconds to choose something else: Quickstart / Custom install / Pick a recipe / Plan only. Without a terminal, or with --yes, quickstart runs.

  Composer: `se7enxweb/exponential-installer` · PHP )=8.1 · License: GPL-2.0-or-later · PHP

  </details>

- [exponential-legacy-installer](https://github.com/se7enxweb/exponential-legacy-installer) - A custom composer installer for Exponential extensions based on Netgen Software.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  This installer lets you install extensions for Exponential (4.x) with Composer.

  It also helps you install Exponential (4.x) itself, by not deleting your settings and custom code when you upgrade to a new release.

  Nothing changes for existing extensions, and extensions of either type install side by side in the same project. An extension that declares exponential-extension must require se7enxweb/exponential-legacy-installer: ^2.2.6: an older installer or ...

  Composer: `se7enxweb/exponential-legacy-installer` · PHP ^7.4 or ^8.0 or ^8.1 or ^8.2 · License: GPL-2.0 · PHP · Fork of `netgen/ezpublish-legacy-installer`

  </details>

- [exponential-static-publish-integration-test](https://github.com/se7enxweb/exponential-static-publish-integration-test) - Fixture repository for the opt-in GitHub integration tests of Exponential static publishing. Changed by the tests; not a site.

  <details><summary>⏳ Status pending</summary>

  A fixture repository for the opt-in GitHub integration tests of Exponential static publishing (tests/tests/kernel/classes/staticpublish/expStaticGitHubTest.php).

  It is not a site and may be changed by the tests at any time.

  HTML

  </details>

- [exponential-static-site-starter](https://github.com/se7enxweb/exponential-static-site-starter) - Template: build a static copy of an Exponential site with GitHub Actions and host it free on GitHub Pages.

  <details><summary>⏳ Status pending</summary>

  Put a free, fast, static copy of an Exponential site on GitHub Pages, built by GitHub Actions on every push. Editors keep working in Exponential; the public site is plain HTML pages and files, with no PHP and no database behind them.

  This repository is a template. Click Use this template, add your site, switch Pages to GitHub Actions and push.

  Everything in site/ is copied over the Exponential installation before the build. Large databases and storage belong in Git LFS; the checkout fetches LFS files.

  Shell

  </details>

- [ezplatform-code-style](https://github.com/se7enxweb/ezplatform-code-style) - This package contains Ibexa Coding Standards which are aimed to include plugins for code style tools, plugins for CI, IDE settings, Git hooks, GitHub templates related to contributions, etc.

  <details><summary>⏳ Status pending</summary>

  See FAQ for common questions about contributing to Ibexa-related packages.

  Composer: `se7enxweb/ezplatform-code-style` · PHP )=7.1 · License: (GPL-2.0-or-later) · PHP · Fork of `ezsystems/ezplatform-code-style`

  </details>

- [ezpublish-legacy-installer](https://github.com/se7enxweb/ezpublish-legacy-installer) - Not inteaded to be used directly by end users. This is a custom composer installer for Exponential extensions.

  <details><summary>⏳ Status pending</summary>

  This installer lets you install extensions for Exponential (4.x) with Composer.

  It also helps you install Exponential (4.x) itself, by not deleting your settings and custom code when you upgrade to a new release.

  Then run PHP composer.phar install (assuming you have already properly installed Composer of course :wink:).

  Composer: `se7enxweb/ezpublish-legacy-installer` · PHP ^5.4 or ^7.0 or ^8.1 · License: GPL-2.0 · PHP · Fork of `ezsystems/ezpublish-legacy-installer`

  </details>

- [ezpublish5universalinstaller](https://github.com/se7enxweb/ezpublish5universalinstaller) - A collection of tools to create deployment scripts for eZPublish5 / eZPlatform.

  <details><summary>⏳ Status pending</summary>

  Composer: `kaliop/ezpublish5universalinstaller` · License: GPL-2.0 · PHP · Fork of `kaliop-uk/ezpublish5universalinstaller`

  </details>

- [ezupdate](https://github.com/se7enxweb/ezupdate) - Exponential websites security and feature support require Composer based installations require regular updates to stay current and stable.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  The package manager for Exponential: Composer, packagist.org, your extensions and your package servers, in the admin and on the command line.

  An Exponential installation is a few dozen Composer packages, a few dozen extension directories and a handful of settings that decide which of them run.

  The pages adapt to the room they get: between the admin's two side panels each package becomes a card (narrow layout).

  Composer: `se7enxweb/ezupdate` · PHP )=7.4 · License: GPL-2.0-or-later · PHP

  </details>

- [ezxmlinstaller](https://github.com/se7enxweb/ezxmlinstaller) - The eZ XML Installer extension is a plattform to define proccesses for Exponential and execute them.

  <details><summary>☑️ Officially Approved</summary>

  The eZ XML Installer extension is a plattform to define proccesses for Exponential and execute them. Proccesses will be defined in XML. The XML can be provided as completed XML or as Exponential Template.

  The current version of eZ XML Installer is 0.0.1. You can find details about changes for this version in doc/changelogs/

  Composer: `se7enxweb/ezxmlinstaller-ls` · License: GPL-2.0 · PHP · Fork of `ezsystems/ezxmlinstaller`

  </details>

- [flex](https://github.com/se7enxweb/flex) - Composer plugin for 7x Symfony (v5.4++).

  <details><summary>⏳ Status pending</summary>

  Symfony Flex helps developers create Symfony applications, from the most simple micro-style projects to the more complex ones with dozens of dependencies.

  Composer: `se7enxweb/symfony-flex` · PHP )=8.0 · License: MIT · PHP · Fork of `symfony/flex`

  </details>

- [flex-test](https://github.com/se7enxweb/flex-test) - Repository of the flex-test project.

  <details><summary>⏳ Status pending</summary>

  Composer: `crevillo/flex-test` · PHP ^7.4 or ^8.0 · License: TTL-2.0 · PHP · Fork of `crevillo/flex-test`

  </details>

- [ibexa-recipes](https://github.com/se7enxweb/ibexa-recipes) - Here is the repository for ibexa/ and ezsystems/ packages. In order to use the recipes, configure your project with flex.ibexa.co server:.

  <details><summary>⏳ Status pending</summary>

  A - Ibexa Business Use License Agreement Ibexa BUL, version 2.4 or later versions as license terms may be updated from time to time Ibexa BUL is granted by having a valid Ibexa DXP formerly eZ Platform Enterprise subscription, as described at: For the full ...

  Twig · Fork of `ibexa/recipes`

  </details>

- [installers](https://github.com/se7enxweb/installers) - A Multi-Framework Composer Library Installer.

  <details><summary>⏳ Status pending</summary>

  This is for PHP package authors to require in their composer.json. It will install their package to the correct location based on the specified package type.

  The goal of Installers is to be a simple package type to install path map. Users can also customize the install path per package and package authors can modify the package name upon installing.

  Installers isn't intended on replacing all custom installers. If your package requires special installation handling then by all means, create a custom installer to handle it.

  Composer: `composer/installers` · PHP ^7.2 or ^8.0 · License: MIT · PHP · Fork of `composer/installers`

  </details>

- [netgen-git-hooks](https://github.com/se7enxweb/netgen-git-hooks) - Various Git hooks used by Netgen websites.

  <details><summary>⏳ Status pending</summary>

  Composer: `netgen/git-hooks` · PHP ^8.1 · License: MIT · PHP · Fork of `netgen/git-hooks`

  </details>

- [netgen-recipes](https://github.com/se7enxweb/netgen-recipes) - Repository.

  <details><summary>⏳ Status pending</summary>

  This repo holds all Symfony Flex recipes which can't be put into the official symfony/recipes-contrib repo because of incompatible license like GPL.

  Makefile · Fork of `netgen/recipes`

  </details>

- [ocinstaller](https://github.com/se7enxweb/ocinstaller) - Repository of the ocinstaller project.

  <details><summary>⏳ Status pending</summary>

  Composer: `opencontent/ocinstaller` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocinstaller`

  </details>

- [opencontent-project-installer](https://github.com/se7enxweb/opencontent-project-installer) - Composer installer per progetti Opencontent.

  <details><summary>⏳ Status pending</summary>

  Composer: `opencontent/opencontent-project-installer` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/opencontent-project-installer`

  </details>

- [platform-legacy-installer-bundle](https://github.com/se7enxweb/platform-legacy-installer-bundle) - Repository of the platform-legacy-installer-bundle project.

  <details><summary>⏳ Status pending</summary>

  Composer: `crevillo/ezplatform-legacy-installer-bundle` · License: GPL-2.0 · PHP · Fork of `crevillo/platform-legacy-installer-bundle`

  </details>

- [post-install](https://github.com/se7enxweb/post-install) - This source code is available separately under the following licenses:.

  <details><summary>⏳ Status pending</summary>

  A - Ibexa Business Use License Agreement Ibexa BUL, version 2.4 or later versions as license terms may be updated from time to time Ibexa BUL is granted by having a valid Ibexa DXP formerly eZ Platform Enterprise subscription, as described at: For the full ...

  Composer: `ibexa/post-install` · PHP )=8.3 · License: proprietary · PHP · Fork of `ibexa/post-install`

  </details>

- [satis](https://github.com/se7enxweb/satis) - Simple static Composer repository generator - For a full private Composer repo use Private Packagist.

  <details><summary>⏳ Status pending</summary>

  Satis is a tool that allows PHP developers to create a private package repository for their projects' dependencies. It provides increased control over package distribution, improved security, and faster package installations, by creating a static Composer ...

  Satis requires a recent PHP version, it does not run with unsupported PHP versions. Check the composer.json file for details.

  If you choose to archive packages as part of your build, over time you can be left with useless files. With the purge command, you can delete these files.

  Composer: `composer/satis` · PHP ^8.1 · License: MIT · PHP · Fork of `composer/satis`

  </details>

- [sdc_pusher](https://github.com/se7enxweb/sdc_pusher) - Repository of the sdc_pusher project.

  <details><summary>⏳ Status pending</summary>

  PHP

  </details>

- [sevenx-recipes](https://github.com/se7enxweb/sevenx-recipes) - Repository for use with Exponential Platform DXP.

  <details><summary>⏳ Status pending</summary>

  PHP

  </details>

- [site-installer-bundle](https://github.com/se7enxweb/site-installer-bundle) - This bundle installs various Netgen Site projects.

  <details><summary>⏳ Status pending</summary>

  Composer: `netgen/site-installer-bundle` · PHP ^8.1 · License: GPL-2.0-only · PHP · Fork of `netgen/site-installer-bundle`

  </details>

- [xne](https://github.com/se7enxweb/xne) - (Exponential Network): safe, verified upgrades for Exponential installs. Detect, plan, verified backup, upgrade and automatic rollback on Linux, macOS and Windows, in pure PHP.

  <details><summary>⏳ Status pending</summary>

  An upgrade by hand is a list of risky steps: pull the code, copy files, run SQL update files, pick the right update scripts, wipe caches, and hope. When step four fails at midnight, nobody has a clean way back.

  xne (product name Exponential Network) turns that into one command. It looks at the install, plans the upgrade, makes a verified backup, upgrades files, libraries and database, checks the result, and when any step fails it rolls everything back by itself.

  Composer: `se7enxweb/xne` · PHP )=7.4 · License: GPL-2.0-or-later · PHP

  </details>

## Documentation and community

The documentation sites, books, the project portals and community repositories. Start with the manuals at doc.exponential.earth and the packages shared by the community at share.exponential.earth.

- [api.exponential.earth](https://github.com/se7enxweb/api.exponential.earth) - Exponential CMS PHP API documentation portal — Doxygen-generated class reference for LS, NS, and Basic editions.

  <details><summary>⏳ Status pending</summary>

  This repository contains the build infrastructure, web frontend and configuration for generating and serving three separate Doxygen documentation sets from the Exponential CMS source repositories.

  Download archives (.tar.gz and .zip) are generated automatically and served from /trunk/.

  Build logs are written to build/log/doxygen-{,ns-,basic-}build.log and warnings to build/log/doxygen-{,ns-,basic-}warnings.log.

  PHP

  </details>

- [Book-Building-An-eZPublish-Site](https://github.com/se7enxweb/Book-Building-An-eZPublish-Site) - The Book, "Building a Exponential Site" is a valuable eZ Book published about Exponential was released under the GNU Free Documentation License GFDL.

  <details><summary>⏳ Status pending</summary>

  The original authors and publisher of the book were ez.no and have given 7x the freedom via original document license assignment to release their work again as a GNU Free Documentation Licensed Book in 2024.

  Permission is granted to copy, distribute and/or modify this document under the terms of the GNU Free Documentation License, Version 1.3 or any later version

  published by the Free Software Foundation; with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts.

  No package metadata.

  </details>

- [Book-eZPublish-Basics-GuideBook](https://github.com/se7enxweb/Book-eZPublish-Basics-GuideBook) - The Mini Book, "Exponential Basics (Guide)" is a valuable eZ Book published about Exponential was released under the GNU Free Documentation License GFDL.

  <details><summary>⏳ Status pending</summary>

  No package metadata.

  </details>

- [Book-Learning-eZPublish](https://github.com/se7enxweb/Book-Learning-eZPublish) - The Book, "Learning Exponential" was the first book published about eZ Publish. Features 100% Compatible with Exponential! Now Released under the GNU Free Documentation License GFDL.

  <details><summary>⏳ Status pending</summary>

  This file is part of Learning Exponential 3 Book first published By Packt Publishing on April 30, 2004 and later re-licensed as GNU FDL on April 29, 2024 by Graham Brookins @ 7x who is continuing the distribution and development of Exponential 6 which is ...

  Edit the Microsoft Word source of the book to reach your own goals!

  Edit the Book Using Libre Office source of the book to reach your own goals!

  The original authors and publisher of the book have given 7x their written consent to release their work as a GNU Free Documentation Licensed Book in 2024.

  No package metadata.

  </details>

- [deprecated.ezpublish.packages.ezpublish.one](https://github.com/se7enxweb/deprecated.ezpublish.packages.ezpublish.one) - Deprecated package service packages for Exponential Setup Wizard Installer Site Packages for Exponential v3.x - 5.x.

  <details><summary>⏳ Status pending</summary>

  The packages provided are required by Exponential 6 / Exponential CMS

  No package metadata.

  </details>

- [doc.core.exponential.earth](https://github.com/se7enxweb/doc.core.exponential.earth) - Official Exponential Core (Legacy 6.x) Documentation hosted at:.

  <details><summary>⏳ Status pending</summary>

  This repository provides a complete and accurate mirror static html of the website for the 3.x - 3. 4 era

  The complete license agreement is included in the LICENSE.md file.

  Permission is granted to copy, distribute and/or modify this document under the terms of the GNU Free Documentation License,Version 1.2 or any later version published by the Free Soft- ware Foundation; with no Invariant Sections, no Front-Cover Texts, and no ...

  HTML

  </details>

- [doc.exponential.earth](https://github.com/se7enxweb/doc.exponential.earth) - Official Exponential Platform (Exponential 6.x + Exponential Platform) Documentation hosted at:.

  <details><summary>⏳ Status pending</summary>

  No package metadata.

  </details>

- [doc.sdk.exponential.earth](https://github.com/se7enxweb/doc.sdk.exponential.earth) - Official Exponential SDK (Legacy 6.x) Documentation hosted at:.

  <details><summary>⏳ Status pending</summary>

  This repository provides a complete and accurate mirror static html of the website mini site documentation for the 3.0 - 3.3 era

  The complete license agreement is included in the LICENSE.md file.

  Permission is granted to copy, distribute and/or modify this document under the terms of the GNU Free Documentation License,Version 1.2 or any later version published by the Free Soft- ware Foundation; with no Invariant Sections, no Front-Cover Texts, and no ...

  HTML

  </details>

- [exp_doc](https://github.com/se7enxweb/exp_doc) - Exponential documentation site: content classes, import of the static docs, Classic (doc2025) and Modern (doc2026) designs.

  <details><summary>⏳ Status pending</summary>

  The Exponential documentation site as an Exponential site: the static documentation export  imported into content classes made for documentation, shown in two designs.

  Every class has a metadata attribute in the Meta category. - The import. extension/expdoc/bin/php/doc-import-pages.php (or ./console exp:doc:import) runs the static import of expstatichtmlimports with the documentation's type, --doc-html, and its rules ...

  Composer: `se7enxweb/exp_doc` · PHP )=7.4 · License: GPL-2.0-or-later · Smarty

  </details>

- [exponential-community](https://github.com/se7enxweb/exponential-community) - Project - Report an issue you see today! Join the discussions!

  <details><summary>⏳ Status pending</summary>

  See an issue with our project, websites or other more specific issue?

  Report your issues today here within this GitHub Project Issue Tracker!

  While we prefer to keep discussions more publicly on share.exponential.earth, feel free to post your questions in the discussion forums here on GitHub.

  As always the Exponential Open Source Enterprise CMS Project is supported and maintained by 7x.

  No package metadata.

  </details>

- [exponential-demo-site-static](https://github.com/se7enxweb/exponential-demo-site-static) - Static copy of the Exponential demo site on GitHub Pages, built with Exponential static publishing (coming soon).

  <details><summary>⏳ Status pending</summary>

  This repository holds a static copy of a website, published with Exponential static publishing. The content is edited in Exponential; every file here is written by a build, so changes made here are replaced by the next publish.

  HTML

  </details>

- [ezpedia.exponential.earth](https://github.com/se7enxweb/ezpedia.exponential.earth) - Exponential - Family of CMSs - Exponential Project Wiki Website Portal.

  <details><summary>⏳ Status pending</summary>

  No package metadata.

  </details>

- [projects.exponential.earth](https://github.com/se7enxweb/projects.exponential.earth) - Exponential - Family of CMSs - PHP Projects Forge Portal.

  <details><summary>⏳ Status pending</summary>

  No package metadata.

  </details>

- [share.exponential.earth](https://github.com/se7enxweb/share.exponential.earth) - Exponential - Family of CMSs - Share Exponential! Portal.

  <details><summary>⏳ Status pending</summary>

  No package metadata.

  </details>

## Extensions

Extensions add features to an Exponential installation: datatypes, workflows, template operators, modules and designs. They install with Composer, from the App Store in the admin, or as a package. The sections below group them by area.

### Site packages and site projects

Site packages install a complete site with content classes, content and design through the setup wizard or the installer, and site projects are complete sites built on Exponential.

- [cjw_multisite-ezpackage](https://github.com/se7enxweb/cjw_multisite-ezpackage) - Exponential : CJW : Site Installer packages : CJW MultiSite is The Offical Design of CJW Network / JAC Systems for Exponential 6.0.15+ : Site Content Packages and SiteAccess Configuration.

  <details><summary>⏳ Status pending</summary>

  The source of CJW Multisite, the starter site package of the CJW Themes Jumper design (design starter) for Exponential: one folder per package, unpacked.

  Each folder has a package.xml (name, version, dependencies, install items), a documents/LICENCE and the files the package installs.

  Without the extension the install logs the missing files and the site has no design.

  PHP

  </details>

- [clone.digg.one](https://github.com/se7enxweb/clone.digg.one) - The 7x DiggClone Project now provides a working clone of the next generation social news website digg.one which is powered by the Linux (OS) + PHP (Language) + MySQL (Database) + Exponential 6 (CMS Application) under ...

  <details><summary>⏳ Status pending</summary>

  Exponential has made it beyond it's end of life in 2021 and survived. Current releases are primarily aimed at easing the requirements to support current versions of the PHP language like PHP 8.2 and 8.3.

  Exponential with a full complement of all popular and available PHP extensions installed like SQLite3 users no longer require a dedicated database server anymore with Exponential 6.

  Composer: `se7enxweb/clone.digg.one` · PHP ^7.4 or ^8.1 · License: GPL-2.0-or-later · PHP

  </details>

- [clone.hackerNewsDelta.com](https://github.com/se7enxweb/clone.hackerNewsDelta.com) - HackerNewsClone is a diggClone based project to produce a re-useable, easyly installable website package.

  <details><summary>⏳ Status pending</summary>

  Exponential has made it beyond it's end of life in 2021 and survived. Current releases are primarily aimed at easing the requirements to support current versions of the PHP language like PHP 8.2 and 8.3.

  Exponential with a full complement of all popular and available PHP extensions installed like SQLite3 users no longer require a dedicated database server anymore with Exponential 6.

  Composer: `se7enxweb/sevenx_hacker-news-delta-clone` · PHP ^7.4 or ^8.1 · License: GPL-2.0-or-later · JavaScript

  </details>

- [exp_app_market-ezpackage](https://github.com/se7enxweb/exp_app_market-ezpackage) - Exponential package of exp_app_market.

  <details><summary>⏳ Status pending</summary>

  The Exponential package (.ezpkg) of se7enxweb/expappmarket, the App Market (paid apps) of the store sites, for sites installed from packages (the setup wizard, the package servers).

  The payload follows the extension: every release of expappmarket updates this repository in the same step. The payload is the v1.0.3 release tag tree of expappmarket.

  PHP

  </details>

- [exp_app_store-ezpackage](https://github.com/se7enxweb/exp_app_store-ezpackage) - The Exponential package (.ezpkg) of the exp_app_store extension.

  <details><summary>⏳ Status pending</summary>

  The Exponential package (.ezpkg) of se7enxweb/expappstore, the App Store of the administration, for sites installed from packages (the setup wizard, the package servers).

  The payload follows the extension: every release of expappstore updates this repository in the same step. The payload is the v1.1.7 release tag tree of expappstore.

  PHP

  </details>

- [ezdemo](https://github.com/se7enxweb/ezdemo) - (READ-ONLY) Subtree split from se7enxweb/ezdemo-ezpackage, for everyone to use via composer installation tool.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Composer: `se7enxweb/ezdemo` · License: GPL-2.0-or-later · Smarty · Fork of `ezsystems/ezdemo-ls-extension`

  </details>

- [ezpaypal-ezpackage](https://github.com/se7enxweb/ezpaypal-ezpackage) - Exponential eZ PayPal eCommerce Solution Package : The ezpaypal Extension and Package Configuration. We Wecome Your Change Requests, File an issue today!

  <details><summary>⏳ Status pending</summary>

  This is the basic structure of a repository containing the build structure of an example extension package this one just happens to be programed in package xml data to install ezpaypal v1.2.0 (stable).

  This repository is shared under the GNU GPL v2 (or later version) the same terms as the ezpaypal extension it provides.

  PHP

  </details>

- [ezwebin](https://github.com/se7enxweb/ezwebin) - (READ-ONLY) Subtree split from se7enxweb/ezwebin-ezpackage, for everyone to use via composer installation tool.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Composer: `se7enxweb/ezwebin` · License: GPL-2.0-or-later · Smarty · Fork of `ezsystems/ezwebin-ls-extension`

  </details>

- [plain_site-ezpackage](https://github.com/se7enxweb/plain_site-ezpackage) - Source of the Plain site package (plain_site) for Exponential.

  <details><summary>⏳ Status pending</summary>

  The source of Plain site, the stripped site package of Exponential: one folder per package, unpacked. The setup wizard, the kickstarter and exp:install download the built archive (.ezpkg) from the package server, exponential.packages.exponential.earth; this ...

  The package is built and tested for Exponential 6.0.15. It was written by eZ Systems (vendor "eZ systems", package format 3.8.0, version 1.1-2) and is kept here with its original files, headers and license.

  PHP

  </details>

- [sevenx-ezpackage](https://github.com/se7enxweb/sevenx-ezpackage) - Exponential : 7x : Site Installer packages : 7x MultiSite is The Offical Default Design of Exponential 6.0.15+ : Site Package + Extensions and Package Configuration. We Wecome Your Change Requests, File an issue today!

  <details><summary>⏳ Status pending</summary>

  The source of the 7x site packages of Exponential: one folder per package, unpacked. The setup wizard, the kickstarter and exp:install download the built archives (.ezpkg) from the package server, exponential.packages.exponential.earth; this repository is ...

  Each folder has a package.xml (name, version, dependencies, install items), a documents/LICENCE and the files the package installs.

  PHP

  </details>

- [sevenx_digg](https://github.com/se7enxweb/sevenx_digg) - A implementation of a limited digg v2 PHP js end user features implementation of user submitted content for a popular news web platform.

  <details><summary>🤝 Official Community Project</summary>

  This extension is a simple Exponential Platform (Legacy) kernel datatype (based on ezoption default datatype) to provide a simple feature it allows for the default options required for boolean voting using the Exponential core Information Collection System ...

  With this kernel datatype override installed and enabled you can finally use this as a object attribute for displaying a vote and vote count features on the webpage.

  Composer: `se7enxweb/sevenx_digg` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP

  </details>

- [sevenx_diggclone](https://github.com/se7enxweb/sevenx_diggclone) - 7x Digg Clone Project to provide a working clone of the digg.one website for others to build a network of similar website platform to syndicate databetween each.

  <details><summary>🤝 Official Community Project</summary>

  This extension is a simple Exponential Platform (Legacy) kernel datatype (based on ezoption default datatype) to provide a simple feature it allows for the default options required for boolean voting using the Exponential core Information Collection System ...

  With this kernel datatype override installed and enabled you can finally use this as a object attribute for displaying a vote and vote count features on the webpage.

  Composer: `se7enxweb/sevenx_diggclone` · PHP )=5.0.0 · License: GPL-2.0-or-later · Smarty

  </details>

- [sevenx_hackerNewsDelta](https://github.com/se7enxweb/sevenx_hackerNewsDelta) - HackerNewsDelta is a diggClone based project to produce a re-useable, easyly installable exponential extension based solution. Design ++ package.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `se7enxweb/sevenx_hacker-news-delta` · PHP )=5.0.0 · License: GPL-2.0-or-later · Smarty

  </details>

### Content, datatypes and workflows

Datatypes, content classes, workflows, relations, media, forms, calendars, comments and the many other extensions that shape what editors can create and how it is published.

- [accolorpicker](https://github.com/se7enxweb/accolorpicker) - Choose color from color picker tool box If you need a datatype where you can choose a color from a color picker toolbox then this extension (datatype) is for you.

  <details><summary>☑️ Officially Approved</summary>

  Choose color from color picker tool box If you need a datatype where you can choose a color from a color picker toolbox then this extension (datatype) is for you. Just put an extension in the extension folder, activate it via admin and regenerate autoloads.

  Composer: `se7enxweb/accolorpicker` · License: GPL-2.0 · JavaScript · Fork of `trentinodigitale/accolorpicker`

  </details>

- [addcollabrule](https://github.com/se7enxweb/addcollabrule) - This project for addcollabrule which is an Exponential extension that allows the integration of the collaboration system features like adding a collaboration rule via workflow event.

  <details><summary>☑️ Officially Approved</summary>

  addcollabrule is an extension that allows the integration of the collaboration system features like adding a collaboration rule via workflow event.

  If you already have the (ExtensionSettings) block, just add the second line.

  This file may be distributed and/or modified under the terms of the "GNU General Public License" version 2 as published by the Free Software Foundation

  Composer: `se7enxweb/addcollabrule` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP · Fork of `ezpublishlegacyprojects/addcollabrule`

  </details>

- [bcgmapslocation](https://github.com/se7enxweb/bcgmapslocation) - A simple design/datatype extension which displays Exponential content objects on Google Map.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/bcgmapslocation` · PHP )=7.4 · License: GPL-2.0+ · Smarty · Fork of `brookinsconsulting/bcgmapslocation`

  </details>

- [bcimagealias](https://github.com/se7enxweb/bcimagealias) - BC Image Alias is an extension based solution which provides a useful set of tools to manipulate, create and remove content object image attribute, image alias, image variation, image files (Image Aliases) in ...

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/bcimagealias` · PHP )=5.0.0 · License: GPL-2.0+ · PHP · Fork of `brookinsconsulting/bcimagealias`

  </details>

- [bckernelmoduleoverride](https://github.com/se7enxweb/bckernelmoduleoverride) - BC Kernel Module Override is a simple Exponential Platform (Legacy) kernel override extension which overrides the default ezmodule class to provide a simple feature it allows extension based module views to override ...

  <details><summary>⛔ Officially Deprecated</summary>

  THis extension is a simple Exponential Platform (Legacy) kernel override extension which overrides the default ezmodule class to provide a simple feature it allows extension based module views to override default kernel module views.

  With this kernel class override installed and enabled you can override any default kernel module and kernel module views.

  This is helpful and useful for overriding default modules like the user/login module view or other module views like the information collation system or any other kernel module you desire.

  Composer: `se7enxweb/bckernelmoduleoverride` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP · Fork of `brookinsconsulting/bckernelmoduleoverride` · Replaced by `kernel`

  </details>

- [bcmarkuptidyoutputfilter](https://github.com/se7enxweb/bcmarkuptidyoutputfilter) - BC Markup Tidy Output Filter provides a simple event (output filter) which tidys website html output before it is sent to the browser.

  <details><summary>⛔ Officially Deprecated</summary>

  This extension which provides a simple event (output filter) which tidys website html output before it is sent to the browser.

  The complete license agreement is included in the LICENSE file.

  BC Markup Tidy Output Filter is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 2 of the License or at your option a later version.

  Composer: `brookinsconsulting/bcmarkuptidyoutputfilter` · PHP )=5.0.0 · License: GPL-2.0+ · PHP · Fork of `brookinsconsulting/bcmarkuptidyoutputfilter`

  </details>

- [bcsmoothgallery](https://github.com/se7enxweb/bcsmoothgallery) - Exponential / Exponential 4 - Slide Show Image Gallery (Extension / Solution).

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/bcsmoothgallery` · PHP )=5.0.0 · License: GPL-2.0+ · JavaScript · Fork of `brookinsconsulting/bcsmoothgallery`

  </details>

- [bctoplevelnode](https://github.com/se7enxweb/bctoplevelnode) - Create a new Exponential Content Tree Top Level Node or Move an existing Node to the Top Level Root Node. Tested with Exponential Community Build 2011.10.

  <details><summary>⛔ Officially Deprecated</summary>

  Creates Skeleton Content Tree Node In Root Of Content Tree (Above default content root node) right next to the other top level nodes like media, user, design, setup.

  Easy to use. Use it once and experence the true freedom of eZ Content Trees!

  Official status: Officially Deprecated for Exponential 6 (replaced by -).

  Composer: `se7enxweb/bctoplevelnode` · License: GPL-2.0-or-later · PHP · Fork of `brookinsconsulting/bctoplevelnode` · Replaced by `-`

  </details>

- [bcurlaliaswithdash](https://github.com/se7enxweb/bcurlaliaswithdash) - BC Url Alias With Dash is a simple Exponential Platform (Legacy) kernel override extension which overrides the default ezchartransform class to provide a simple feature it allows all content urls to be separated by a ...

  <details><summary>☑️ Officially Approved</summary>

  This extension is a simple Exponential Platform (Legacy) kernel override extension which overrides the default ezchartransform class to provide a simple feature it allows all content urls to be separated by a dash character rather than the default underscor ...

  With this kernel class override installed and enabled you can finally use the dash character as a url separator character in all your content.

  This is helpful and useful for distinguishing website from others with just the default urlalias_compat configuration using underscores in their urls.

  Composer: `se7enxweb/bcurlaliaswithdash` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP · Fork of `brookinsconsulting/bcurlaliaswithdash`

  </details>

- [bfsurveyfile](https://github.com/se7enxweb/bfsurveyfile) - Repository of the bfsurveyfile project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/bfsurveyfile` · License: GPL-2.0-only · PHP · Fork of `Opencontent/bfsurveyfile`

  </details>

- [birthday](https://github.com/se7enxweb/birthday) - This datatype stores the date in the format of YYYY-MM-DD in the data_text field.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  The ezbirthday datatype for Exponential: a date of birth stored as YYYY-MM-DD, with age, zodiac sign and days lived for templates. Full documentation: doc/birthday.md. Tests: PHP tests/birthdaytest.php.

  Composer: `se7enxweb/birthday` · License: GPL-2.0-or-later · PHP · Fork of `netgen/birthday`

  </details>

- [BlendCalendar](https://github.com/se7enxweb/BlendCalendar) - An extended time/date data type that allows for the handling of recurring events.

  <details><summary>☑️ Officially Approved</summary>

  BlendCalendar provides an extended time/date data type that allows for the handling of recurring events.

  This extension adds a new datatype, a new fetch, admin templates to provide an AJAX-based calendar control, and some supporting components.

  Composer: `se7enxweb/blendcalendar` · PHP )=8.0 · JavaScript · Fork of `mugoweb/BlendCalendar`

  </details>

- [ca_glossary](https://github.com/se7enxweb/ca_glossary) - Repository of the ca_glossary project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ca_glossary` · PHP )=8.0 · PHP · Fork of `heliopsis/ca_glossary`

  </details>

- [calendar2](https://github.com/se7enxweb/calendar2) - Calendar extension with Ajax front-end for Exponential.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/calendar2` · PHP )=8.0 · JavaScript · Fork of `mugoweb/calendar2`

  </details>

- [cinformiweb](https://github.com/se7enxweb/cinformiweb) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/cinformiweb-ls` · License: GPL-2.0 · Smarty · Fork of `OpencontentCoop/cinformiweb`

  </details>

- [createmultiplelocationruleevent](https://github.com/se7enxweb/createmultiplelocationruleevent) - The create multiple location rule event just does what is claims when you need it most!

  <details><summary>☑️ Officially Approved</summary>

  Adds locations to content when they are created dynamicaly via workflow event. Great for savy developers!

  Composer: `se7enxweb/createmultiplelocationruleevent` · License: GPL-2.0-or-later · PHP · Fork of `ezpublishlegacyprojects/createmultiplelocationruleevent`

  </details>

- [cryptemail](https://github.com/se7enxweb/cryptemail) - Repository of the cryptemail project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/cryptemail` · License: GPL-2.0 · PHP · Fork of `xrowgmbh/cryptemail`

  </details>

- [eabhtml5](https://github.com/se7enxweb/eabhtml5) - Templates to make Exponential pass W3C validation for HTML5.

  <details><summary>🤝 Official Community Project</summary>

  This extension is provided as is, completely free of use and charge.

  This extension provides templates to make Exponential 4 pass W3C validation for HTML5.

  Uncompress the archive in your Exponential extension/ folder.

  Composer: `se7enxweb/eabhtml5` · PHP )=8.0 · Smarty · Fork of `eab-dev/eabhtml5`

  </details>

- [eabweather](https://github.com/se7enxweb/eabweather) - Exponential extension to fetch weather information from weather.yahoo.com.

  <details><summary>🤝 Official Community Project</summary>

  Exponential 3 weather tool by Łukasz Serwatka. French translation and Exponential 4 update by Andy Caiger Original at

  Fetch function for Exponential which gives possibility to fetch weather information from weather.yahoo.com base on XML content. It takes 2 parameters, location_code which you can check on weather.yahoo.com pages for your region (part of URL) and unit which is ...

  This version requires Exponential 4 or Exponential 5 Legacy Edition. The original version requires Exponential 3.

  Composer: `se7enxweb/eabweather` · PHP )=8.0 · PHP · Fork of `eab-dev/weather`

  </details>

- [easyvocs_connector](https://github.com/se7enxweb/easyvocs_connector) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/easyvocs_connector-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/easyvocs_connector`

  </details>

- [enhancedezbinaryfile](https://github.com/se7enxweb/enhancedezbinaryfile) - Repository of the enhancedezbinaryfile project.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Composer: `se7enxweb/enhancedezbinaryfile` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP · Fork of `brookinsconsulting/enhancedezbinaryfile`

  </details>

- [enhancedselection2](https://github.com/se7enxweb/enhancedselection2) - The Enhanced Selection type was initially based on the standard Exponential Selection ('ezselection') datatype.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  The Enhanced selection type was initially based on the standard Exponential selection (ezselection) datatype. It's original intent was to provide the same functionality as the standard datatype, but store an identifier instead of an ID in the contentobject ...

  Later on, it was extended to provide more functionality, particularly on the class level.

  The end result is exactly the same as the standard selection datatype. It provides a dropdown list of the given options (multiselect is also supported).

  Composer: `se7enxweb/enhancedselection2` · License: GPL-2.0-only · PHP · Fork of `netgen/enhancedselection2`

  </details>

- [exp_enhanced_link](https://github.com/se7enxweb/exp_enhanced_link) - Enhanced Link eZ4 datatype for Exponential 6.x, ported from the Netgen Ibexa field type.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  expenhancedlink is an Exponential 4 datatype implementation of the ngenhancedlink field type. It is ported from the Netgen ibexa-fieldtype-enhanced-link package so that content classes and demo data using ngenhancedlink can be installed and rendered on ...

  This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 2 of the License, or (at your option) any later version.

  Composer: `se7enxweb/exp_enhanced_link` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · PHP

  </details>

- [expcomponents-base](https://github.com/se7enxweb/expcomponents-base) - Exponential's maintained fork of Zeta Components Base.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  The Base package provides the basic infrastructure that all packages rely on. Therefore every component relies on this package.

  This is the Exponential Components fork of zetacomponents/Base, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components Base component on current PHP versions.

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-base` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/Base`

  </details>

- [expcomponents-configuration](https://github.com/se7enxweb/expcomponents-configuration) - Exponential's maintained fork of Zeta Components Configuration.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  A component that allows you to use configuration files in different formats. The formats include the standard .ini file, and an array based format.

  This is the Exponential Components fork of zetacomponents/Configuration, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components Configuration component on current PHP versions.

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-configuration` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/Configuration`

  </details>

- [expcomponents-console-tools](https://github.com/se7enxweb/expcomponents-console-tools) - Exponential's maintained fork of Zeta Components ConsoleTools.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  A set of classes to do different actions with the console (also called shell). It can render a progress bar, tables and a status bar and contains a class for parsing command line options.

  This is the Exponential Components fork of zetacomponents/ConsoleTools, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components ConsoleTools component on current PHP versions.

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-console-tools` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/ConsoleTools`

  </details>

- [expcomponents-graph](https://github.com/se7enxweb/expcomponents-graph) - Exponential's maintained fork of Zeta Components Graph.

  <details><summary>⏳ Status pending</summary>

  A component for creating pie charts, line graphs and other kinds of diagrams.

  This is the Exponential Components fork of zetacomponents/Graph, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components Graph component on current PHP versions.

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-graph` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/Graph`

  </details>

- [expcomponents-image-analysis](https://github.com/se7enxweb/expcomponents-image-analysis) - Exponential's maintained fork of Zeta Components ImageAnalysis.

  <details><summary>⏳ Status pending</summary>

  This class allows you to analyse image files in different ways. At least the MIME type of the file is returned. In some cases (JPEG, TIFF and GIF) additional information is gathered as well.

  This is the Exponential Components fork of zetacomponents/ImageAnalysis, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components ImageAnalysis component on current PHP versions.

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-image-analysis` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/ImageAnalysis`

  </details>

- [expcomponents-image-conversion](https://github.com/se7enxweb/expcomponents-image-conversion) - Exponential's maintained fork of Zeta Components ImageConversion.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  A set of classes to apply different filters on images, such as colour changes, resizing and special effects.

  This is the Exponential Components fork of zetacomponents/ImageConversion, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components ImageConversion component on current PHP versions.

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-image-conversion` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/ImageConversion`

  </details>

- [expcomponents-mvc-tools](https://github.com/se7enxweb/expcomponents-mvc-tools) - Exponential's maintained fork of Zeta Components MvcTools.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  The MvcTools component provides functionality for request parsing, routing, dispatching, views and response writing. With the tools in this component you can very easily build an MVC framework.

  This is the Exponential Components fork of zetacomponents/MvcTools, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components MvcTools component on current PHP versions.

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-mvc-tools` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/MvcTools`

  </details>

- [expcomponents-persistent-object](https://github.com/se7enxweb/expcomponents-persistent-object) - Exponential's maintained fork of Zeta Components PersistentObject.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  This component allows you to store an arbitrary data structures to a fixed database table. The component provides all the functionality needed to fetch, list, delete etc these datastructures.

  This is the Exponential Components fork of zetacomponents/PersistentObject, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components PersistentObject component on current PHP versions.

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-persistent-object` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/PersistentObject`

  </details>

- [expcomponents-signal-slot](https://github.com/se7enxweb/expcomponents-signal-slot) - Exponential's maintained fork of Zeta Components SignalSlot.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  The SignalSlot component implements a mechanism for inter and intra object communication through the use of signals and slots.

  This is the Exponential Components fork of zetacomponents/SignalSlot, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components SignalSlot component on current PHP versions.

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-signal-slot` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/SignalSlot`

  </details>

- [expcomponents-system-information](https://github.com/se7enxweb/expcomponents-system-information) - Exponential's maintained fork of Zeta Components SystemInformation.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  Provides access to common system variables, such as CPU type and speed, and the available amount of memory.

  This is the Exponential Components fork of zetacomponents/SystemInformation, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components SystemInformation component on current PHP versions.

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-system-information` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/SystemInformation`

  </details>

- [expcomponents-webdav](https://github.com/se7enxweb/expcomponents-webdav) - Exponential's maintained fork of Zeta Components Webdav.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  This component allows you to set up and run your own WebDAV (RFC 2518) server, to enable online content editing for the users of your system through the WebDAV HTTP extension.

  This is the Exponential Components fork of zetacomponents/Webdav, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components Webdav component on current PHP versions.

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-webdav` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/Webdav`

  </details>

- [expcomponents-workflow](https://github.com/se7enxweb/expcomponents-workflow) - Exponential's maintained fork of Zeta Components Workflow.

  <details><summary>⏳ Status pending</summary>

  The purpose of the Workflow component is to provide the core functionality of an activity-based workflow system including the definition and execution of workflow specifications.

  This is the Exponential Components fork of zetacomponents/Workflow, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components Workflow component on current PHP versions.

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-workflow` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/Workflow`

  </details>

- [exponential.doc.exponential.earth](https://github.com/se7enxweb/exponential.doc.exponential.earth) - Official Exponential (CMS) Documentation avaialable at: and quick link:.

  <details><summary>⏳ Status pending</summary>

  This repository provides a complete and accurate mirror static html of the website http:/doc.ez.no

  The complete license agreement is included in the LICENSE.md file.

  Permission is granted to copy, distribute and/or modify this document under the terms of the GNU Free Documentation License,Version 1.2 or any later version published by the Free Soft- ware Foundation; with no Invariant Sections, no Front-Cover Texts, and no ...

  HTML · Fork of `brookinsconsulting/doc.mirror.ezpublishlegacy.com`

  </details>

- [exponential.earth](https://github.com/se7enxweb/exponential.earth) - Exponential - Family of CMSs - Exponential Project Website Portal.

  <details><summary>⏳ Status pending</summary>

  No package metadata.

  </details>

- [ez_sedit](https://github.com/se7enxweb/ez_sedit) - Exponential extension for intuitive frontend editing.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `se7enxweb/ez_sedit` · PHP )=8.0 · PHP · Fork of `crevillo/ez_sedit`

  </details>

- [ezapprovetanta](https://github.com/se7enxweb/ezapprovetanta) - Repository of the ezapprovetanta project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ezapprovetanta` · PHP )=8.0 · PHP · Fork of `crevillo/ezapprovetanta`

  </details>

- [ezautosave](https://github.com/se7enxweb/ezautosave) - Content editing autosave extension for Exponential.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  eZ Autosave enables the automatic and transparent saving of the draft while editing a content in eZ Publish. Based on this, it also provides an "inline" preview from the content edit in the administration interface.

  This extension is based on QH Autosave by Quoc-Huy NGUYEN DINH

  The admin's preview pane is Exp.autosave.Preview. The edit templates of this extension (design/admin and design/ezwebin, content/edit/autosave.tpl) show both in use.

  Composer: `se7enxweb/ezautosave` · License: GPL-2.0-or-later · PHP · Fork of `ezsystems/ezautosave`

  </details>

- [ezchangeclass](https://github.com/se7enxweb/ezchangeclass) - EZPulish extension for changing class of object(s).

  <details><summary>⛔ Officially Deprecated</summary>

  This extension allows to change a content object's content class. Useful when refactoring an existing installation, i.e. towards organizational entities.

  Usage: Click on the context menu entry of a given node in the admin tree.

  Features: - Two ways to change a content object's class: - A. Change an existing object's content class without creating a new object (thus keeping the existing node). All needed new attributes will be created automatically, and all data in it will be copied.

  Composer: `opencontent/ezchangeclass-ls` · License: GPL-2.0 · PHP · Fork of `Opencontent/ezchangeclass`

  </details>

- [ezclasslist](https://github.com/se7enxweb/ezclasslist) - Repository of the ezclasslist project.

  <details><summary>⛔ Officially Deprecated</summary>

  Composer: `informaticatrentina/ezclasslist` · License: GPL-2.0 · Smarty · Fork of `trentinodigitale/ezclasslist`

  </details>

- [ezcomments](https://github.com/se7enxweb/ezcomments) - (READ-ONLY) Subtree split from se7enxweb/ezcomments-ezpackage, for everyone to use via composer installation tool.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ezcomments` · License: GPL-2.0-or-later · PHP · Fork of `ezsystems/ezcomments-ls-extension`

  </details>

- [eZCopy](https://github.com/se7enxweb/eZCopy) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `se7enxweb/ezcopy` · PHP )=8.0 · PHP · Fork of `heliopsis/eZCopy`

  </details>

- [ezdisqus](https://github.com/se7enxweb/ezdisqus) - Disqus integration for Exponential.

  <details><summary>☑️ Officially Approved</summary>

  eZDisqus is an integration of Disqus commenting system in eZ Publish.

  The goal is to have a tight integration of the Disqus service inside any Exponential installation. This extension provides a datatype that can be added to any content class.

  PHP 5.3.x is required if you use the export system as it uses namespaces and some advanced features. Otherwise, the requirements are the same as for Exponential legacy.

  Composer: `se7enxweb/ezdisqus` · License: GPL-3.0 · PHP · Fork of `bdunogier/ezdisqus`

  </details>

- [ezevent](https://github.com/se7enxweb/ezevent) - Configuration for the workflow, which cares about modification in repeated events on post publish.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ezevent` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP · Fork of `ezsystems/ezevent`

  </details>

- [ezexceed-site](https://github.com/se7enxweb/ezexceed-site) - Ezexceed.com.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `se7enxweb/ezexceed-site` · PHP )=8.0 · HTML · Fork of `brookinsconsulting/ezexceed-site`

  </details>

- [ezflip](https://github.com/se7enxweb/ezflip) - OpenContent eZ Flip.

  <details><summary>🤝 Official Community Project</summary>

  Add the ezflip cron PHP runcronjobs.php -s ezflip to your crontab

  If the current node has an ezbinarytype attribute and hit content is a pdf file, you will see a small book icon in the website toolbar. From website toolbar press the 'book' icon and follow the instructions. The cronjob will make the file flippable.

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `opencontent/ezflip-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ezflip`

  </details>

- [ezflow](https://github.com/se7enxweb/ezflow) - (READ-ONLY) Subtree split from se7enxweb/ezflow-ezpackage, for everyone to use via composer installation tool.

  <details><summary>⛔ Officially Deprecated 📦 Installed by default</summary>

  Official status: Officially Deprecated for Exponential 6 (replaced by se7enxweb/explayouts).

  Composer: `se7enxweb/ezflow` · License: GPL-2.0-or-later · PHP · Fork of `ezsystems/ezflow-ls-extension` · Replaced by `se7enxweb/explayouts`

  </details>

- [ezflowplayer](https://github.com/se7enxweb/ezflowplayer) - Fork of.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `opencontent/ezflowplayer-ls` · License: GPL-2.0 · PHP · Fork of `Opencontent/ezflowplayer`

  </details>

- [ezgmaplocation](https://github.com/se7enxweb/ezgmaplocation) - (READ-ONLY) Subtree split from se7enxweb/ezgmaplocation-ezpackage, for use via composer.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  eZGMapLocation Datatype Extension Version 1.x by eZ Systems AS

  The GmapsLocation datatype extension provides a handy way to store latitude/longitude points (as decimal degrees) on an object by using Google Maps to identify and mark positions using their address.

  1. Obtain a Google Maps Key for all domains you'll be using by registering your domains with Google at

  2. Upload the ezgmaplocation folder to the extensions folder in your Exponential installation.

  Composer: `se7enxweb/ezgmaplocation` · License: GPL-2.0-or-later · PHP · Fork of `ezsystems/ezgmaplocation-ls-extension`

  </details>

- [ezie](https://github.com/se7enxweb/ezie) - An image editor for simple and usual image modifications integrated in the editing interface of any Exponential Content Object that has at least an image as attribute.

  <details><summary>⛔ Officially Deprecated 📦 Installed by default</summary>

  It allows croping, fliping, rotating, watermarking an image as well as modifying some of its attributes such as the contrast or brightness.

  eZ Image Editor uses: - jQuery - jQuery UI - Some jQuery plugins: - colorpicker - Jcrop

  Composer: `se7enxweb/ezie` · License: GPL-2.0-or-later · JavaScript · Fork of `ezsystems/ezie` · Replaced by `expimageeditor`

  </details>

- [ezless](https://github.com/se7enxweb/ezless) - Visit www.ezless.org for more information.

  <details><summary>🤝 Official Community Project</summary>

  The eZ Less extension combines the powerful Exponential content management system with the awesome LESS CSS pre-processor.

  If you want to install ezless from GitHub then you'll need to manually pull lessphp since it's provided as a submodule.

  Then you know what to do : activate the extension, regenerate autoloads, ...

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `se7enxweb/ezless` · PHP )=8.0 · PHP · Fork of `holzweg/ezless`

  </details>

- [ezlightbox](https://github.com/se7enxweb/ezlightbox) - Exponential feature addition. Adds support for lightboxes with your website via a stable extension.

  <details><summary>☑️ Officially Approved</summary>

  This extension adds support for lightboxes to Exponential by adding a new Exponential module named "lightbox" (including operations, triggers, fetch functions).

  To install the eZ Lightbox extension please refer to the INSTALL file provided by the extension.

  Please read the update instructions located in the update folder of the extension to get further information about how to migrate from one version to another.

  Composer: `se7enxweb/ezlightbox` · License: GPL-2.0-or-later · PHP · Fork of `ezsystems/ezlightbox`

  </details>

- [ezmbpaex](https://github.com/se7enxweb/ezmbpaex) - Extension that provides functionality for password expiration and validation.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  The mbpaex extension allows you to define a lifetime for how long passwords should be valid. Once a password has expired it the extension will ask the user to create a new password.

  Composer: `se7enxweb/ezmbpaex` · License: GPL-2.0 · PHP · Fork of `ezsystems/ezmbpaex`

  </details>

- [ezphttprequest](https://github.com/se7enxweb/ezphttprequest) - This extension provides ezpHttpRequest, a child class of HttpRequest, provided by the PECL package.

  <details><summary>☑️ Officially Approved</summary>

  Drop the extension's folder in your extension folder, and regenerate the extensions autoload. You don't need to enable the extension, as autoloads are independant of wether extensions are loaded or not.

  While this would fit better in the Exponential kernel, we chose to publish this as an extension.

  Two extensions we are working on did require HTTP requests support, and both needed proxy support. This class is used by both projects in order to avoid duplication.

  Composer: `se7enxweb/ezphttprequest` · License: GPL-2.0 · PHP · Fork of `ezsystems/ezphttprequest`

  </details>

- [ezplanet](https://github.com/se7enxweb/ezplanet) - Planet for Exponential 4.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ezplanet` · PHP )=8.0 · PHP · Fork of `eab-dev/ezplanet`

  </details>

- [ezpm](https://github.com/se7enxweb/ezpm) - Complete Private Messaging solution for your existing Exponential Websites. This is a Module Extension.

  <details><summary>✅ Officially Supported</summary>

  Composer: `se7enxweb/ezpm` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP

  </details>

- [ezpublish-newrelic](https://github.com/se7enxweb/ezpublish-newrelic) - Repository of the ezpublish-newrelic project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ezpublish-newrelic` · PHP )=5.3.0 · License: NOASSERTION · PHP · Fork of `Opencontent/ezpublish-newrelic`

  </details>

- [eZRSS2](https://github.com/se7enxweb/eZRSS2) - Extend original eZRSS from Exponential.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ezrss2` · PHP )=8.0 · PHP · Fork of `dspe/eZRSS2`

  </details>

- [ezsi](https://github.com/se7enxweb/ezsi) - Exponential Extension for server/edge side include functionality usable as template blocks.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ezsi` · License: GPL-2.0-or-later · PHP · Fork of `ezsystems/ezsi`

  </details>

- [ezstarrating](https://github.com/se7enxweb/ezstarrating) - (READ-ONLY) Subtree split from se7enxweb/ezstarrating-ezpackage, for use via composer.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Star Rating is an extension that allows the addition of a rating system to Exponential content objects via a dedicated datatype.

  The current version allows ratings between 1 and 5 stars; users can vote once per session.

  The eZ Star Rating module contains images and CSS from Komodo media

  Composer: `se7enxweb/ezstarrating` · License: GPL-2.0-or-later · PHP · Fork of `ezsystems/ezstarrating-ls-extension`

  </details>

- [ezstyleeditor](https://github.com/se7enxweb/ezstyleeditor) - An extension that allows the integration of the style editing within the administration / content edititing.

  <details><summary>⛔ Officially Deprecated</summary>

  ezstyleeditor is an extension that allows the integration of the style editing within the administration / content edititing.

  If you already have the (ExtensionSettings) block, just add the second line.

  Login to user facing website where the ezwebin website toolbar (ezwt) extension is activated. Required.

  Composer: `se7enxweb/ezstyleeditor` · PHP )=5.0.0 · License: GPL-2.0-or-later · JavaScript · Fork of `ezsystems/ezstyleeditor`

  </details>

- [ezsurvey](https://github.com/se7enxweb/ezsurvey) - Exponential Survey lets editors build questionnaires inside ordinary content objects, publish them on the site, collect the answers, and then read, edit, remove and export the results in the administration interface.

  <details><summary>☑️ Officially Approved</summary>

  It is for site builders and editors who need customer feedback forms, member questionnaires, registrations, quizzes or simple polls without writing code.

  To use it on some siteaccesses only, put ActiveAccessExtensions()=ezsurvey into those siteaccesses' site.ini.append.php instead, and keep it active in the admin siteaccess.

  Composer: `se7enxweb/ezsurvey` · PHP )=8.0 · License: GPL-2.0-only · PHP · Fork of `ezsystems/ezsurvey`

  </details>

- [eztagmaps](https://github.com/se7enxweb/eztagmaps) - Create a map based on eZ Tags assigned to objects in Exponential.

  <details><summary>☑️ Officially Approved</summary>

  Create a map in Exponential with links to objects that have a geographical location as tag. This extension builds on the eZTags extension.

  Composer: `se7enxweb/eztagmaps` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/eztagmaps`

  </details>

- [eztags](https://github.com/se7enxweb/eztags) - EZ Tags is an Exponential extension for taxonomy management and easier classification of content objects, providing more functionality for tagging content objects than ezkeyword datatype included in Exponential kernel.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  eZ Tags LS brings real taxonomy management to Exponential. Tags live in a tree, can have synonyms and translations, and are attached to content through the eztags datatype, which editors fill with autocomplete, a select list or a tree.

  The Exponential legacy installer puts the extension in extension/eztags. Continue with step 2 below.

  The original notes, with older details, are in doc/INSTALL.md.

  Composer: `se7enxweb/eztags` · PHP )=7.4 · License: GPL-2.0-or-later · PHP · Fork of `ezsystems/eztags`

  </details>

- [ezteamroom](https://github.com/se7enxweb/ezteamroom) - Exponential eZ Teamroom Solution. If you want to install eZ Teamroom there must already be an existing Exponential installation.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ezteamroom` · PHP )=5.0.0 · License: GPL-2.0-or-later · Smarty · Fork of `ezsystems/ezteamroom`

  </details>

- [eztidy](https://github.com/se7enxweb/eztidy) - Complete solution for cleaning code generated by Exponential 4.

  <details><summary>☑️ Officially Approved</summary>

  A complete solution of tools for cleaning with Tidy the HTML code generated by Exponential 4.

  Composer: `se7enxweb/eztidy` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/eztidy`

  </details>

- [eztika](https://github.com/se7enxweb/eztika) - EZPublish4 extension: a wrapper for the standalone Tika toolkit that allows conversion to plain text and indexing of a large variety of binary file types like MsWord, MsOffice, PDF, Excel, ODF, .... Continuation of.

  <details><summary>🤝 Official Community Project</summary>

  eZ Tika is an extension that enables a handler for converting multiple binary file formats to plain text as used by the search engine (if you enabled those attributes as searchable).

  (application/pdf) (application/msword) (application/vnd.ms-excel) (application/vnd.ms-powerpoint) (application/vnd.visio) (application/vnd.ms-outlook) (application/xml) (application/rtf) (application/vnd.oasis.opendocument.text) ...

  Composer: `xrow/eztika-ls` · License: GPL-2.0 · PHP · Fork of `xrowgmbh/eztika`

  </details>

- [ezuniquedatatypes](https://github.com/se7enxweb/ezuniquedatatypes) - EZ Unique Datatypes extension for Exponential 4.0.

  <details><summary>☑️ Officially Approved</summary>

  This is a collection of common datatypes whose validation has been extended so to verify their uniqueness within given content object attribute. Otherwise, these datatypes behave exactly as their prototypes.

  Edit classes and add attributes using the relevant datatype.

  Composer: `se7enxweb/ezuniquedatatypes` · License: GPL-2.0 · PHP · Fork of `eab-dev/ezuniquedatatypes`

  </details>

- [ezuserformtoken](https://github.com/se7enxweb/ezuserformtoken) - This extension aims to stop CSRF attacks against Exponential implementing the easiest remediation described in detectify.

  <details><summary>⛔ Officially Deprecated</summary>

  It works like the official extension eZ Form Token adding input & output filter events, which verify that POST requests have an input matching with a generated custom cookie.

  This is all done transparently for html/xhtml forms, but requires changes to all ajax POST code. If the form token does not verify, an exception is currently thrown and an error 500 is send to the HTTP client.

  It is possible to configure modules to be protected and the cookie parameter in the new configuration block

  Composer: `opencontent/ezuserformtoken-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ezuserformtoken`

  </details>

- [ftcoop-2018](https://github.com/se7enxweb/ftcoop-2018) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ftcoop-2018` · License: GPL-2.0 · CSS · Fork of `OpencontentCoop/ftcoop-2018`

  </details>

- [ftcoop-cda](https://github.com/se7enxweb/ftcoop-cda) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ftcoop-cda` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ftcoop-cda`

  </details>

- [ftcoopcovid](https://github.com/se7enxweb/ftcoopcovid) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ftcoopcovid` · License: GPL-2.0 · Smarty · Fork of `OpencontentCoop/ftcoopcovid`

  </details>

- [greencycle](https://github.com/se7enxweb/greencycle) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/greencycle` · License: GPL-2.0 · Smarty · Fork of `OpencontentCoop/greencycle`

  </details>

- [hideuntildate](https://github.com/se7enxweb/hideuntildate) - Simple workflow for scheduling content to be revealed in Exponential.

  <details><summary>⛔ Officially Deprecated</summary>

  Composer: `mugoweb/hideuntildate` · License: GPL-2.0 · PHP · Fork of `mugoweb/hideuntildate`

  </details>

- [hwgroupsa](https://github.com/se7enxweb/hwgroupsa) - Exponential Group Site Access.

  <details><summary>☑️ Officially Approved</summary>

  This extension enables you to use subdirectories inside your siteaccess settings directories to create additional overrides to siteaccess settings (e.g. for different languages)

  &rarr; This extension is for those of you using multi site implementations (e.g. 3 different websites with 5 different languages each)

  hwgroupsa overrides two kernel files ezsiteaccess.php and ezini.php to push the subdirectory's settings further referred to as "sub-siteaccess settings" to the settings override array.

  Composer: `se7enxweb/hwgroupsa` · PHP )=8.0 · PHP · Fork of `holzweg/hwgroupsa`

  </details>

- [hwsettingsmanager](https://github.com/se7enxweb/hwsettingsmanager) - Exponential Settings Manager.

  <details><summary>☑️ Officially Approved</summary>

  The Settings Manager allows you to get a quick overview of what ini settings take place, and how they are overwritten.

  Although the classic settings configuration screen shows you this information already, it is yet hard to find the information you need, especially when having multiple siteaccesses.

  The Settings Manager allows you to comfortably compare the values set in the individual siteaccess settings, default and override settings, provided by a filterable / searchable grid view powered by ExtJS.

  Composer: `se7enxweb/hwsettingsmanager` · PHP )=8.0 · PHP · Fork of `holzweg/hwsettingsmanager`

  </details>

- [ilpedibus](https://github.com/se7enxweb/ilpedibus) - Estensione Exponential per la gestione del servizio Pedibus del comune di Cles.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `interline/ilpedibus-ls` · License: GPL-2.0 · Smarty · Fork of `OpencontentCoop/ilpedibus`

  </details>

- [ilpedibus_reserved_area](https://github.com/se7enxweb/ilpedibus_reserved_area) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `interline/ilpedibus_reserved_area-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ilpedibus_reserved_area`

  </details>

- [istitutoladino](https://github.com/se7enxweb/istitutoladino) - Customizzazioni design Istituto Culturale Ladino.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `opencontent/istitutoladino` · License: GPL-2.0 · Smarty · Fork of `OpencontentCoop/istitutoladino`

  </details>

- [jcremoteid](https://github.com/se7enxweb/jcremoteid) - RemoteID datatype allowing object and note remote id.

  <details><summary>☑️ Officially Approved</summary>

  jcRemoteID is an extension allowing user to manage Object RemoteID and Nodes RemoteID directly from edit mode with a datatype or with a custom module/view (remoteid/update/ ) available from context menu (main one, on full view)

  This extension has been created to avoid the use of nodeID or objectID within configuration (any ini) and also override.ini (not documented but override are working on remote id condition).

  Composer: `se7enxweb/jcremoteid` · License: GPL-2.0 · PHP · Fork of `Opencontent/jcremoteid`

  </details>

- [jvembedtag](https://github.com/se7enxweb/jvembedtag) - Collection of custom tags for Exponential, to embed external content like from Spotify, YouTube, DailyMotion or Vimeo.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/jvembedtag` · License: MIT · PHP · Fork of `brookinsconsulting/jvembedtag`

  </details>

- [keymedia-extension](https://github.com/se7enxweb/keymedia-extension) - KeyMedia eZ connectivity.

  <details><summary>🤝 Official Community Project</summary>

  KeyMedia is an Exponential extension that connects content to KeyMedia, a hosted media service (digital asset management) for images and video.

  It is for sites that keep their images and video in a KeyMedia account rather than in the content tree. Without a KeyMedia account (a host, a user name and an API key) the extension has nothing to connect to.

  The Exponential legacy installer places the package in extension/keymedia, and Composer installs keyteqlabs/ezote too.

  Composer: `se7enxweb/keymedia-extension` · PHP )=8.0 · JavaScript · Fork of `KeyteqLabs/keymedia-extension`

  </details>

- [legacy-operations-bridge](https://github.com/se7enxweb/legacy-operations-bridge) - Legacy Exponential operations to eZ Platform bridge.

  <details><summary>🤝 Official Community Project</summary>

  This Exponential extension allows override of some operations to be performed using eZ Platform Repository API. Main motivation behind this is better integration of Legacy Admin UI with Solr Search Engine, which otherwise requires delayed indexing for some ...

  eZ Platform uses a database connection separate from Exponential Legacy. If you use bridged operations inside a transaction initiated from Exponential database connection, the transaction will not apply to them.

  Composer: `netgen/legacy-operations-bridge` · License: GPL-2.0-only · PHP · Fork of `netgen/legacy-operations-bridge`

  </details>

- [less_css](https://github.com/se7enxweb/less_css) - An Exponential LESS extension.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `se7enxweb/less_css` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/less_css`

  </details>

- [lifefranca](https://github.com/se7enxweb/lifefranca) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/lifefranca-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/lifefranca`

  </details>

- [mirror.exponential.se7enx.com](https://github.com/se7enxweb/mirror.exponential.se7enx.com) - Exponential Community Training Materials Mirror - Exponential Training Books (100% Compatible With Exponential), Exponential Basics Book, Exponential Advanced Content Management Book and Exponential Content ...

  <details><summary>⏳ Status pending</summary>

  These are the best training materials ever produced for this platform. They are free. They are here. Use them.

  Three professional-grade books written by the original development team cover everything from first install to advanced content modelling. They were originally sold commercially, then released for free to grow the developer community.

  Start with Basics. Move to Content Management Basics. Finish with Advanced. That path will take a complete beginner to a confident Exponential Platform developer.

  HTML · Fork of `ezpublishlegacy/mirror.ezpublishlegacy.com`

  </details>

- [mugo-ezpublish](https://github.com/se7enxweb/mugo-ezpublish) - Exponential - Lovestack Version (A Feature Rich Edition Powered By Mugo.ca).

  <details><summary>⏳ Status pending</summary>

  Exponential is a professional PHP application framework with advanced CMS (content management system) functionality. As a CMS its most notable feature is its fully customizable and extendable content model.

  Standard CMS functionality, like news publishing, e-commerce and forums is built in and ready for you to use. Its stand-alone libraries can be used for cross-platform, secure, database independent PHP projects.

  Composer: `mugoweb/ezpublish-legacy` · PHP ^7.3 or ^8.1 (8.4 · License: GPL-2.0 · JavaScript · Fork of `mugoweb/ezpublish-legacy`

  </details>

- [mugo_calendar](https://github.com/se7enxweb/mugo_calendar) - Exponential extension to add calendar functionality.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/mugo_calendar` · PHP )=8.0 · PHP · Fork of `mugoweb/mugo_calendar`

  </details>

- [mugo_dam](https://github.com/se7enxweb/mugo_dam) - Stands for Mugo Digital Asset Manager.

  <details><summary>🤝 Official Community Project</summary>

  This Exponential extension comes with a new datatype for images. The datatype features an enhanced image upload interface supporting drag and drop of images.

  The array key is the ratio identifier 'standard' or 'square'. So a single attribute instance is able to store multiple images (that's different to the Exponential standard image datatype). Do not confuse 'ratio' with image aliases.

  Composer: `mugoweb/mugo_dam` · License: GPL-2.0-only · PHP · Fork of `mugoweb/mugo_dam`

  </details>

- [mugo_esi](https://github.com/se7enxweb/mugo_esi) - A framework to enable you to embed ESI widgets into your Exponential 4.x / legacy website.

  <details><summary>☑️ Officially Approved</summary>

  Mugo ESI is a framework to enable you to embed ESI widgets into your Exponential 4.x / legacy website. These widgets will work behind Varnish or another reverse proxy that supports ESI.

  In short, Mugo ESI comes with a template operator that will detect, based on the presence of a Surrogate-Capability request header, whether to support ESI.

  Your actual ESI widget is a module view following the pattern: /esiwidget/view/(widget)/widget_name

  The TTL of your widget can be set in your custom PHP function or in an INI file.

  Composer: `se7enxweb/mugo_esi` · PHP )=8.0 · PHP · Fork of `mugoweb/mugo_esi`

  </details>

- [mugo_wkhtmltopdf](https://github.com/se7enxweb/mugo_wkhtmltopdf) - Extension for Exponential.

  <details><summary>☑️ Officially Approved</summary>

  Mugo wkhtmltopdf is an Exponential extension which integrates the phpwkhtmltopdf library into Exponential to provide the basis for a solution for generating PDFs using Exponential templates and content stored within eZ Publish.

  Note: The extension uses the SiteURL in site.ini setting to generate the pdf, please make sure it is correct pointing to the current host url.

  Composer: `se7enxweb/mugo_wkhtmltopdf` · PHP )=5.0.0 · License: GPL-2.0 · PHP · Fork of `mugoweb/mugo_wkhtmltopdf`

  </details>

- [mugocontentclassmanager](https://github.com/se7enxweb/mugocontentclassmanager) - Extension for viewing Exponential content objects grouped by content class.

  <details><summary>☑️ Officially Approved</summary>

  Mugo Content Class Manager adds an Objects by content class tab to the Exponential administration. It lists every content class with the number of objects it has, and for each class it pages through those objects, sorted the way you need.

  It is for administrators and developers who need to find content by its type: on an unfamiliar site where the content tree is hard to find your way around, on a site with many objects, or before changing or removing a class.

  The Exponential legacy installer places the package in extension/mugocontentclassmanager.

  Composer: `se7enxweb/mugocontentclassmanager` · PHP )=8.0 · License: GPL-2.0-only · Smarty · Fork of `mugoweb/mugocontentclassmanager`

  </details>

- [mugosurvey_addons](https://github.com/se7enxweb/mugosurvey_addons) - Additional question types for eZ Survey.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/mugosurvey_addons` · PHP )=8.0 · PHP · Fork of `mugoweb/mugosurvey_addons`

  </details>

- [mugovalidatedstring](https://github.com/se7enxweb/mugovalidatedstring) - Exponential datatype that provides a simple way to extend validation rules.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/mugovalidatedstring` · PHP )=8.0 · PHP · Fork of `mugoweb/mugovalidatedstring`

  </details>

- [netgen-ezchangeclass](https://github.com/se7enxweb/netgen-ezchangeclass) - This extension allows to change a content object's content class.

  <details><summary>⛔ Officially Deprecated</summary>

  This extension allows to change a content object's content class. Useful when refactoring an existing installation, i.e. towards organizational entities.

  Usage: Click on the context menu entry of a given node in the admin tree.

  Features: - Two ways to change a content object's class: - A. Change an existing object's content class without creating a new object (thus keeping the existing node). All needed new attributes will be created automatically, and all data in it will be copied.

  Composer: `netgen/ezchangeclass` · License: GPL-2.0-only · PHP · Fork of `netgen/ezchangeclass`

  </details>

- [netgen-hideuntildate](https://github.com/se7enxweb/netgen-hideuntildate) - Simple workflow for scheduling content to be revealed in Exponential.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/netgen-hideuntildate` · License: GPL-2.0-only · PHP · Fork of `netgen/hideuntildate`

  </details>

- [ngcomments](https://github.com/se7enxweb/ngcomments) - Netgen Comments is an Exponential extension that builds upon existing eZ Comments extension, adding AJAX commenting capabilities.

  <details><summary>☑️ Officially Approved</summary>

  Netgen Comments is an Exponential extension that builds upon existing eZ Comments extension adding AJAX commenting capabilities.

  It supports all of the features that eZ Comments supports: adding, editing, deleting comments, recaptcha, turning off unneeded fields etc.

  Netgen Comments is technically built on top of eZ Comments, so it requires it. All the configuration is done in eZ Comments extension, Netgen Comments uses already available settings and honors them.

  Composer: `se7enxweb/ngcomments` · License: GPL-2.0 · Smarty · Fork of `netgen/ngcomments`

  </details>

- [nglanguageswitcher](https://github.com/se7enxweb/nglanguageswitcher) - Netgen Language Switcher is an extension that provides another way of generating links for language switcher in Exponential.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/nglanguageswitcher` · License: GPL-2.0 · PHP · Fork of `netgen/nglanguageswitcher`

  </details>

- [ngoib](https://github.com/se7enxweb/ngoib) - Netgen OIB is a simple Exponential extension that provides a datatype that validates and stores a personal identification number of Croatian citizens.

  <details><summary>🤝 Official Community Project</summary>

  The personal identification number is calculated using ISO 7064 MOD(11, 10) algorithm.

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `netgen/ngoib` · License: GPL-2.0 · PHP · Fork of `netgen/ngoib`

  </details>

- [ngopengraph](https://github.com/se7enxweb/ngopengraph) - Netgen Open Graph is an extension for Exponential CMS that allows simple integration with Open Graph protocol, either official or compatible with Facebook.

  <details><summary>☑️ Officially Approved</summary>

  Extension will, for configured classes, output Open Graph meta tags in the page head. Those tags will be used by Facebook Like button to properly generate corresponding Open Graph representations (nodes) in Facebook Open Graph tree.

  All configuration is done through one ini file (ngopengraph.ini), allowing for very simple and painless installation and flexible use.

  Composer: `se7enxweb/ngopengraph` · License: GPL-2.0 · PHP · Fork of `Opencontent/ngopengraph`

  </details>

- [ngpush](https://github.com/se7enxweb/ngpush) - Netgen Push provides a simple and effective way to push any kind of content from Exponential to various social networks.

  <details><summary>🤝 Official Community Project</summary>

  This extension implements framework and interface for pushing Exponential content to the selected external websites.

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `netgen/ngpush` · License: GPL-2.0 · PHP · Fork of `netgen/ngpush`

  </details>

- [ngresponsiveimages](https://github.com/se7enxweb/ngresponsiveimages) - Exponential 4 extension that eases creation and usage of responsive images by leveraging Exponential image aliases.

  <details><summary>☑️ Officially Approved</summary>

  This extension uses picturefill.js v1.2.0 as a base for loading different image sizes.

  This use case requires that we change the template files and setup ngresponsiveimages.ini and image.ini file.

  This case allows you to override image aliases without need to change the template files. Everything you need to do is to setup ngresponsiveimages.ini and image.ini file to your needs.

  After that you need to create the group in ngresponsiveimages.ini file for each image alias in your Exponential installation that you would like to make responsive.

  Composer: `se7enxweb/ngresponsiveimages` · License: GPL-2.0 · Smarty · Fork of `netgen/ngresponsiveimages`

  </details>

- [nutriretrento](https://github.com/se7enxweb/nutriretrento) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `se7enxweb/nutriretrento` · PHP )=8.0 · JavaScript · Fork of `OpencontentCoop/nutriretrento`

  </details>

- [nxc_content_class_diff](https://github.com/se7enxweb/nxc_content_class_diff) - Repository of the nxc_content_class_diff project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/nxc_content_class_diff` · PHP )=8.0 · PHP · Fork of `nxc/nxc_content_class_diff`

  </details>

- [nxc_dibs_gw](https://github.com/se7enxweb/nxc_dibs_gw) - Exponential 4.x extension: redirect gateway for DIBS integration.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `se7enxweb/nxc_dibs_gw` · PHP )=8.0 · PHP · Fork of `nxc/nxc_dibs_gw`

  </details>

- [nxc_esi](https://github.com/se7enxweb/nxc_esi) - NXC Edge Side Include extension for Exponential.

  <details><summary>☑️ Officially Approved</summary>

  This extension provides two new template functions that are meant for use on sites behind an edge proxy supporting ESI (e.g. Varnish).

  See the doc/ezsi.txt file for information on how this extension differs from the somewhat similar eZ SI extension by eZ Systems.

  The most important of these template functions is the {es-include} function, which allows you to make the edge proxy include the content of a template or the result of a method call in that location.

  See the file doc/es-include.txt for more information on this function and its implementations.

  Composer: `se7enxweb/nxc_esi` · PHP )=8.0 · PHP · Fork of `nxc/nxc_esi`

  </details>

- [nxc_extendedfilter](https://github.com/se7enxweb/nxc_extendedfilter) - NXC Extended Attribute Filter Exponential extension.

  <details><summary>☑️ Officially Approved</summary>

  This is extendedattribte filter, which allows you to use as many extended attribute filters, as you wish (Exponential kernel limitation - only one extended attributefilter per fetch).

  Composer: `se7enxweb/nxc_extendedfilter` · PHP )=8.0 · PHP · Fork of `nxc/nxc_extendedfilter`

  </details>

- [nxc_hotkeys](https://github.com/se7enxweb/nxc_hotkeys) - Exponential extension.

  <details><summary>☑️ Officially Approved</summary>

  This extension provides keybord shortcuts for: - editing the content node - saving the draft - discarding the draft - previewing the draft - publishing the draft

  Composer: `se7enxweb/nxc_hotkeys` · PHP )=8.0 · JavaScript · Fork of `nxc/nxc_hotkeys`

  </details>

- [nxc_images](https://github.com/se7enxweb/nxc_images) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `se7enxweb/nxc_images` · PHP )=8.0 · Smarty · Fork of `nxc/nxc_images`

  </details>

- [nxc_pdfgallery](https://github.com/se7enxweb/nxc_pdfgallery) - Exponential 4.x extension which generates image gallery from the PDF file.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/nxc_pdfgallery` · PHP )=8.0 · PHP · Fork of `nxc/nxc_pdfgallery`

  </details>

- [nxc_powercontent](https://github.com/se7enxweb/nxc_powercontent) - Exponential extension, which allows to create/edit/delete content objects.

  <details><summary>⛔ Officially Deprecated</summary>

  This extension brings extended functionallity to create/update/remove Exponential content. The key features are: - Ability to download files from external resources when creating or updating objects - Ability to specify HTML for ezxmltext attributes - Ability ...

  Official status: Officially Deprecated for Exponential 6 (replaced by se7enxweb/powercontent).

  Composer: `se7enxweb/nxc_powercontent` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP · Fork of `nxc/nxc_powercontent` · Replaced by `se7enxweb/powercontent`

  </details>

- [nxc_serenata](https://github.com/se7enxweb/nxc_serenata) - With Serenata @mail, hotels can instantly e-mail confirmations, pre-arrival emails and upgrade opportunities from their PMS, CRS, Sales & Catering or SPA system.

  <details><summary>🤝 Official Community Project</summary>

  This is a simple tool to send configuration files to this @mail web service.

  $t = new nxcSerenataTemplate( 'CONFIRMATION' ); $t-)setHeader( 'user', 'SUPER' ); $t-)set( 'Activity', 'Y' ); $t-)set( 'TOTALCOSTOF_STAY', '888' );

  $config = $t-)getEML(); nxcSerenata::get()-)send( ' ', $config ); // or $t-)send( ' ' );

  Composer: `se7enxweb/nxc_serenata` · PHP )=8.0 · PHP · Fork of `nxc/nxc_serenata`

  </details>

- [nxc_social_networks](https://github.com/se7enxweb/nxc_social_networks) - This extension implements full Exponential integration with social networks.

  <details><summary>🤝 Official Community Project</summary>

  The complete license agreement is included in the doc/LICENSE file.

  NXC Social Networks is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, version 2 of the License.

  Composer: `nxc/nxc_social_networks` · License: GPL-2.0 · PHP · Fork of `nxc/nxc_social_networks`

  </details>

- [nxc_sso](https://github.com/se7enxweb/nxc_sso) - NXC Single Sign-On Exponential extension.

  <details><summary>🤝 Official Community Project</summary>

  Provides an ability to log users in once and gains access to all domains/sites without being prompted to log in again at each of them.

  There are master site and few slaves. For example, master.com, slave1.com and slave2.com

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `se7enxweb/nxc_sso` · PHP )=8.0 · PHP · Fork of `nxc/nxc_sso`

  </details>

- [nxc_string](https://github.com/se7enxweb/nxc_string) - Exponential datatype.

  <details><summary>☑️ Officially Approved</summary>

  Extends ezstring datatype by adding string limitations. Each limitation consist of: - regular expression - description - error text

  There are 2 limitation groups: - matching (string should pass each of this type limitations) - not matching (string sholdnt pass each of this type limitations)

  Composer: `se7enxweb/nxc_string` · PHP )=8.0 · PHP · Fork of `nxc/nxc_string`

  </details>

- [nxc_tools](https://github.com/se7enxweb/nxc_tools) - Exponential extension.

  <details><summary>☑️ Officially Approved</summary>

  The extension provides a list of useful tools: - nxcCache - nxcException - nxcTestSuiteLoader for phpunit

  It is a lib that is used to cache any data. It can store a cache in a file system or in a database.

  Example: $cache = new nxcCache( 'key' ); $cache-)store( 'content' ); $content = $cache-)getContent(); $cache-)setIndexList( array( 'test' =) 1 ) ); nxcCache::clearByIndexList( array( 'test' =) 1 ) );

  Composer: `se7enxweb/nxc_tools` · PHP )=8.0 · PHP · Fork of `nxc/nxc_tools`

  </details>

- [nxc_world_map](https://github.com/se7enxweb/nxc_world_map) - Exponential 4.x World Map datatype.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/nxc_world_map` · PHP )=8.0 · PHP · Fork of `nxc/nxc_world_map`

  </details>

- [objectrelationbrowse](https://github.com/se7enxweb/objectrelationbrowse) - Exponential 4.x datatype allowing to create object relations using a variety of list types (AJAX, listbox, list of checkboxes, dropdown, etc.).

  <details><summary>☑️ Officially Approved</summary>

  The main purpose of the objectrelationbrowse datatype is to make it possible to create object relations using a variety of list types (AJAX, listbox, list of checkboxes, dropdown, etc.). This release supports an AJAX interface embedded in the edit form.

  This repository is a fork of the original extension, which is not maintained any more

  Original credits go to Sebastiaan Van der Vliet who originally designed this extension.

  Composer: `se7enxweb/objectrelationbrowse` · License: GPL-2.0 · PHP · Fork of `lolautruche/objectrelationbrowse`

  </details>

- [ocalboonline](https://github.com/se7enxweb/ocalboonline) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocalboonline-ls` · License: GPL-2.0 · Smarty · Fork of `OpencontentCoop/ocalboonline`

  </details>

- [ocamicus](https://github.com/se7enxweb/ocamicus) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocamicus-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocamicus`

  </details>

- [ocbinarynullparser](https://github.com/se7enxweb/ocbinarynullparser) - Repository of the ocbinarynullparser project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ocbinarynullparser` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocbinarynullparser`

  </details>

- [ocbollettinopostale](https://github.com/se7enxweb/ocbollettinopostale) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocbollettinopostale-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocbollettinopostale`

  </details>

- [ocbonificobancario](https://github.com/se7enxweb/ocbonificobancario) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocbonificobancario-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocbonificobancario`

  </details>

- [occhangeobjectdate](https://github.com/se7enxweb/occhangeobjectdate) - Repository of the occhangeobjectdate project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/occhangeobjectdate` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/occhangeobjectdate`

  </details>

- [occhart](https://github.com/se7enxweb/occhart) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/occhart-ls` · License: GPL-2.0 · JavaScript · Fork of `OpencontentCoop/occhart`

  </details>

- [occodicefiscale](https://github.com/se7enxweb/occodicefiscale) - I validatori sono stati implementati secondo le specifiche dell'Agenzia delle Entrate.

  <details><summary>🤝 Official Community Project</summary>

  L'estensione espone anche un datatype booleano (ancora in versione beta) che permette l'inserimento du una breve descrizione (utile per accettazioni di regolamenti)

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `opencontent/occodicefiscale-ls` · License: GPL-2.0 · JavaScript · Fork of `OpencontentCoop/occodicefiscale`

  </details>

- [occosmos](https://github.com/se7enxweb/occosmos) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/occosmos-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/occosmos`

  </details>

- [occpsauth](https://github.com/se7enxweb/occpsauth) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `se7enxweb/occpsauth` · PHP )=8.0 · PHP · Fork of `OpencontentCoop/occpsauth`

  </details>

- [occustomfind](https://github.com/se7enxweb/occustomfind) - L'estensione permette di indicizzare in Solr contenuti custom che non sono eZContentObject. E' utile per creare visualizzazioni ed effettuare ricerche su tabelle esterne.

  <details><summary>🤝 Official Community Project</summary>

  L'estensione permette di indicizzare in Solr contenuti custom che non sono eZContentObject. E' utile per creare visualizzazioni ed effettuare ricerche su tabelle esterne.

  Si vuole, ad esempio, indicizzare un elenco telefonico che si possiede in un file csv e che non si intende importare come ogggetti ez ma i cui si vuole poter effettuare delle ricerche.

  Si abilita inserendo identificatore e classe PHP del repository.

  Prima di creare il repository creiamo la classe che rappresenta un elemento dell'elenco telefonico

  Composer: `opencontent/occustomfind-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/occustomfind`

  </details>

- [ocdropbox](https://github.com/se7enxweb/ocdropbox) - Exponential talks with Dropbox.

  <details><summary>☑️ Officially Approved</summary>

  It is aimed at developers who want a starting point for a Dropbox import, not at site editors looking for a finished tool.

  Composer: `se7enxweb/ocdropbox` · PHP )=8.0 · License: GPL-2.0-only · PHP · Fork of `OpencontentCoop/ocdropbox`

  </details>

- [oceasyontology](https://github.com/se7enxweb/oceasyontology) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/oceasyontology-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/oceasyontology`

  </details>

- [oceditorialstuff](https://github.com/se7enxweb/oceditorialstuff) - Ciascuna dashboard corrisponde a una configurazione presente nel file editorialstuff.ini.

  <details><summary>🤝 Official Community Project</summary>

  Le dashboard attive sono quelle presenti in AvailableFactories/Identifiers ciascuna raggiungibile dal percorso http:// /editorialstuff/dashboard/ .

  Di default l'estensione viene rilasciata con un dashboard demo, raggiungibile da http:// /editorialstuff/dashboard/demo, le cui impostazioni sono definite nel blocco demo (esattemente come l'identifier).

  Composer: `opencontent/oceditorialstuff-ls` · License: GPL-2.0 · JavaScript · Fork of `OpencontentCoop/oceditorialstuff`

  </details>

- [ocentilocali](https://github.com/se7enxweb/ocentilocali) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocentilocali-ls` · License: GPL-2.0 · Smarty · Fork of `OpencontentCoop/ocentilocali`

  </details>

- [ocevents](https://github.com/se7enxweb/ocevents) - Unpack the downloaded package into the extension directory of your Exponential installation.

  <details><summary>☑️ Officially Approved</summary>

  Or go to Setup -) Extensions and click the "Regenerate autoload arrays" button

  Clear all caches (from admin 'Setup' tab or from command line).

  Composer: `se7enxweb/ocevents` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocevents`

  </details>

- [ocextensionsorder](https://github.com/se7enxweb/ocextensionsorder) - Repository of the ocextensionsorder project.

  <details><summary>⛔ Officially Deprecated</summary>

  Composer: `opencontent/ocextensionsorder-ls` · License: GPL-2.0 · Smarty · Fork of `OpencontentCoop/ocextensionsorder`

  </details>

- [ocinigui](https://github.com/se7enxweb/ocinigui) - Repository of the ocinigui project.

  <details><summary>⛔ Officially Deprecated</summary>

  Composer: `opencontent/ocinigui-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocinigui`

  </details>

- [ocmaintenance](https://github.com/se7enxweb/ocmaintenance) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocmaintenance-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocmaintenance`

  </details>

- [ocmap](https://github.com/se7enxweb/ocmap) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocmap-ls` · License: GPL-2.0 · JavaScript · Fork of `OpencontentCoop/ocmap`

  </details>

- [ocmaps](https://github.com/se7enxweb/ocmaps) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocmaps-ls` · License: GPL-2.0 · JavaScript · Fork of `OpencontentCoop/ocmaps`

  </details>

- [ocmediaplayer](https://github.com/se7enxweb/ocmediaplayer) - Repository of the ocmediaplayer project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ocmediaplayer` · License: GPL-2.0 · Smarty · Fork of `OpencontentCoop/ocmediaplayer`

  </details>

- [ocmoderaeventi](https://github.com/se7enxweb/ocmoderaeventi) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocmoderaeventi-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocmoderaeventi`

  </details>

- [ocmultibinary](https://github.com/se7enxweb/ocmultibinary) - Repository of the ocmultibinary project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ocmultibinary` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocmultibinary`

  </details>

- [ocopenapi-ls](https://github.com/se7enxweb/ocopenapi-ls) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocopenapi-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocopenapi-ls`

  </details>

- [ocopendata](https://github.com/se7enxweb/ocopendata) - Microservizio per generare automaticamente Open Data partendo dal sito web istituzionale; richiede l'attivazione di OpenPA o di uno dei suoi microservizi.

  <details><summary>🤝 Official Community Project</summary>

  Grazie a questa licenza, qualsiasi utente gode delle quattro libertà fondamentali: Libertà di eseguire il programma come si desidera, per qualsiasi scopo (libertà 0).

  1-bis A tal fine, le pubbliche amministrazioni prima di procedere all’acquisto, secondo le procedure di cui al codice di cui al decreto legislativo n.

  Composer: `opencontent/ocopendata-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocopendata`

  </details>

- [ocopendata_archiver](https://github.com/se7enxweb/ocopendata_archiver) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocopendata_archiver-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocopendata_archiver`

  </details>

- [ocopendata_forms](https://github.com/se7enxweb/ocopendata_forms) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocopendata_forms-ls` · License: GPL-2.0 · JavaScript · Fork of `OpencontentCoop/ocopendata_forms`

  </details>

- [ocredirect](https://github.com/se7enxweb/ocredirect) - Repository of the ocredirect project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ocredirect` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocredirect`

  </details>

- [ocrolestools](https://github.com/se7enxweb/ocrolestools) - Repository of the ocrolestools project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ocrolestools` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocrolestools`

  </details>

- [ocrss](https://github.com/se7enxweb/ocrss) - Repository of the ocrss project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ocrss` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocrss`

  </details>

- [ocsensor](https://github.com/se7enxweb/ocsensor) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocsensor-ls` · License: GPL-2.0 · JavaScript · Fork of `OpencontentCoop/ocsensor`

  </details>

- [ocsharecontent](https://github.com/se7enxweb/ocsharecontent) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocsharecontent-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocsharecontent`

  </details>

- [ocsiracauth](https://github.com/se7enxweb/ocsiracauth) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocsiracauth-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocsiracauth`

  </details>

- [ocsocialbuttons](https://github.com/se7enxweb/ocsocialbuttons) - Repository of the ocsocialbuttons project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ocsocialbuttons` · PHP )=8.0 · CSS · Fork of `OpencontentCoop/ocsocialbuttons`

  </details>

- [ocsocialuser](https://github.com/se7enxweb/ocsocialuser) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocsocialuser-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocsocialuser`

  </details>

- [ocsupport](https://github.com/se7enxweb/ocsupport) - Utilità ad uso del supporto OpenContent.

  <details><summary>🤝 Official Community Project</summary>

  Viene definita una voce di menu "OpenContent Support" in Impostazioni di backend che richiama il modulo ocsupport/dashboard

  Il modulo espone i pacchetti installati via composer, leggendo il file composer.lock presente in /../composer.lock

  Se il file composer.lock non fosse presente, il modulo espone i repository Git presenti fra le estensioni.

  Per forzare la ricerca di repository Git e ignorare la lettura composer.lock è necessario richiamare il modulo con la variabile get force-git-discover: www.example.com/ocuspport/dashboard?force-git-discover

  Composer: `opencontent/ocsupport-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocsupport`

  </details>

- [octranslate](https://github.com/se7enxweb/octranslate) - Grazie a questa licenza, qualsiasi utente gode delle quattro libertà fondamentali: Libertà di eseguire il programma come si desidera, per qualsiasi scopo (libertà 0).

  <details><summary>🤝 Official Community Project</summary>

  Grazie a questa licenza, qualsiasi utente gode delle quattro libertà fondamentali: Libertà di eseguire il programma come si desidera, per qualsiasi scopo (libertà 0).

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `opencontent/octranslate` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/octranslate`

  </details>

- [ocwebhookserver](https://github.com/se7enxweb/ocwebhookserver) - A webhook is a way to provide information to another app about a particular event. The way the two apps communicate is with a simple HTTP request.

  <details><summary>☑️ Officially Approved</summary>

  This Exponential extension allows you to configure and send webhooks easily.

  Composer: `se7enxweb/ocwebhookserver` · License: GPL-2.0 · Smarty · Fork of `OpencontentCoop/ocwebhookserver`

  </details>

- [opencontent-ezjscore](https://github.com/se7enxweb/opencontent-ezjscore) - Repository of the opencontent-ezjscore project.

  <details><summary>⛔ Officially Deprecated</summary>

  Composer: `opencontent/ezjscore` · License: GPL-2.0 · JavaScript · Fork of `OpencontentCoop/ezjscore`

  </details>

- [openpa](https://github.com/se7enxweb/openpa) - The toolkit OpenContent built for the websites of Italian public administrations (municipalities, unions of municipalities, local agencies) on the Exponential legacy kernel.

  <details><summary>🤝 Official Community Project</summary>

  OpenPA is the toolkit OpenContent built for the websites of Italian public administrations (municipalities, unions of municipalities, local agencies) on the Exponential legacy kernel.

  The extension, its settings and its templates are in Italian, as the project is. This guide is in English; a short Italian summary is at the end (Sommario in italiano).

  Who it is for: integrators who run or migrate an OpenPA site on Exponential 6.x, and developers who want to reuse its operators, fetch functions or workflow events.

  Composer: `se7enxweb/openpa` · PHP )=8.0 · License: GPL-2.0-only · PHP · Fork of `OpencontentCoop/openpa`

  </details>

- [openpa_agenda](https://github.com/se7enxweb/openpa_agenda) - Grazie a questa licenza, qualsiasi utente di OpenAgenda gode delle quattro libertà fondamentali: Libertà di eseguire il programma come si desidera, per qualsiasi scopo (libertà 0).

  <details><summary>🤝 Official Community Project</summary>

  Grazie a questa licenza, qualsiasi utente di OpenAgenda gode delle quattro libertà fondamentali: Libertà di eseguire il programma come si desidera, per qualsiasi scopo (libertà 0).

  1-bis A tal fine, le pubbliche amministrazioni prima di procedere all’acquisto, secondo le procedure di cui al codice di cui al decreto legislativo n.

  Composer: `opencontent/openpa_agenda-ls` · License: GPL-2.0 · JavaScript · Fork of `OpencontentCoop/openpa_agenda`

  </details>

- [openpa_bolzano_jiride](https://github.com/se7enxweb/openpa_bolzano_jiride) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/openpa_bolzano_jiride-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/openpa_bolzano_jiride`

  </details>

- [openpa_booking](https://github.com/se7enxweb/openpa_booking) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/openpa_booking-ls` · License: GPL-2.0 · JavaScript · Fork of `OpencontentCoop/openpa_booking`

  </details>

- [openpa_comuneintasca](https://github.com/se7enxweb/openpa_comuneintasca) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/openpa_comuneintasca-ls` · License: GPL-2.0 · JavaScript · Fork of `OpencontentCoop/openpa_comuneintasca`

  </details>

- [openpa_consiglio](https://github.com/se7enxweb/openpa_consiglio) - Si tratta di una estensione per Exponential, compatibile a partire dalla versione 4.6.0.

  <details><summary>🤝 Official Community Project</summary>

  1 Le pubbliche amministrazioni acquisiscono programmi informatici o parti di essi nel rispetto dei princìpi di economicità e di efficienza, tutela degli investimenti, riuso e neutralità tecnologica, a seguito di una valutazione comparativa di tipo tecnico ed ...

  1-bis A tal fine, le pubbliche amministrazioni prima di procedere all'acquisto, secondo le procedure di cui al codice di cui al decreto legislativo 12 aprile 2006 n.

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `opencontent/openpa_consiglio-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/openpa_consiglio`

  </details>

- [openpa_dimmi](https://github.com/se7enxweb/openpa_dimmi) - Il componente per accompagnare amministrazione e cittadinanza nelle consultazioni pubbliche: dall’identificazione delle tematiche di interesse, alla raccolta di idee e feedback, fino alla visualizzazione dei risultati ...

  <details><summary>🤝 Official Community Project</summary>

  Il componente per accompagnare amministrazione e cittadinanza nelle consultazioni pubbliche: dall’identificazione delle tematiche di interesse, alla raccolta di idee e feedback, fino alla visualizzazione dei risultati ottenuti.

  Grazie a questa licenza, qualsiasi utente di OpenConsultazioni gode delle quattro libertà fondamentali: Libertà di eseguire il programma come si desidera, per qualsiasi scopo (libertà 0).

  Composer: `opencontent/openpa_dimmi-ls` · License: GPL-2.0 · Smarty · Fork of `OpencontentCoop/openpa_dimmi`

  </details>

- [openpa_sensor](https://github.com/se7enxweb/openpa_sensor) - OpenSegnalazioni favorisce il dialogo con i cittadini: raccoglie suggerimenti, osservazioni e segnalazioni legate al territorio di competenza; permette al cittadino di seguire la procedura in tempo reale; supporta la ...

  <details><summary>🤝 Official Community Project</summary>

  OpenSegnalazioni favorisce il dialogo con i cittadini: raccoglie suggerimenti, osservazioni e segnalazioni legate al territorio di competenza; permette al cittadino di seguire la procedura in tempo reale; supporta la gestione delle procedure interne all’ente ...

  Grazie a questa licenza, qualsiasi utente di OpenSegnalazioni gode delle quattro libertà fondamentali: Libertà di eseguire il programma come si desidera, per qualsiasi scopo (libertà 0).

  Composer: `opencontent/openpa_sensor-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/openpa_sensor`

  </details>

- [openwide-enhancedselection2](https://github.com/se7enxweb/openwide-enhancedselection2) - Repository of the openwide-enhancedselection2 project.

  <details><summary>⛔ Officially Deprecated</summary>

  Composer: `se7enxweb/openwide-enhancedselection2` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/openwide-enhancedselection2`

  </details>

- [owattributebackoffice](https://github.com/se7enxweb/owattributebackoffice) - Repository of the owattributebackoffice project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/owattributebackoffice` · PHP )=8.0 · JavaScript · Fork of `Open-Wide/owattributebackoffice`

  </details>

- [OWCalendar](https://github.com/se7enxweb/OWCalendar) - Provides an ajax calendar for Exponential.

  <details><summary>☑️ Officially Approved</summary>

  Provides an ajax calendar for Exponential, using ezjscore and jQuery. ezjscore and jQuery are required

  This calendar can work without JavaScript. (only with no-dropdown settings)

  3.0 : Warning : New ajax call Supports custom ajax variables to preserve environment variables (exemple: current uri, current node id...)

  Composer: `se7enxweb/owcalendar` · PHP )=8.0 · Smarty · Fork of `Open-Wide/OWCalendar`

  </details>

- [OWEnhancedSelection](https://github.com/se7enxweb/OWEnhancedSelection) - Repository of the OWEnhancedSelection project.

  <details><summary>⛔ Officially Deprecated</summary>

  Composer: `se7enxweb/owenhancedselection` · PHP )=8.0 · PHP · Fork of `Open-Wide/OWEnhancedSelection`

  </details>

- [OWForm](https://github.com/se7enxweb/OWForm) - Forms enhancement and utils for Exponential.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/owform` · PHP )=8.0 · PHP · Fork of `Open-Wide/OWForm`

  </details>

- [owmultisite](https://github.com/se7enxweb/owmultisite) - Provides multi domain website content features like Settings and URLs By SiteAccess for eZ Publish. Very Powerfull Features. Changes Exponential Licensing When Installed Re: GPLv3 Addoption.

  <details><summary>☑️ Officially Approved</summary>

  owurl operator will automatically find which siteaccess contains your node, and will generate an url according to this siteaccess. You also can specify a siteaccess if you want to force this. This operator supports host, PathPrefix and SiteURI settings.

  owini allows you to read settings for a specific siteaccess, even if it is not current siteaccess.

  Composer: `se7enxweb/owmultisite` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP · Fork of `brookinsconsulting/OWMultiSite`

  </details>

- [OWOrFilter](https://github.com/se7enxweb/OWOrFilter) - Provides an object relation(s) filter for fetch functions in Exponential.

  <details><summary>☑️ Officially Approved</summary>

  OWOrFilter (for OpenWide Object Relations Filter) provides an extended attribute filter for "Object relation" and "Object relations" datatypes. This filter supports basic logical operators. This will work with single relations as well as multiple.

  {def $nodeList = fetch(content, list, hash(parentnodeid, XX, extendedattributefilter, hash( 'id', 'orfilter', 'params', array( array('classe1/attribut1', 61) ) )))}

  Composer: `se7enxweb/oworfilter` · PHP )=8.0 · PHP · Fork of `Open-Wide/OWOrFilter`

  </details>

- [OWSelectionCategory](https://github.com/se7enxweb/OWSelectionCategory) - Datatype for Exponential.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/owselectioncategory` · PHP )=8.0 · PHP · Fork of `Open-Wide/OWSelectionCategory`

  </details>

- [OWTranslate](https://github.com/se7enxweb/OWTranslate) - Provides translate tools for EZPublish.

  <details><summary>☑️ Officially Approved</summary>

  It is meant for site builders and translators who would rather not edit translation.ts XML by hand or install Qt Linguist.

  The Exponential legacy installer places the extension in extension/owtranslate. Then continue with step 2 of the manual installation.

  Composer: `se7enxweb/owtranslate` · PHP )=8.0 · License: GPL-2.0-only · PHP · Fork of `Open-Wide/OWTranslate`

  </details>

- [payperdownload](https://github.com/se7enxweb/payperdownload) - Framework to set up a pay-per-download workflow in Exponential.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/payperdownload` · PHP )=8.0 · Smarty · Fork of `mugoweb/payperdownload`

  </details>

- [powercontent](https://github.com/se7enxweb/powercontent) - Content Creation Tools Vital To CMS Development with Exponential CMS. Compatible with Exponential 6/eZ Publish Legacy/eZ Platform.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 2 of the License, or (at your option) any later version.

  This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

  Composer: `se7enxweb/powercontent` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP · Fork of `heliopsis/powercontent`

  </details>

- [projects-legacy-ez-no](https://github.com/se7enxweb/projects-legacy-ez-no) - (httrack based ) mirror of of projects-legacy.ez.no website to retain access to GPL CMS Plugins.

  <details><summary>⏳ Status pending</summary>

  Knowing ibexa will pull the website content as no longer supported, we mirror today, so you don't have to worry about loosing any content.

  HTML · Fork of `brookinsconsulting/projects-legacy-ez-no`

  </details>

- [pvr500px](https://github.com/se7enxweb/pvr500px) - Connect Exponential with 500px.com.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `se7enxweb/pvr500px` · PHP )=8.0 · PHP · Fork of `dspe/pvr500px`

  </details>

- [pvrupdatesocial](https://github.com/se7enxweb/pvrupdatesocial) - Publish article automaticaly on Social Web Site via Exponential.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `se7enxweb/pvrupdatesocial` · PHP )=8.0 · PHP · Fork of `dspe/pvrupdatesocial`

  </details>

- [simpleselection](https://github.com/se7enxweb/simpleselection) - Extension for Exponential provides a simple selection datatype and related templates, created by VisionWT, updated for Exponential 4++.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/simpleselection` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/simpleselection`

  </details>

- [smilebinaryfilecollectordatatype](https://github.com/se7enxweb/smilebinaryfilecollectordatatype) - Repository of the smilebinaryfilecollectordatatype project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/smilebinaryfilecollectordatatype` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/smilebinaryfilecollectordatatype`

  </details>

- [smilecollectattributes](https://github.com/se7enxweb/smilecollectattributes) - You enable the Information Collector check box for attributes of type Object Relation and File. allow you to select the check box information collector.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/smilecollectattributes` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/smilecollectattributes`

  </details>

- [smilematrixcollectordatatype](https://github.com/se7enxweb/smilematrixcollectordatatype) - Repository of the smilematrixcollectordatatype project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/smilematrixcollectordatatype` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/smilematrixcollectordatatype`

  </details>

- [smileobjectrelationlistdatatype](https://github.com/se7enxweb/smileobjectrelationlistdatatype) - What is smile object relation list collector datatype for Exponential? This solution allows you to use the object relation list datatype as information collector.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/smileobjectrelationlistdatatype` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/smileobjectrelationlistdatatype`

  </details>

- [sqlicolorpicker](https://github.com/se7enxweb/sqlicolorpicker) - Repository of the sqlicolorpicker project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/sqlicolorpicker` · License: GPL-2.0 · JavaScript · Fork of `OpencontentCoop/sqlicolorpicker`

  </details>

- [stamppdf](https://github.com/se7enxweb/stamppdf) - Sample extension to stamp PDFs.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/stamppdf` · PHP )=8.0 · PHP · Fork of `mugoweb/stamppdf`

  </details>

- [ticketsystem](https://github.com/se7enxweb/ticketsystem) - Help desk ticket solution for Exponential. Based on an original xrow extension ported upgraded. Exponential 6, PHP 8.0-8.5, GPL v2 or later.

  <details><summary>✅ Officially Supported</summary>

  Help desk tickets for Exponential: customers open tickets, follow them and reply from the site; support staff answer, change the status and solve them.

  ticketsystem was written by xrow GbR (Hannover, Germany) in 2006 and 2007 for Exponential 3.9 and published on projects.ez.no. 7x took it over in 2026 to keep it alive for its users: it now runs on Exponential 6.0.15 with PHP 8.0 to 8.5, and it was cleaned ...

  Composer: `se7enxweb/ticketsystem` · PHP )=8.0 · License: GPL-2.0-or-later · PHP

  </details>

- [trentinofamiglia](https://github.com/se7enxweb/trentinofamiglia) - Design per Openpa conforme alle linee guida per i siti web della PA .

  <details><summary>🤝 Official Community Project</summary>

  Design per Openpa conforme alle linee guida per i siti web della PA 

  NB: modifiche all'estensione comportano l'installazione di Node e di altri componenti. Tale installazione non vai mai eseguita su un server di produzione, le modifiche all'estensione vanno eseguite in locale o in un ambiente di sviluppo dedicato.

  Per poter compilare i sorgenti (CSS / JS) è richiesta l’installazione di Node.js / npm.

  Composer: `opencontent/trentinofamiglia` · License: GPL-2.0 · Smarty · Fork of `OpencontentCoop/trentinofamiglia`

  </details>

- [tuteisocial](https://github.com/se7enxweb/tuteisocial) - A social networking project for Exponential.

  <details><summary>🤝 Official Community Project</summary>

  Tutei Social is a social networking extension for Exponential build on top of eZ flow extension.

  It's free and open source, everybody can join the project, let's build an eZ Social extension!

  You can create a fork, make some changes and do pull requests.

  Composer: `se7enxweb/tuteisocial` · PHP )=8.0 · PHP · Fork of `tutei/tuteisocial`

  </details>

- [weather](https://github.com/se7enxweb/weather) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/weather-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/weather`

  </details>

- [xrowakamai](https://github.com/se7enxweb/xrowakamai) - Integration with Akamai for Exponential.

  <details><summary>☑️ Officially Approved</summary>

  The basic feature of this extension is that it will enchant to Events wil prebuild functionality.

  The one event is set before processing the request as soon as possible to determine as soon as possible if a requests can be aborted and answered with an 304.

  A second event is set after processing the request and sets additional headers.

  Option A. Set an ttl in seconds option for each ez module in (Settings).Modules in xrowcdn.ini

  Composer: `se7enxweb/xrowakamai` · PHP )=8.0 · PHP · Fork of `xrowgmbh/xrowakamai`

  </details>

- [xrowaws](https://github.com/se7enxweb/xrowaws) - Exponential extension for a AWS based setup.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `se7enxweb/xrowaws` · PHP )=8.0 · PHP · Fork of `xrowgmbh/xrowaws`

  </details>

- [xrowcdn](https://github.com/se7enxweb/xrowcdn) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `se7enxweb/xrowcdn` · PHP )=8.0 · PHP · Fork of `xrowgmbh/xrowcdn`

  </details>

- [xrowforum](https://github.com/se7enxweb/xrowforum) - Forum extension for Exponential.

  <details><summary>☑️ Officially Approved</summary>

  It is for site builders who want a forum inside their Exponential site rather than a separate forum application. Expect to adapt the templates to your design: the extension ships working but plain templates.

  Better still, copy the templates you want to change into your own design extension and keep this one untouched.

  Composer: `se7enxweb/xrowforum` · PHP )=8.0 · License: GPL-2.0-only · Smarty · Fork of `xrowgmbh/xrowforum`

  </details>

- [xrowgroupworkflow](https://github.com/se7enxweb/xrowgroupworkflow) - The basic feature of this extension is to set the object state for a group of objects.

  <details><summary>☑️ Officially Approved</summary>

  Setup Active the extenstion Add in Setup-)States a state group (for example "group workflow") Add states "online" and "offline" in "group workflow" For permissions edit anonymous in "Roles and policies".

  MySQL DROP TABLE IF EXISTS xrowgroupworkflow; CREATE TABLE xrowgroupworkflow ( id int(11) NOT NULL auto_increment, status int(11) default NULL, date int(11) NOT NULL default '0', data longtext NOT NULL, PRIMARY KEY (id) ) ENGINE=InnoDB DEFAULT CHARSET=utf8;

  Composer: `se7enxweb/xrowgroupworkflow` · PHP )=8.0 · PHP · Fork of `xrowgmbh/xrowgroupworkflow`

  </details>

- [xrowmostviewed](https://github.com/se7enxweb/xrowmostviewed) - Getting most read objects.

  <details><summary>☑️ Officially Approved</summary>

  Contains: - block-design element - extended Attribute Filter - INI-Files for configuration - class for Ajax-Call - Backend template

  Composer: `se7enxweb/xrowmostviewed` · License: GPL-2.0 · PHP · Fork of `xrowgmbh/xrowmostviewed`

  </details>

- [xrownoderelation](https://github.com/se7enxweb/xrownoderelation) - Datatype for storing a node object within Exponential CMS.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/xrownoderelation` · License: GPL-2.0 · PHP · Fork of `xrowgmbh/xrownoderelation`

  </details>

- [xrowpodcast](https://github.com/se7enxweb/xrowpodcast) - Brings podcasts to Exponential.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/xrowpodcast` · PHP )=8.0 · PHP · Fork of `xrowgmbh/xrowpodcast`

  </details>

- [xrowqualifiedrelationlist](https://github.com/se7enxweb/xrowqualifiedrelationlist) - Relates source object to other objects with is qualified relation.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/xrowqualifiedrelationlist` · PHP )=8.0 · PHP · Fork of `xrowgmbh/xrowqualifiedrelationlist`

  </details>

- [xrowquestionnaire](https://github.com/se7enxweb/xrowquestionnaire) - Questionnaires, Polls and Quizes for Exponential.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/xrowquestionnaire` · PHP )=8.0 · PHP · Fork of `xrowgmbh/xrowquestionnaire`

  </details>

- [xrowsalesforce](https://github.com/se7enxweb/xrowsalesforce) - Salesforce integration between Exponential CMS and Salesforce CRM.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/xrowsalesforce` · License: MIT · PHP · Fork of `xrowgmbh/xrowsalesforce`

  </details>

- [xrowsass](https://github.com/se7enxweb/xrowsass) - A SASS/SCSS parser for eZ Publish.

  <details><summary>🤝 Official Community Project</summary>

  Use these functions according to eZJscore extension: - xrowsass - xrowsassrequire - xrowsassload - xrowsassfiles

  optional The packer generates a copy of the packed file which has a static filename This could be useful for providing the css-file for external services. path: example.com/var/cache/public/ _packed.css

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `xrow/xrowsass-ls` · License: GPL-2.0 · PHP · Fork of `xrowgmbh/xrowsass`

  </details>

- [xrowvideo](https://github.com/se7enxweb/xrowvideo) - A video datatype for Exponential with transcoding into multiple formats and bitrates and a HTML5 player with flash fallback.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `xrow/xrowvideo-ls` · License: GPL-2.0 · JavaScript · Fork of `xrowgmbh/xrowvideo`

  </details>

### Admin UI and editing

The admin interface and editing tools: the admin UI port, the website toolbar, online editors (TinyMCE, Tiptap), uploaders, dashboards and editorial helpers.

- [bcswitchadminlanguage](https://github.com/se7enxweb/bcswitchadminlanguage) - BC Switch Admin Language a complete Exponential extension containing a module view to dynamically switch the current siteaccess (admin) UI language for multilingual editors.

  <details><summary>☑️ Officially Approved</summary>

  This extension implements a solution to provide the ability to change the administration UI locale (language) on the fly. This solution requires and provides an extension based kernel class overrides to store cache by siteaccess name + locale identifier and ...

  The complete license agreement is included in the LICENSE file.

  Composer: `se7enxweb/bcswitchadminlanguage` · PHP )=5.0.0 · License: GPL-2.0+ · PHP · Fork of `brookinsconsulting/bcswitchadminlanguage`

  </details>

- [changelog](https://github.com/se7enxweb/changelog) - Exponential / Exponential 4 - Datatype Providing Storage of A Edit Changelog Text Field in Editor.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/changelog` · PHP )=8.0 · Smarty · Fork of `brookinsconsulting/changelog`

  </details>

- [eabwhois](https://github.com/se7enxweb/eabwhois) - Exponential extension providing an interface to whois servers.

  <details><summary>☑️ Officially Approved</summary>

  Provides a template fetch function and an Ajax call to interface with various whois servers.

  Composer: `se7enxweb/eabwhois` · PHP )=8.0 · PHP · Fork of `eab-dev/eabwhois`

  </details>

- [exp_adminui](https://github.com/se7enxweb/exp_adminui) - 7x Exponential AdminUI extension provides a feature complete port of the legendary Netgen AdminUI Administration UI. This solution depends on Exponential 6.0.15* or greater.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  A second look for the Exponential 6 administration: the layout, navigation and style of Netgen Admin UI, served as its own siteaccess (adminui) next to the stock admin.

  It is for site owners and editors who prefer the Admin UI way of working, and for integrators who want to offer it without Symfony. The extension is plain Exponential template code: a design with settings, no PHP classes, no modules and no database tables.

  Composer: `se7enxweb/exp_adminui` · PHP )=8.0 · License: GPL-2.0-or-later · Smarty

  </details>

- [exp_oe_tiptap](https://github.com/se7enxweb/exp_oe_tiptap) - A Tiptap based online editor for ezxmltext fields in Exponential 6, next to the Online Editor (ezoe). Editors switch between the two on the fly, on the same content, without losing what they typed.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  A Tiptap based online editor for ezxmltext fields in Exponential 6, as an engine of the Online Editor (ezoe), next to TinyMCE 3 and 8. Editors switch between the engines on the fly, on the same content, without losing what they typed.

  Status: 0.1.1 (compare-ready). Not for production yet: ezoe's TinyMCE stays the default editor until the round-trip test suite is green on your content. See doc/plan.md for the phases.

  Composer: `se7enxweb/exp_oe_tiptap` · PHP )=8.0 · License: GPL-2.0-or-later · JavaScript

  </details>

- [expfckeditorhtmlblock](https://github.com/se7enxweb/expfckeditorhtmlblock) - Exponential CKEditor Implementation for Exponential 6.x as an HTML Block / Content Type / Datatype Solution. Stable and Feature Rich.

  <details><summary>⛔ Officially Deprecated</summary>

  An Exponential extension that replaces the standard HTML text area with a full FCKeditor 2.x WYSIWYG rich-text editor for the ezhtml datatype.

  Originally based on SmileFCKeditor by Smile (2006). Maintained and updated for PHP 8 compatibility and modern browser support.

  Copy or symlink the expfckeditorhtmlblock directory into your Exponential extension/ folder.

  Composer: `se7enxweb/expfckeditorhtmlblock` · License: GPL-2.0-or-later · JavaScript · Fork of `brookinsconsulting/smilefckeditor` · Replaced by `se7enxweb/exp_oe_tiptap`

  </details>

- [expui](https://github.com/se7enxweb/expui) - Exponential UI - A feature complete replacement for YUI LIbraries and Features within an jquery4 based UI Library for Exponential 6; Designed to retain features implemented previously without loosing anything previously ...

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  The modern, supportable JavaScript API of Exponential: jQuery 4, a small Exp namespace, and one module per interactive feature of the admin and the site designs. It replaces YUI 2 and YUI 3 feature by feature, without removing a single feature on the way.

  Each module has its page in doc/MODULES.md. The modules that take over the remaining YUI widgets (ezflow's tabs, drag and drop and timeline, the site designs' galleries, fly-outs and star rating …) land release by release; the roadmap says which and when.

  Composer: `se7enxweb/expui` · PHP )=7.4 · License: GPL-2.0-or-later · JavaScript

  </details>

- [expwt](https://github.com/se7enxweb/expwt) - The website sidebar / toolbar of Exponential — edit, create and manage content on the site itself (successor of ezwt).

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Edit, create and arrange content on the site's own pages, in a sidebar docked to the edge of every design. expwt replaces ezwt, the website toolbar.

  Version 0.1.0 (first phase): the sidebar on every design (tab, push or overlay, drag, keyboard, width, per user and per device), the Me panel, editing on a draft in the panel and on the page, preview, publish now or later, create, tree operations, soft locks ...

  Composer: `se7enxweb/expwt` · PHP )=7.4 · License: GPL-2.0-or-later · PHP

  </details>

- [ezbbcode](https://github.com/se7enxweb/ezbbcode) - Plugin for Exponential online editor. allows the use of bbcode in Exponential via custom tag.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `se7enxweb/ezbbcode` · PHP )=8.0 · HTML · Fork of `crevillo/ezbbcode`

  </details>

- [ezclasslists](https://github.com/se7enxweb/ezclasslists) - Adds a tab in the Administration Interface that lists objects by content class and lets you quickly edit or delete them. Unofficial GitHub version of.

  <details><summary>⛔ Officially Deprecated</summary>

  Exponential Class Lists adds a Lists by class tab to the Exponential administration interface. The tab lists every content object of one content class, wherever it lives in the content tree, so an editor or administrator can find, open, edit or remove all the ...

  It is meant for site administrators and editors who need an overview of "all objects of class X": cleaning up test content, checking what was published recently, or finding objects that are hard to reach through the tree.

  Composer: `se7enxweb/ezclasslists` · PHP )=8.0 · License: GPL-2.0-only · Smarty · Fork of `Opencontent/ezclasslists` · Replaced by `-`

  </details>

- [ezdfs-fsbackend-aws-s3](https://github.com/se7enxweb/ezdfs-fsbackend-aws-s3) - Proof of concept Amazon S3 Exponential DFS backend handler, not supported by eZ Systems, not known to work after it was made.

  <details><summary>🤝 Official Community Project</summary>

  An AmazonS3 DFS FS handler is added to the existing local filesystem one.

  The previous eZDFSFileHandlerDFSBackend, in charge of reading/writing files to NFS, is in DFS replaced by a dispatcher. This dispatcher receives a stack of DFSBackend handlers. Each handler will respond true/false when asked if it supports a file path.

  An AmazonS3 handler is provided, that can be configured to store images.

  The handler must first be configured in an dfsamazons3.ini override. Region must be set to the region code, as listed on eu-west-1, us-east-1...

  Composer: `ezsystems/ezdfs-fsbackend-aws-s3` · License: GPL-2.0 · PHP · Fork of `ezcommunity/ezdfs-fsbackend-aws-s3`

  </details>

- [ezdfs-fsbackend-dispatcher](https://github.com/se7enxweb/ezdfs-fsbackend-dispatcher) - Proof of concept Exponential DFS cluster dispatcher FS backend, not officially supported by eZ Systems.

  <details><summary>🤝 Official Community Project</summary>

  This extension provides a custom DFSBackend that dispatches calls to any DFS backend to a backend from a custom list, based on the path of the file.

  It makes it possible to store some storage subdirectories to custom handlers, such as a cloud based one.

  Or by adding "ezsystems/ezdfs-fsbackend-dispatcher": "~1.0@beta" to your project's composer.json.

  The contents of the settings/file.ini.append.php file must be copied to settings/override/file.ini.append.php, or obviously merged into it, since it should already exist.

  Composer: `ezsystems/ezdfs-fsbackend-dispatcher` · License: GPL-2.0 · PHP · Fork of `ezcommunity/ezdfs-fsbackend-dispatcher`

  </details>

- [ezgoogletranslate](https://github.com/se7enxweb/ezgoogletranslate) - Exponential solution to give content editors dynamic and accurate content language translations (automated; via Google Service) to help content translation editors. Great for editors of multilingual websites!

  <details><summary>☑️ Officially Approved</summary>

  An extension that allows for esay translation of content in multilingual websites using eZ Publish.

  Based on translation services from Google ($$), Microsoft, Frengly, Mymemory.

  Please note that not all of these services support translation from/to all languages.

  Also they might have limitatins on the number of translation requests per day.

  Composer: `se7enxweb/ezgoogletranslate` · PHP )=5.0.0 · License: GPL-2.0-or-later · Smarty · Fork of `brookinsconsulting/ezgoogletranslate`

  </details>

- [ezmultiupload](https://github.com/se7enxweb/ezmultiupload) - Upload By Drag and Drop, Works great on mobile devices to upload multiple files into eZ Publish. A must have tool!

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  The admin4 upload template draws its controls with a4-btn; the main actions (upload, cancel all) carry a Bootstrap Icons glyph (a4-icon a4-bi- ).

  Composer: `se7enxweb/ezmultiupload` · License: GPL-2.0-or-later · PHP · Fork of `ezsystems/ezmultiupload`

  </details>

- [ezoe_smilies](https://github.com/se7enxweb/ezoe_smilies) - Stub for an Exponential Online Editor smilies plugin.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ezoe_smilies` · PHP )=8.0 · JavaScript · Fork of `mugoweb/ezoe_smilies`

  </details>

- [ezoracle](https://github.com/se7enxweb/ezoracle) - Oracle Database driver for Exponential (CMS) to use the powerful Oracle Database Server as a supported database backend.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  This extension adds support for the Oracle database to Exponential by plugging into its database framework: the driver eZOracleDB, the schema handler eZOracleSchema, console commands for maintaining the database, and cronjobs.

  The current version is 2.3.16. The changes of this version are in doc/changelogs/2.3.16.md, older ones in doc/changelogs/.

  GNU General Public License v2.0 (or any later version). The complete license is in the LICENSE file.

  Composer: `se7enxweb/ezoracle` · License: GPL-2.0-or-later · PHP · Fork of `ezsystems/ezoracle`

  </details>

- [ezownerchange](https://github.com/se7enxweb/ezownerchange) - Exponential Extension allowing to reassign the Content Owner in the Admin Interface.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  ezownerchange changes the owner of content objects in Exponential. Change one object, or every object in a subtree, from the administration interface or from the command line.

  New Exponential installations already have the extension and switch it on.

  Administrators (the Administrator role has every policy) can use it right away. For other roles, see doc/permissions.md.

  Composer: `se7enxweb/ezownerchange` · PHP )=8.0 · License: GPL-2.0-or-later · PHP · Fork of `kaliop-uk/ezownerchange`

  </details>

- [ezpostgresqlcluster](https://github.com/se7enxweb/ezpostgresqlcluster) - Exponential PostgreSQL cluster Solution for using PostgreSQL as a Database backend.

  <details><summary>⛔ Officially Deprecated</summary>

  This extension is distributed as GNU General Public License v2. A copy of the GPL v2 can be found in the ezpostgresqlcluster/LICENSE file.This extension provides an implementation of the Exponential clustering feature for PostgreSQL databases.

  See: ezpostgresqlcluster/INSTALL.md (the file named INSTALL in the same directory you found this file)

  Official status: Officially Deprecated for Exponential 6 (replaced by kernel).

  Composer: `se7enxweb/ezpostgresqlcluster` · License: GPL-2.0-or-later · PHP · Fork of `ezsystems/ezpostgresqlcluster` · Replaced by `kernel`

  </details>

- [ezs3upload](https://github.com/se7enxweb/ezs3upload) - EZ S3 Upload is a true Exponential extension that provides a simple datatype to upload files directly from a client web browser to Amazon's S3 File Hosting Service.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `se7enxweb/ezs3upload` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/ezs3upload`

  </details>

- [ggsysinfo](https://github.com/se7enxweb/ggsysinfo) - Extension for Exponential allowing administrators and developers to have better insight into their working installation.

  <details><summary>☑️ Officially Approved</summary>

  ggsysinfo adds a System Information tab to the Exponential administration interface. From one place you can see how PHP is configured, inspect and clear the opcode cache, look through cache, storage and log files, count the content in the database, run status ...

  The legacy extension installer puts the files in extension/ggsysinfo.

  Composer: `se7enxweb/ggsysinfo` · PHP )=8.0 · License: GPL-2.0-or-later · PHP · Fork of `gggeek/ggsysinfo`

  </details>

- [merge](https://github.com/se7enxweb/merge) - Use by going to Admin -) Setup -) Merge objects, and choosing two content objects of the same class with the browse button. Then select the master object, which is the object you will end up with after the merge.

  <details><summary>☑️ Officially Approved</summary>

  Will let you merge two different content objects which you wish where the same object. Used to restructure and maintain your content tree.

  This extension is used by going to Admin -) Setup -) Merge objects, and choosing two content objects of the same class with the browse button. You can then select the master object, which is the object you will end up with after the merge.

  Composer: `se7enxweb/merge` · License: GPL-2.0 · PHP · Fork of `trentinodigitale/merge`

  </details>

- [mugo_codemirror](https://github.com/se7enxweb/mugo_codemirror) - Exponential extension based solution to allow editing HTML code within content objects with specially designed codemirror content editor.

  <details><summary>☑️ Officially Approved</summary>

  "CodeMirror is a versatile text editor implemented in JavaScript for the browser. It is specialized for editing code, and comes with a number of language modes and addons that implement more advanced editing functionality."

  Currently, the extension only allows to edit HTML, CSS and JavaScript code.

  Composer: `se7enxweb/mugo_codemirror` · License: GPL-2.0-or-later · JavaScript · Fork of `mugoweb/mugo_codemirror`

  </details>

- [mugo_oe_tools](https://github.com/se7enxweb/mugo_oe_tools) - Online Editor / TinyMCE plugins and customizations.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/mugo_oe_tools` · License: GPL-2.0-only · JavaScript · Fork of `mugoweb/mugo_oe_tools`

  </details>

- [mugo_view_extras](https://github.com/se7enxweb/mugo_view_extras) - An extension to manage page elements around the content area. It allows administrators to configure those areas (view_extras) in the admin interface.

  <details><summary>☑️ Officially Approved</summary>

  mugoviewextras == An extension to manage page elements around the content area. It allows administrators to configure those areas (view_extras) in the admin interface.

  This is useful if you have template not in context of a nodeid and you use another template in the same request which sets the default viewextra array.

  Composer: `se7enxweb/mugo_view_extras` · License: GPL-2.0 · PHP · Fork of `mugoweb/mugo_view_extras`

  </details>

- [netgen-ezclasslists](https://github.com/se7enxweb/netgen-ezclasslists) - Adds a tab in the administration interface that lists objects by content class and lets you quickly edit or delete them.

  <details><summary>⛔ Officially Deprecated</summary>

  Lists by class adds a Lists by class tab to the Exponential administration. It lists the content of the site by content class, across the whole tree or in one subtree, filtered by creation and modification dates and by owner, and lets you open, edit or remove ...

  It is for editors and administrators who need answers such as "all articles modified since Monday", "every image under this folder" or "the blog posts this user owns", and for cleaning up content of one type without walking the content tree.

  Composer: `se7enxweb/netgen-ezclasslists` · PHP )=7.4 · License: GPL-2.0-only · Smarty · Fork of `netgen/ezclasslists` · Replaced by `-`

  </details>

- [nl_cronjobs](https://github.com/se7enxweb/nl_cronjobs) - Add a tab to Exponential admin interface to launch cronjobs manually. Great for smart administrators of website features!

  <details><summary>☑️ Officially Approved</summary>

  NL Cronjobs adds a Cronjobs tab to the Exponential administration. It lists the cronjob parts of cronjob.ini with their scripts, launches a part in the background with one click, and shows (and clears) the output and error logs of what it launched.

  It is for administrators who need to run a cronjob now (after an import, to send a newsletter, to publish scheduled content) without a shell, and for sites where the crontab is not yet set up or not under their control.

  The Exponential legacy installer places the package in extension/nl_cronjobs.

  Composer: `se7enxweb/nl_cronjobs` · PHP )=8.0 · License: GPL-2.0-only · PHP · Fork of `brookinsconsulting/nl_cronjobs`

  </details>

- [nxc_datalist](https://github.com/se7enxweb/nxc_datalist) - Exponential 4.x extension which provides advanced interface to manage content objects.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/nxc_datalist` · PHP )=8.0 · PHP · Fork of `nxc/nxc_datalist`

  </details>

- [OWEditorial](https://github.com/se7enxweb/OWEditorial) - Editorial workflow for Exponential.

  <details><summary>☑️ Officially Approved</summary>

  oweditorial provides an editorial workflow for Exponential, based on object states.

  This settings will only display articles in editorial dashboard. All objects with "none" state will not be displayed. You can enable all classes with an empty Classes array.

  You can distinguish the notifications for each class identifier

  If class identifier is empty, notification is sent at all class.

  Composer: `se7enxweb/oweditorial` · PHP )=8.0 · PHP · Fork of `Open-Wide/OWEditorial`

  </details>

- [regexpline](https://github.com/se7enxweb/regexpline) - Provides a regular expression datatype for server side validation of editor's content edits within eZ Publish.

  <details><summary>☑️ Officially Approved</summary>

  For end users it will look like the standard "Text line" datatype that ships with eZ publish.

  The biggest difference is that the input will be validated against a regular expression. This enables you to make sure the input meets certain criteria.

  It can act like a regular "Text line" datatype by allowing all input (regexp: /.*/).

  Composer: `se7enxweb/regexpline` · License: GPL-2.0-or-later · PHP · Fork of `xrowgmbh/regexpline`

  </details>

- [sevenx_dse](https://github.com/se7enxweb/sevenx_dse) - The 7x Database Source Editor powered by AdminNeo (Core+Exponential).

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  sevenxdse** puts a full database editor into the Exponential administration. It embeds AdminNeo (a maintained fork of Adminer) as a module of its own, behind the administration's login and role policies, so an administrator can browse and edit tables, run ...

  It is meant for site administrators and developers who already have full control of an installation and need direct access to its database now and then: checking a row, repairing data after a failed import, exporting a table, running a one-off query.

  Composer: `se7enxweb/sevenx_dse` · PHP )=8.0 · License: GPL-2.0-or-later · PHP

  </details>

- [sevenx_valkey](https://github.com/se7enxweb/sevenx_valkey) - Exponential solution to provide valkey, dragonflydb, Redis and Redis compatible database access via template operator commands.

  <details><summary>✅ Officially Supported</summary>

  sevenx_valkey is an extension that allows the integration of the Redis Compabible Databases like Valkey, Redis, DragonflyDB to be accessed in your Exponential Templates and Modules.

  Valkey is an open source key-value data store that supports a variety of workloads such as caching, and message queues. Valkey GLIDE is one of the official client libraries for Valkey and it supports all Valkey commands.

  A PHP extension for Redis and other compatible key / value store databases.

  This software is required and must be installed before using this solution.

  Composer: `se7enxweb/sevenx_valkey` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP

  </details>

- [xrowadmin](https://github.com/se7enxweb/xrowadmin) - Extend capabilites of administrators and developpers with common tools.

  <details><summary>☑️ Officially Approved</summary>

  It is meant for the people who run a site: administrators, developers and integrators. Most tools are powerful (the SQL Manager runs any statement), so they belong in a trusted administrator's role only.

  The Exponential legacy installer puts the package into extension/xrowadmin.

  or download a release archive from GitHub releases and unpack it to extension/xrowadmin.

  Composer: `se7enxweb/xrowadmin` · PHP )=8.0 · License: GPL-2.0-or-later · PHP · Fork of `xrowgmbh/xrowadmin`

  </details>

- [xrowformgenerator](https://github.com/se7enxweb/xrowformgenerator) - Form generator for eZ Publish. Will allow editors to create custom forms.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/xrowformgenerator` · License: GPL-2.0 · PHP · Fork of `xrowgmbh/xrowformgenerator`

  </details>

- [xrowodata](https://github.com/se7enxweb/xrowodata) - OData REST Interface for Exponential.

  <details><summary>⛔ Officially Deprecated</summary>

  The service will be available over the common REST API of Exponential 

  The functoinality is depending on the features set of the OData Producer fpr PHP Project.

  /folder /folder(NodeID=2) /folder(NodeID=2)?$skip=10 /folder(NodeID=2)?$skip=100&$top=100 /folder(NodeID=2)?$skip=10&$orderby=contentpublished asc /folder(NodeID=2)?$skip=10&$orderby=contentpublished desc ...

  Possible "order by" Paramenter - contentpublished - contentmodified - contentstate - section - priority - path - owner - name - classname - class_identifier - depth

  Composer: `xrow/xrowodata-ls` · License: GPL-2.0 · PHP · Fork of `xrowgmbh/xrowodata`

  </details>

- [xrowsvg](https://github.com/se7enxweb/xrowsvg) - SVG Editor for Exponential.

  <details><summary>⛔ Officially Deprecated</summary>

  The basic feature of this extension is create svgs with SVG-Edit  in the backend.

  For fallbacks in PNG IE8-9 you havet to install Inkscape 

  For using your own font styles install this on your server and configure the xrowsvg.ini

  (Settings) * set here your own templates for loading this in evg-editor in the backend during editing an object

  Composer: `xrow/xrowsvg-ls` · License: GPL-2.0 · JavaScript · Fork of `xrowgmbh/xrowsvg`

  </details>

- [xrowworkflow](https://github.com/se7enxweb/xrowworkflow) - A common standard editorial publishing workflow for eZ Publish.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/xrowworkflow` · License: GPL-2.0 · PHP · Fork of `xrowgmbh/xrowworkflow`

  </details>

### Commerce

The Exponential shop and its gateways: Stripe, PayPal, Paystack, Authorize.Net and more, with prices, VAT, discounts, orders and product catalogs.

- [bcproductinventory](https://github.com/se7enxweb/bcproductinventory) - A workflow event which decrements the product count for ordered products from the webshop to prevent reorderes where possible.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/bcproductinventory` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/bcproductinventory`

  </details>

- [bcsimplesubscription](https://github.com/se7enxweb/bcsimplesubscription) - A basic extension providing webshop purchased content subscription features through Exponential.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/bcsimplesubscription` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/bcsimplesubscription`

  </details>

- [bcstaticshipping](https://github.com/se7enxweb/bcstaticshipping) - A simple workflow event based extension which provides features for developers to add calculated order shipping cost line item to Exponential webshop order.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/bcstaticshipping` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/bcstaticshipping`

  </details>

- [bcwebshop](https://github.com/se7enxweb/bcwebshop) - Exponential web shop customized for USA Customers.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/bcwebshop` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP · Fork of `brookinsconsulting/bcwebshop`

  </details>

- [bcwebsitestatistics](https://github.com/se7enxweb/bcwebsitestatistics) - The BC Website Statistics extension allows a website to collect page view, web shop order and other statistics using Google Analytics. This product is a Certified Exponential Extension.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  BC Website Statistics is a certified extension for Exponential providing the submission of information, page view statistics and order purchase statistics to google.

  The complete license agreement is included in the doc/LICENSE file.

  Composer: `se7enxweb/bcwebsitestatistics` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP · Fork of `brookinsconsulting/bcwebsitestatistics`

  </details>

- [cjw-ezsc2015-workshop](https://github.com/se7enxweb/cjw-ezsc2015-workshop) - The CJW Network workshop at ezsummercamp 2015 - multiple colors of migration.

  <details><summary>⏳ Status pending</summary>

  Take the ezsc virtual machine from here: and install it. And after all steps from above do you following...

  Don't forget edit the hosts file ( /etc/hosts or any other path ... you will find it)

  Checkout the useful safari extension, if you use non standard top-level-domains for testing or any other situations ;

  Shell · Fork of `cjw-network/cjw-ezsc2015-workshop`

  </details>

- [exppaystack](https://github.com/se7enxweb/exppaystack) - Paystack payment gateway for the Exponential shop: inline Paystack checkout (cards, M-Pesa mobile money) as a kernel payment gateway on shop/checkout, verified server-side on the callback and a signed webhook, in KES ...

  <details><summary>✅ Officially Supported</summary>

  exppaystack lets the Exponential shop take payments through Paystack: cards and M-Pesa mobile money (and every other channel Paystack offers your account), in KES, USD or any currency Paystack enables for you.

  The buyer's browser is never trusted: an order is marked paid only after Paystack's API says that this exact reference was a successful payment of this exact order, amount and currency.

  Composer: `se7enxweb/exppaystack` · PHP ^7.4 or ^8.0 · License: GPL-2.0-or-later · PHP

  </details>

- [expqueue](https://github.com/se7enxweb/expqueue) - The Exponential job queue: a generic, database-backed job queue with priority classes, fair scheduling, per-resource concurrency limits, leases, retries, a dead letter, idempotency, CLI/cron/systemd workers and an admin ...

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  A generic, database-backed job queue for Exponential 6. Producers queue jobs with one call; workers run them on the command line, from cron or as a systemd service, never inside a web request.

  Documentation: INSTALL.md, USAGE.md and doc/: architecture, scheduling, the API for producers with a worked example handler, workers (CLI, cron, systemd), admin pages, CLI, configuration, database per engine, troubleshooting.

  Composer: `se7enxweb/expqueue` · PHP )=8.0 · License: GPL-2.0-or-later · PHP

  </details>

- [ezauthorize](https://github.com/se7enxweb/ezauthorize) - EZ Authorize is a complete Exponential webshop payment gateway extension which provides robust, transparent, secure credit card payment processing using the Exponential and the Authorize.Net credit card processing ...

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ezauthorize` · PHP )=5.0.0 · License: GPL-2.0+ · Smarty · Fork of `brookinsconsulting/ezauthorize`

  </details>

- [ezcurlgateway](https://github.com/se7enxweb/ezcurlgateway) - EZ Curl Gateway is a stub implementation of an Exponential webshop payment gateway extension which provides a robust, transparent, secure credit card payment processing using the Exponential for curl based payment ...

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ezcurlgateway` · PHP )=8.0 · License: GPL-2.0-or-later · PHP · Fork of `brookinsconsulting/ezcurlgateway`

  </details>

- [ezpaypal](https://github.com/se7enxweb/ezpaypal) - Exponential PayPal Payment Solution. Provides for a quick and feature rich redirection to paypal.com to complete web shop order payments. Great for almost everyone!

  <details><summary>⛔ Officially Deprecated 📦 Installed by default</summary>

  Payment gateway for the PayPal NVP API which is a redirection based API.

  Provides and works with the Exponential shop and workflow systems

  The current version of eZ PayPal Payment Gateway is (ExtensionVersion). You can find details about changes for this version in doc/changelogs/CHANGELOG-(ExtensionVersion)

  eZ PayPal Payment Gateway is dual licensed. You can choose between the GNU GPL and the Exponential Professional Licence.

  Composer: `se7enxweb/ezpaypal` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP · Fork of `mugoweb/ezpaypal` · Replaced by `se7enxweb/sevenx_paypal`

  </details>

- [git_manager](https://github.com/se7enxweb/git_manager) - An Exponential 6.0 Legacy extension that provides tools to update code checkouts remotely and backup the database / var / settings / extensions filles, comporess them, encrypt the and download them all within the ...

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Git Manager is an Exponential extension that puts the installation's Git checkout and its backups into the administration. An administrator can switch branches, check out a commit, compare the checked out branch with its branch on a remote, fetch, push ...

  It is meant for sites where Git is installed on the server but nobody has (or should need) a shell: shared hosting, managed servers, and teams that deploy by switching a branch rather than by typing commands.

  Composer: `se7enxweb/git_manager` · PHP )=8.0 · License: GPL-2.0-or-later · PHP · Fork of `brookinsconsulting/git_manager`

  </details>

- [jvamazonadvertising](https://github.com/se7enxweb/jvamazonadvertising) - JV Amazon Advertising allows you to query Amazon huge product catalog by using Amazon Product Advertising API.

  <details><summary>🤝 Official Community Project</summary>

  Monetize your website by silently querying Amazon catalog and providing sponsored links !

  To be able to use this extension, you need to be registered as a developer at Amazon. To provide sponsored links and therefore start making money by advertising Amazon Products, you need to subscribe to Amazon affiliate program.

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `lolautruche/jvamazonadvertising-ls` · License: GPL-2.0 · PHP · Fork of `lolautruche/jvamazonadvertising`

  </details>

- [nghybridworkshop](https://github.com/se7enxweb/nghybridworkshop) - Exponential Summer Camp 2014 workshop repo.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `netgen/nghybridworkshop` · License: GPL-2.0 · PHP · Fork of `netgen/nghybridworkshop`

  </details>

- [noveniniupdate](https://github.com/se7enxweb/noveniniupdate) - Exponential extension allowing "environment switching". Very useful when INI settings are different between, for example, your dev server and your production server.

  <details><summary>☑️ Officially Approved</summary>

  Noven INI Update switches an Exponential installation's configuration from one environment to another (local, dev, preprod, prod ...).

  It is for teams that move one code base between several servers and are tired of editing site.ini.append.php, file.ini.append.php and config.php by hand after each copy.

  The Exponential legacy installer places the package in extension/noveniniupdate.

  Composer: `se7enxweb/noveniniupdate` · PHP )=8.0 · License: GPL-2.0-only · PHP · Fork of `lolautruche/noveniniupdate`

  </details>

- [nxc_dibs](https://github.com/se7enxweb/nxc_dibs) - Exponential DIBS payment gateway.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `se7enxweb/nxc_dibs` · PHP )=8.0 · PHP · Fork of `nxc/nxc_dibs`

  </details>

- [nxc_extensions](https://github.com/se7enxweb/nxc_extensions) - Exponential 4.x extension which provides the ability to set extensions order in the admin.

  <details><summary>⛔ Officially Deprecated</summary>

  Composer: `se7enxweb/nxc_extensions` · PHP )=8.0 · PHP · Fork of `nxc/nxc_extensions`

  </details>

- [nxc_saferpay](https://github.com/se7enxweb/nxc_saferpay) - Exponential 4.x extension: Saferpay (SIX Payment Services) integration.

  <details><summary>☑️ Officially Approved</summary>

  The extension does not include a shop payment workflow event: you start a payment from your own PHP code, as shown under Usage.

  The Exponential legacy installer places the extension in extension/nxc_saferpay.

  The extension reads saferpay.ini. Do not edit the copy in extension/nxcsaferpay/settings/; put your values in settings/override/saferpay.ini.append.php.

  Composer: `se7enxweb/nxc_saferpay` · PHP )=8.0 · PHP · Fork of `nxc/nxc_saferpay`

  </details>

- [nxc_saferpay_gw](https://github.com/se7enxweb/nxc_saferpay_gw) - Exponential 4.x extension: redirect gateway for Saferpay (SIX Payment Services) integration.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/nxc_saferpay_gw` · PHP )=8.0 · PHP · Fork of `nxc/nxc_saferpay_gw`

  </details>

- [owshop](https://github.com/se7enxweb/owshop) - Shop for Exponential.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/owshop` · PHP )=8.0 · PHP · Fork of `Open-Wide/owshop`

  </details>

- [sevenx_payment_stripe](https://github.com/se7enxweb/sevenx_payment_stripe) - Stripe Payment Element gateway for Exponential CMS / Exponential 4. Integrates the Stripe PaymentIntents API and Stripe.js Payment Element into the Exponential shop workflow.

  <details><summary>✅ Officially Supported</summary>

  A Stripe payment gateway extension for Exponential. Provides an alternative payment gateway using the modern Stripe Payment Element — a single, embedded UI that supports cards, Apple Pay, Google Pay, Link, and every Stripe-supported payment method with zero ...

  The extension integrates with the Exponential shop workflow event system. When a customer reaches the payment step, Exponential calls loadForm() on the gateway class, which renders the Stripe Payment Element.

  Composer: `se7enxweb/sevenx_payment_stripe` · PHP )=8.0.0 · License: GPL-2.0-or-later · PHP

  </details>

- [sevenx_paypal](https://github.com/se7enxweb/sevenx_paypal) - PayPal Checkout extension for Exponential on PayPal's current REST APIs (Orders v2, Payments v2, Webhooks v1): shop gateway, buttons, authorize-then-capture, refunds, verified webhooks.

  <details><summary>✅ Officially Supported</summary>

  It replaces nothing it does not need to: a shop keeps its card gateway (Stripe, for example) as the default and gets the PayPal buttons next to it. It does not use the classic ezpaypal redirect, IPN or the NVP/SOAP APIs.

  Amounts are always computed on the server; nothing the browser sends is trusted. Credentials live in the kernel's secret store (Setup ) Secrets), never in INI files.

  Composer: `se7enxweb/sevenx_paypal` · PHP )=8.0 · License: GPL-2.0-or-later · PHP

  </details>

- [xrowcoupon](https://github.com/se7enxweb/xrowcoupon) - Coupons for Exponential CMS Store.

  <details><summary>🤝 Official Community Project</summary>

  This Exponential webshop compatible solution provides the basics and advanced needs of coupon code customers. Providing for greater customization of the base web shop solution.

  This extension is now compatible and tested with Exponential 5.x+ (Legacy) and PHP 8.2.11

  This solution depends on this extension being loaded in your settings/override/site.ini.append.php

  To use this solution you must first regenerate autoloads for your installation

  Composer: `brookinsconsulting/xrowcoupon` · PHP )=5.0.0 · License: GPL-2.0+ · PHP · Fork of `brookinsconsulting/xrowcoupon`

  </details>

### Newsletter and mail

Newsletters, mailing lists, notifications and mail transport for Exponential sites, led by the CJW Newsletter.

- [autonotifications](https://github.com/se7enxweb/autonotifications) - Exponential extension to add automatic notifications when a user registers.

  <details><summary>☑️ Officially Approved</summary>

  Exponential extension to add automatic notification settings when a user registers, including digest settings.

  You can choose the user group and subtrees, it will add the notification on the subtrees only if the user is in the group.

  a. Copy the autonotifications folder to the extension folder.

  Composer: `se7enxweb/autonotifications` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP · Fork of `eab-dev/autonotifications`

  </details>

- [bccontentdiffnotifications](https://github.com/se7enxweb/bccontentdiffnotifications) - An extension based solution for providing detailed content diff email notifications. Have you ever wished that the email notifications sent from Exponential gave you more insight into the context or content of the ...

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/bccontentdiffnotifications` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/bccontentdiffnotifications`

  </details>

- [cjw_newsletter](https://github.com/se7enxweb/cjw_newsletter) - Exponential 6.x Newsletter Solution Extension (Stable).

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  CJW Newsletter is the newsletter system of Exponential. Newsletter editions are ordinary content (lists, editions and articles in the content tree), visitors subscribe to lists with a double opt-in, editions go out from the cron in the background, and ...

  It is for site owners and editors who want to send newsletters from the same system as their web site, and for developers who need a newsletter they can theme, extend and run from the console.

  The legacy extension installer puts the files in extension/cjw_newsletter.

  Composer: `se7enxweb/cjw_newsletter` · PHP )=8.0 · License: GPL-2.0-or-later · PHP · Fork of `cjw-network/cjw_newsletter`

  </details>

- [createsubtreenotificationruleevent](https://github.com/se7enxweb/createsubtreenotificationruleevent) - Fork of.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/createsubtreenotificationruleevent` · PHP )=8.0 · PHP · Fork of `Opencontent/createsubtreenotificationruleevent`

  </details>

- [eabmcsubscribe](https://github.com/se7enxweb/eabmcsubscribe) - Exponential extension allowing users to sign up to Mailchimp.

  <details><summary>🤝 Official Community Project</summary>

  Exponential 'legacy' extension providing a form allowing users to subscribe to Mailchimp.

  This Exponential 'legacy' extension provides a form allowing users to subscribe to Mailchimp. It is based on v2 of the MailChimp API and includes version 2.0.6 of the official client/wrapper.

  Otherwise, download and copy the eabmcsubscribe folder to the extension folder.

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `eab/mailchimpsubscribe` · License: GPL-2.0 · PHP · Fork of `eab-dev/eabmcsubscribe`

  </details>

- [expcomponents-mail](https://github.com/se7enxweb/expcomponents-mail) - Exponential's maintained fork of Zeta Components Mail.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  The component allows you construct and/or parse Mail messages conforming to the mail standard. It has support for attachments, multipart messages and HTML mail. It also interfaces with SMTP to send mail or IMAP, POP3 or mbox to retrieve e-mail.

  This is the Exponential Components fork of zetacomponents/Mail, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components Mail component on current PHP versions.

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-mail` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/Mail`

  </details>

- [eznewsletter](https://github.com/se7enxweb/eznewsletter) - Ongoing development efforts of the eznewsletter tool.

  <details><summary>⛔ Officially Deprecated</summary>

  eZ Newsletter (eznewsletter) is a newsletter extension for Exponential 6.x. Editors write a newsletter issue as an ordinary content object, choose who receives it, preview it, and a cronjob sends it to the subscribers of one or more subscription lists.

  It is meant for site owners and integrators who want newsletters managed inside the CMS rather than in an external mailing service.

  Composer: `se7enxweb/eznewsletter` · PHP )=8.0 · License: GPL-2.0-only · PHP · Fork of `xrowgmbh/eznewsletter` · Replaced by `se7enxweb/cjw_newsletter`

  </details>

- [novennotification](https://github.com/se7enxweb/novennotification) - Exponential 4 / 5LE extension to display or delete notifications for users. Forked from.

  <details><summary>☑️ Officially Approved</summary>

  An Exponential extension that lets an administrator see and manage the notification settings of other users: which items they are subscribed to, and how they receive the notification digest.

  It is useful when a user receives mail they no longer want and cannot change it themselves, when you clean up subscriptions of users who left, or when support staff need to see why somebody gets (or does not get) notification mail.

  Composer: `se7enxweb/novennotification` · PHP )=8.0 · License: GPL-2.0-only · Smarty · Fork of `eab-dev/novennotification`

  </details>

- [ocmailalert](https://github.com/se7enxweb/ocmailalert) - Permette l'invio di mail in base ai risultati di un query ocopendata.

  <details><summary>🤝 Official Community Project</summary>

  Estensione per Exponential per impostare l'invio di mail in base al risultato di una query eseguita con ocopendata

  L'estensione installa in ambiente di backend un nuovo elemento nel menu principale "Mail alert", attraverso cui si accede alla lista delgi alert attivi. Dal menu di sinistra è possibile inserire un nuovo alert tramite la voce di menu 'Configure new alert'.

  Tutti i campi sono obbligatori. Il sistema valida anche se la query inserita è scritta correttamente.

  Composer: `opencontent/ocmailalert-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocmailalert`

  </details>

- [ocmailchimp](https://github.com/se7enxweb/ocmailchimp) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `se7enxweb/ocmailchimp` · PHP )=8.0 · PHP · Fork of `OpencontentCoop/ocmailchimp`

  </details>

- [openpa_newsletter](https://github.com/se7enxweb/openpa_newsletter) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/openpa_newsletter-ls` · License: GPL-2.0 · Smarty · Fork of `OpencontentCoop/openpa_newsletter`

  </details>

- [OWNewsletter](https://github.com/se7enxweb/OWNewsletter) - Newsletter extension for Exponential 4.x based on CJW Newsletter.

  <details><summary>⛔ Officially Deprecated</summary>

  OWNewsletter is a complete newsletter system for Exponential. Editors write newsletter editions as ordinary content objects; visitors subscribe to mailing lists on the site and confirm by email; a cron job builds the mails and sends them in batches, with ...

  It is for site owners who want to keep their subscribers, their newsletters and their archive inside the CMS instead of a third-party mailing service.

  The Exponential legacy installer places the extension in extension/ownewsletter. Then continue with step 2 of the manual installation.

  Composer: `se7enxweb/ownewsletter` · PHP )=8.0 · License: GPL-2.0-only · PHP · Fork of `Open-Wide/OWNewsletter` · Replaced by `se7enxweb/cjw_newsletter`

  </details>

- [xrowmailchange](https://github.com/se7enxweb/xrowmailchange) - Extension which provides a proper e-mail change workflow for users.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/xrowmailchange` · PHP )=8.0 · PHP · Fork of `xrowgmbh/xrowmailchange`

  </details>

### Security and users

Login, two-factor authentication, single sign-on, captchas, spam protection, the request shield firewall, permissions and user management.

- [AdminAid](https://github.com/se7enxweb/AdminAid) - The functionality to log in as any user from admin user, without password. Also gives a detailed overview of content object data, an easy interface for translation of content classes, functionality for searching for ...

  <details><summary>☑️ Officially Approved</summary>

  It is meant for developers, integrators and site administrators who debug a site, look for the object behind an ID in a log message, or translate content classes. In the admin4 design the tab shows the question-circle icon.

  AdminAid has no database tables of its own and needs no other extension.

  The extension must be installed in a directory named adminaid (lowercase): its settings register the module and the templates under that name (ExtensionRepositories()=adminaid, DesignExtensions()=adminaid).

  Composer: `se7enxweb/adminaid` · PHP )=8.0 · License: GPL-2.0-only · Smarty · Fork of `brookinsconsulting/AdminAid`

  </details>

- [bcmemberofrole](https://github.com/se7enxweb/bcmemberofrole) - BC Member of Role - Exponential Template Operator Extension.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/bcmemberofrole` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/bcmemberofrole`

  </details>

- [bcuserpasswordcheck](https://github.com/se7enxweb/bcuserpasswordcheck) - BC User Password Check is a true Exponential extension that provides a login handler, module view replacement for user/login to provide for additional login user management rule enforcement.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/bcuserpasswordcheck` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/bcuserpasswordcheck`

  </details>

- [bugmebar](https://github.com/se7enxweb/bugmebar) - Exponential extension providing a cookie based pop-up notice.

  <details><summary>☑️ Officially Approved</summary>

  Exponential extension providing a cookie based pop-up notice. Based on jquery.bugmebar and jquery.cookie

  {literal} // Please click here for more details  // message that goes inside the bug me bar }; }; //))) {/literal}

  Composer: `se7enxweb/bugmebar` · PHP )=8.0 · JavaScript · Fork of `eab-dev/bugmebar`

  </details>

- [eabresetusersmail](https://github.com/se7enxweb/eabresetusersmail) - CLI script to reset email address of all Exponential users.

  <details><summary>🤝 Official Community Project</summary>

  This extension provides a command line script which will reset all user emails to one email address. This is useful when copying a live website to a test environment and you don't want the users to receive notification emails etc from the test system.

  It also provides a command line script to reset a user's password.

  This extension is provided as is, completely free of use and charge.

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `se7enxweb/eabresetusersmail` · PHP )=8.0 · PHP · Fork of `eab-dev/eabresetusersmail`

  </details>

- [exp_request_shield](https://github.com/se7enxweb/exp_request_shield) - Request-shield for Exponential: a mini web application firewall that decides every request before the kernel starts, with Setup ) Request shield in the admin.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  A filter in front of an Exponential site. It decides every request before the kernel starts: it turns away scanners, floods and stray form posts, keeps page caches clean and makes bots pay with a browser check, for a few microseconds per request and on any ...

  Every decision names its rule in the log, on the dashboard and in trace.

  Each of these is a few lines in the site's rule file, with examples that prove them. doc/cookbook.md has every one ready to copy; doc/reference.md lists every rule line and setting with its default.

  Composer: `se7enxweb/exp_request_shield` · PHP )=7.4 · License: GPL-2.0-or-later · PHP

  </details>

- [expcomponents-authentication](https://github.com/se7enxweb/expcomponents-authentication) - Exponential's maintained fork of Zeta Components Authentication.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  The purpose of the Authentication component is to provide support for different means of identification and authentication of users using different providers and protocols.

  This is the Exponential Components fork of zetacomponents/Authentication, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components Authentication component on current PHP versions.

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-authentication` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/Authentication`

  </details>

- [expcomponents-authentication-database-tiein](https://github.com/se7enxweb/expcomponents-authentication-database-tiein) - Exponential's maintained fork of Zeta Components AuthenticationDatabaseTiein.

  <details><summary>⏳ Status pending</summary>

  The purpose of the Authentication component is to provide support for different means of identification and authentication of users using different providers and protocols.

  This is the Exponential Components fork of zetacomponents/AuthenticationDatabaseTiein, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components Authentication Database Tiein component on current ...

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-authentication-database-tiein` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/AuthenticationDatabaseTiein`

  </details>

- [exponential.packages.exponential.earth](https://github.com/se7enxweb/exponential.packages.exponential.earth) - 7x Exponential Package Server - Installation / Addons Packages for Exponential CMS. Actively Maintained! This server is tied to the individual Exponential 6 Setup Wizard Installation Configuration Process used only once ...

  <details><summary>⏳ Status pending</summary>

  Exponential CMS - Installation Setup Wizard - Packages Repository

  The packages provided are required by Exponential 6 / Exponential Legacy CMS

  Fork of `ezpublishlegacy/packages.ezpublishlegacy.com`

  </details>

- [eZGithub](https://github.com/se7enxweb/eZGithub) - This extension allow you to list gists and repositories from GitHub to your Exponential website. It could display informations about users too.

  <details><summary>☑️ Officially Approved</summary>

  A companion extension for accessing your datas within eZ Publish.

  Configuration is made in ezgithub.ini. Please take a look at the original file in the settings folder of this extension.

  Composer: `se7enxweb/ezgithub` · PHP )=8.0 · PHP · Fork of `lolautruche/eZGithub`

  </details>

- [ezgpg](https://github.com/se7enxweb/ezgpg) - EZ GPG is an extension which provides simple, transparent, secure (openpgp compatible) encryption and decryption functionality to Exponential using the GNU Privacy Guard, GPG.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ezgpg` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP · Fork of `brookinsconsulting/ezgpg`

  </details>

- [ezopenid](https://github.com/se7enxweb/ezopenid) - OpenId integration extension for Exponential.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `novactive/ezopenid` · License: OSL-3 · PHP · Fork of `Novactive/ezopenid`

  </details>

- [ezswarm](https://github.com/se7enxweb/ezswarm) - Integration with Swarm server to retrieve user accounts.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ezswarm` · License: OSL-3.0 · JavaScript · Fork of `Novactive/ezswarm`

  </details>

- [ezwt](https://github.com/se7enxweb/ezwt) - Exponential Website Toolbar - A useful editor control gui frontend control station for content changes on your user websites without needing the admin or editor siteaccesses. Great for smart editors!

  <details><summary>⛔ Officially Deprecated</summary>

  Copy the ezwt extension to your existing Exponential installation, then enable it in the Administration Interface (in the Extensions menu under the Setup tab).

  {def $userhash = concat( $currentuser.roleidlist/implode( '' ), '', $currentuser.limitedassignmentvaluelist/implode( '_' ) )}

  Wrapping cache blocks around eZ Website Toolbar in pagelayout.tpl template prevent additional SQL calls to database server.

  Composer: `se7enxweb/ezwt` · License: GPL-2.0-or-later · Smarty · Fork of `ezsystems/ezwt-ls-extension` · Replaced by `se7enxweb/expwt`

  </details>

- [hcaptcha](https://github.com/se7enxweb/hcaptcha) - A hCaptcha Exponential datatype that can be used in user registartion, editing content and information collection. This solution is based on an original creation by Bruce Morrison.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  hCaptcha is an extension that allows the integration of the hCaptcha anti-spam CAPTCHA service in your Exponential content objects.

  hCaptcha provides a hCaptcha datatype that can be used in editing content and information collection.

  Over 60 million CAPTCHAs are solved every day by people around the world.

  hCaptcha offers a comparable service as the Google reCAPTCHA solution.

  Composer: `se7enxweb/hcaptcha` · PHP )=7.2.0 · License: GPL-2.0-or-later · PHP

  </details>

- [netgen-enhancedezbinaryfile](https://github.com/se7enxweb/netgen-enhancedezbinaryfile) - The Enhanced eZBinaryfile datatype makes it possible to use the information collector functionality to allow (anonymous) users to send/upload files as attachments.

  <details><summary>⛔ Officially Deprecated</summary>

  This file may be distributed and/or modified under the terms of the GNU General Public License version 2 as published by the Free Software Foundation and appearing in the file LICENSE.GPL included in the packaging of this file.

  This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

  Composer: `netgen/enhancedezbinaryfile` · License: GPL-2.0-only · PHP · Fork of `netgen/enhancedezbinaryfile`

  </details>

- [ngconnect](https://github.com/se7enxweb/ngconnect) - Netgen Connect is a simple Exponential extension able to provide user sign in by using social network authentication and authorization.

  <details><summary>🤝 Official Community Project</summary>

  After installing the extension and including its template in your pagelayout, users are presented with buttons which take them to social network of their choice so they can authenticate themselves and authorize you to access their information.

  You can configure this extension by changing the values in ngconnect.ini, or, better yet (and recommended way), by overriding ngconnect.ini and configure desired settings in your override.

  Before using the extension, you need to create Facebook, Twitter or Tumblr apps and have their consumer keys and secrets ready.

  Composer: `netgen/ngconnect` · License: GPL-2.0 · PHP · Fork of `netgen/ngconnect`

  </details>

- [nginfocollector](https://github.com/se7enxweb/nginfocollector) - An Exponential extension that integrates GDPR features into Exponential collected information.

  <details><summary>☑️ Officially Approved</summary>

  nginfocollector is an Exponential extension that integrates some features required to fulfill General Data Protection Regulation (GDPR) capabilities into Exponential Legacy.

  This extension works with eZ Platform with Legacy Bridge installed, using either legacy admin interface or Netgen Admin UI, and with pure legacy installation.

  Composer: `se7enxweb/nginfocollector` · License: GPL-2.0-only · Smarty · Fork of `netgen/nginfocollector`

  </details>

- [ngsuggest](https://github.com/se7enxweb/ngsuggest) - This extension implements drop down suggestions on search fields using eZ Find/Solr facets. When user starts to type letters in search box suggestions are shown as drop down bellow.

  <details><summary>☑️ Officially Approved</summary>

  This extension implements drop down suggestions on search fields using eZ Find/Solr facets. When user starts to type letters in search box suggestions are shown as drop down bellow. Suggestions are sorted by number of occurance in index.

  Extension is based on jQuery component and runs smoothly with eZ JS Core.

  For better faceting results we created new type of field for Solr. Existing ezfdftext can be used but it likes to concatenate words so suggestions will not be relevant.

  Composer: `se7enxweb/ngsuggest` · PHP )=8.0 · JavaScript · Fork of `netgen/ngsuggest`

  </details>

- [nxc_captcha](https://github.com/se7enxweb/nxc_captcha) - Exponential Captcha datatype.

  <details><summary>🤝 Official Community Project</summary>

  NXC Captcha is a flexible solution that protects your site from spam robots. Examples gallery is available at

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `opencontent/nxc_captcha-ls` · License: GPL-2.0 · JavaScript · Fork of `Opencontent/nxc_captcha`

  </details>

- [nxc_master_password](https://github.com/se7enxweb/nxc_master_password) - This extension allows you to login by any user using one master password.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `se7enxweb/nxc_master_password` · PHP )=8.0 · PHP · Fork of `nxc/nxc_master_password`

  </details>

- [occaslogin](https://github.com/se7enxweb/occaslogin) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/occaslogin-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/occaslogin`

  </details>

- [occhangeloginname](https://github.com/se7enxweb/occhangeloginname) - Repository of the occhangeloginname project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/occhangeloginname` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/occhangeloginname`

  </details>

- [occookielaw](https://github.com/se7enxweb/occookielaw) - L'estensione inietta automaticamente nel pagelayout il template occookielaw/design/standard/templates/injectinpage_layout.tpl ricavato da.

  <details><summary>☑️ Officially Approved</summary>

  L'estensione inietta automaticamente nel pagelayout il template occookielaw/design/standard/templates/injectinpage_layout.tpl ricavato da

  Non serve inserire template a mano, il filtro di output sostituisce il testo con il contenuto del template.

  Composer: `se7enxweb/occookielaw` · License: GPL-2.0 · Smarty · Fork of `OpencontentCoop/occookielaw`

  </details>

- [occrosslogin](https://github.com/se7enxweb/occrosslogin) - Cross login functionality for distinct siteaccess of EzPublish.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/occrosslogin` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/occrosslogin`

  </details>

- [ocdedalogin](https://github.com/se7enxweb/ocdedalogin) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocdedalogin-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocdedalogin`

  </details>

- [ocgdprtools](https://github.com/se7enxweb/ocgdprtools) - L'estensione installa un datatype per collezionare accettazioni di informative a livello di oggetti e di infocollector.

  <details><summary>☑️ Officially Approved</summary>

  Nell'interfaccia di edit dell'attributo di classe viene richiesto l'inserimento di un testo, di un link e di un testo del link. Il testo dovrebbe essere qualcosa come: "Ho preso visione del testo dell'informativa e ne acccetto tutte le clausole" Il link deve ...

  L'estensione utilizza l'event listeners request/input per intercettare le richieste non contestualizzate in un oggetto: ad esempio il notification/settings o lo shop/userregister

  I listeners vanno configurati in gdprtools.ini per dire quali url intercettare e quando un bottone viene premuto

  Composer: `se7enxweb/ocgdprtools` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocgdprtools`

  </details>

- [ocrecaptcha](https://github.com/se7enxweb/ocrecaptcha) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocrecaptcha-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocrecaptcha`

  </details>

- [ocsimpleldaploginhandler](https://github.com/se7enxweb/ocsimpleldaploginhandler) - L'estensione espone un Login handler che esegue solo il bind con username e password sul server ldap configurato. Non crea utenti né gruppi: gli utenti devo già essere presenti nel sistema.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ocsimpleldaploginhandler` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocsimpleldaploginhandler`

  </details>

- [OWLanguageRedirect](https://github.com/se7enxweb/OWLanguageRedirect) - A template operator which allows to redirect to the user favorite language.

  <details><summary>☑️ Officially Approved</summary>

  OWLanguageRedirect detects the browser language, and redirects the user request to the user favorite language.

  If the user switches in another language, his preference is saved in a cookie.

  When the current siteaccess language is different of user language, user is redirected to the siteaccess corresponding to the user language.

  OWLanguageRedirect détecte la langue par défaut du navigateur et redirige l'utilisateur vers sa langue préférée.

  Composer: `se7enxweb/owlanguageredirect` · PHP )=8.0 · PHP · Fork of `Open-Wide/OWLanguageRedirect`

  </details>

- [OWMigration](https://github.com/se7enxweb/OWMigration) - OW Migration provide an API to migrate content classes, roles, workflows en object states on eZ publish.

  <details><summary>☑️ Officially Approved</summary>

  OWMigration brings versioned, repeatable migrations to Exponential 6.x. Instead of clicking content classes, roles, workflows and object states together by hand on every server, you describe the changes in small PHP classes, keep them in your extension next ...

  It also adds a Migrations tab to the administration (shown with the database icon in the admin4 design) that writes those migration classes for you from what already exists in the database, and shows which migration version each extension is at.

  Composer: `se7enxweb/owmigration` · PHP )=8.0 · License: GPL-2.0-only · PHP · Fork of `Open-Wide/OWMigration`

  </details>

- [recaptcha](https://github.com/se7enxweb/recaptcha) - A reCAPTCHA Exponential datatype that can be used in user registartion, editing content and information collection. This solution was originally created by Bruce Morrison.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  reCAPTCHA is an extension that allows the integration of the reCAPTCHA anti-spam CAPTCHA service in your Exponential content objects. reCAPTCHA provides a reCAPTCHA datatype that can be used in editing content and information collection.

  reCAPTCHA is a project of the School of Computer Science at Carnegie Mellon University.

  If you already have the (ExtensionSettings) block, just add the second line.

  Composer: `se7enxweb/recaptcha` · PHP )=7.2.0 · License: GPL-2.0-or-later · PHP · Fork of `brookinsconsulting/recaptcha`

  </details>

- [sevenx_authentication_2fa](https://github.com/se7enxweb/sevenx_authentication_2fa) - Two-factor authentication (TOTP / email OTP) and OAuth social-login handler solutions for Exponential 6.x CMS.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  7x Two-Factor and Social Authentication extension for Exponential 6.x.

  sevenxauthentication2fa adds two-factor authentication and OAuth social-login handlers to Exponential 6.x. It is built to work on Exponential 6.x installations with minimal dependencies, while remaining compatible with PHP 8.5.8.

  Then activate the extension and regenerate autoloads as described above.

  Composer: `se7enxweb/sevenx_authentication_2fa` · PHP )=8.0.0 · License: GPL-2.0-or-later · PHP

  </details>

- [superuser](https://github.com/se7enxweb/superuser) - The super user login handler allows you to log in to each user account with one super password.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `se7enxweb/superuser` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/superuser`

  </details>

- [syndication](https://github.com/se7enxweb/syndication) - Exponential "syndication" extension provides content synchronization from one Exponential installations to another via Soap configured on both instalations of Exponential.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Syndication copies content from one Exponential site to another. One site exports parts of its content tree as feeds; other sites import those feeds over SOAP and create (or update) the same objects in their own content tree.

  Everything is managed from the Syndication tab of the administration (shown with the rss icon in admin4), from the console, and from two cronjob parts.

  Composer: `se7enxweb/syndication` · PHP )=8.0 · License: GPL-2.0-or-later · PHP

  </details>

- [xrowcaptcha](https://github.com/se7enxweb/xrowcaptcha) - Accessible logical captcha technolgy that can protect all your forms automaticly without the need of modifing code.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `xrow/xrowcaptcha-ls` · License: GPL-2.0 · PHP · Fork of `xrowgmbh/xrowcaptcha`

  </details>

- [xrowpiwik](https://github.com/se7enxweb/xrowpiwik) - Integration Exponential and piwik. An alternative to eZOdoscope. Compliant with european privacy laws.

  <details><summary>☑️ Officially Approved</summary>

  xrowpiwik connects an Exponential site to a Piwik web analytics server. Piwik is the open source analytics platform that is known as Matomo today.

  It is meant for site administrators who already run, or want to run, their own Piwik or Matomo server and want the statistics next to their content.

  The package type is ezpublish-legacy-extension, so the installer (se7enxweb/ezpublish-legacy-installer) places it in extension/xrowpiwik.

  Composer: `se7enxweb/xrowpiwik` · PHP )=8.0 · License: GPL-2.0-only · PHP · Fork of `xrowgmbh/xrowpiwik`

  </details>

- [xrowsecuredfiles](https://github.com/se7enxweb/xrowsecuredfiles) - In the Backend ( User-)Roles and Policies ) create a the policy for the role "Anonymous" with access to the Module "files" with Funtion "read" and Limitation "free".

  <details><summary>☑️ Officially Approved</summary>

  In the Backend ( User-)Roles and Policies ) create a the policy for the role "Anonymous" with access to the Module "files" with Funtion "read" and Limitation "free". Now do the same for the role "Member" and the Limitation "protected".

  Composer: `se7enxweb/xrowsecuredfiles` · PHP )=8.0 · PHP · Fork of `xrowgmbh/xrowsecuredfiles`

  </details>

### Search and SEO

Search engines and filters, Solr, sitemaps, meta data, feeds and statistics: everything that helps visitors and search engines find content.

- [autorss](https://github.com/se7enxweb/autorss) - Creates Exponential RSS Feeds via workflow event extension. Clever solution!

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/autorss` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP · Fork of `brookinsconsulting/autorss`

  </details>

- [bccleanuprss](https://github.com/se7enxweb/bccleanuprss) - BC Cleanup RSS is simple extension to clear rss feed caches, a common need for most Exponential websites.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/bccleanuprss` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/bccleanuprss`

  </details>

- [bcgooglesitemaps](https://github.com/se7enxweb/bcgooglesitemaps) - BC Google Sitemaps extension for Exponential creates an XML sitemap of an Exponential installation for the Google webmaster tools and other services using a cronjob or dynamic module view.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Composer: `se7enxweb/bcgooglesitemaps` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP · Fork of `brookinsconsulting/bcgooglesitemaps`

  </details>

- [bcrssfeeds](https://github.com/se7enxweb/bcrssfeeds) - BC RSS Feeds is an Exponential extension which provides a template operator and fetch functions that provide additional Exponential RSS feed functionality within templates.

  <details><summary>☑️ Officially Approved</summary>

  This extension implements a solution to provides a template operator and fetch functions that provide additional Exponential RSS feed functionality within templates.

  The complete license agreement is included in the LICENSE file.

  BC RSS Feeds is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 2 of the License or at your option a later version.

  Composer: `se7enxweb/bcrssfeeds` · PHP )=5.0.0 · License: GPL-2.0+ · PHP · Fork of `brookinsconsulting/bcrssfeeds`

  </details>

- [bcsoapsearch](https://github.com/se7enxweb/bcsoapsearch) - An extension to Exponential which cleanly provides solutions by providing a simple soap webservice search of Exponential website content through the eZ Search engine.

  <details><summary>⛔ Officially Deprecated</summary>

  Composer: `se7enxweb/bcsoapsearch` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/bcsoapsearch`

  </details>

- [children_indexer](https://github.com/se7enxweb/children_indexer) - Ezpublish extension: Allowing you to index subitems as an attribute of the parent node. It also work with eZfind.

  <details><summary>☑️ Officially Approved</summary>

  The original works only with built in searchEngine, whereas mine works with ezFind too.

  Composer: `se7enxweb/children_indexer` · PHP )=8.0 · PHP · Fork of `nxc/children_indexer`

  </details>

- [eaberrorpages](https://github.com/se7enxweb/eaberrorpages) - Simple Exponential extension providing a template with a search box for "Page Not Found" errors.

  <details><summary>☑️ Officially Approved</summary>

  Translations in English, French and Chinese (both simplified and traditional) are provided.

  Composer: `se7enxweb/eaberrorpages` · PHP )=8.0 · Smarty · Fork of `eab-dev/eaberrorpages`

  </details>

- [expcomponents-feed](https://github.com/se7enxweb/expcomponents-feed) - Exponential's maintained fork of Zeta Components Feed.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  This component handles parsing and creating RSS1, RSS2 and Atom feeds, with support for different feed modules (dc, content, creativeCommons, geo, iTunes).

  This is the Exponential Components fork of zetacomponents/Feed, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components Feed component on current PHP versions.

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-feed` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/Feed`

  </details>

- [ezfind](https://github.com/se7enxweb/ezfind) - EZ Find LS replaces the built-in database search of Exponential with Apache Solr. It is for site owners and developers who want search results ranked by relevance, the search words highlighted in the results, facets ...

  <details><summary>✅ Officially Supported</summary>

  eZ Find LS replaces the built-in database search of Exponential with Apache Solr. It is for site owners and developers who want search results ranked by relevance, the search words highlighted in the results, facets narrow by content type, author, date ...

  It is a search engine plugin: once it is active, the normal content/search page, the admin search box and fetch( content, search ) all go through Solr, and the extension adds a richer fetch( ezfind, search ) for templates.

  Composer: `se7enxweb/ezfind` · PHP )=8.0 · License: GPL-2.0-or-later · PHP · Fork of `ezsystems/ezfind`

  </details>

- [ezmemcachedcluster](https://github.com/se7enxweb/ezmemcachedcluster) - (Deprecated) A previous labs feature for using memcache(d) for caching DFS Cluster metadata.

  <details><summary>⛔ Officially Deprecated</summary>

  (Deprecated) This extension adds cluster events support with Memcached backend server.

  If everything is OK, cluster queries count appearing in the debug output should be drastically reduced once cache has been generated (no query most of the time).

  You might consider PHPMemcachedAdmin for debugging purpose. It will help you check keys stored in Memcached.

  Composer: `se7enxweb/ezmemcachedcluster` · PHP )=8.0 · PHP · Fork of `ezcommunity/ezmemcachedcluster`

  </details>

- [ezplatformsearch](https://github.com/se7enxweb/ezplatformsearch) - EZ Platform Search is an Exponential extension that integrates eZ Platform search capabilities into Exponential.

  <details><summary>🤝 Official Community Project</summary>

  eZ Platform Search is an Exponential extension that integrates eZ Platform search capabilities into Exponential legacy.

  This extension is useful when you wish to run eZ Platform with legacy administration installed and you don't want to maintain two search indexes, one for eZ Platform and one for legacy.

  This extension is aiming to support only legacy search with SearchViewHandling configuration value set to default, thus it will not work if you directly used eZ Find (either in PHP or templates).

  Composer: `netgen/ezplatformsearch` · License: GPL-2.0-only · PHP · Fork of `netgen/ezplatformsearch`

  </details>

- [ezpublish-event](https://github.com/se7enxweb/ezpublish-event) - Event Management Extension for eZ Publish. Extensive Event Datamodel / UI / Search.

  <details><summary>☑️ Officially Approved</summary>

  An event will be saved in eZ as one object and one doc per day in Solr.

  You have to add a fieldtype (name e.g ezpevent) to your event class. Here you can set "from to"-dates wich are included and also excluded.

  Composer: `se7enxweb/ezpublish-event` · License: GPL-2.0 · PHP · Fork of `xrowgmbh/ezpublish-event`

  </details>

- [ezrssfeed](https://github.com/se7enxweb/ezrssfeed) - The extension contains a configurable rssfeed toolbar for displaying rssfeeds on your site. It also contains a rssfeed template operator for fetching rssfeeds into a template.

  <details><summary>🤝 Official Community Project</summary>

  The eZRSSFeed extension contains a configurable rssfeed toolbar for displaying rssfeeds on your site. It also contains a rssfeed template operator for fetching rssfeeds into a template

  The complete license agreement is included in the LICENSE file.

  eZ RSS Feed is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 2 of the License or at your option a later version.

  Composer: `brookinsconsulting/ezrssfeed` · PHP )=5.0.0 · License: GPL-2.0+ · PHP · Fork of `brookinsconsulting/ezrssfeed`

  </details>

- [eztagfeed](https://github.com/se7enxweb/eztagfeed) - Create RSS feeds in Exponential using tags.

  <details><summary>☑️ Officially Approved</summary>

  Instead of the tag id, you can also use the keyword, see the examples below

  Copy the files in the extension directory and enable the extension.

  In the standard configuration, the RSS feed contains max. 20 items, and only folders, articles, and links. You can change this by appending or overriding the eztagfeed.ini file, section FilterSettings.

  Suppose you have the following tag structure, with the ID in brackets.

  Composer: `se7enxweb/eztagfeed` · License: GPL-2.0 · PHP · Fork of `harryonline/eztagfeed`

  </details>

- [googlesitemapgenerator](https://github.com/se7enxweb/googlesitemapgenerator) - Exponential extension to generate Google Sitemaps, either on the fly or using a cron job.

  <details><summary>🤝 Official Community Project</summary>

  The only Exponential extension that can generate sitemaps suitable for Google News.

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `se7enxweb/googlesitemapgenerator` · PHP )=8.0 · Smarty · Fork of `eab-dev/googlesitemapgenerator`

  </details>

- [hwseo](https://github.com/se7enxweb/hwseo) - Exponential extension containing SEO helpers.

  <details><summary>☑️ Officially Approved</summary>

  HwSEO contains helpers used for SEO purposes in Exponential (tested and developed on community project 2011.7).

  Composer: `se7enxweb/hwseo` · PHP )=8.0 · PHP · Fork of `holzweg/hwseo`

  </details>

- [keyteq-sitemap-extension](https://github.com/se7enxweb/keyteq-sitemap-extension) - Small extension that will respond to /sitemap.xml.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/keyteq-sitemap-extension` · PHP )=8.0 · PHP · Fork of `Keyteq/sitemap-extension`

  </details>

- [mugodiskspace](https://github.com/se7enxweb/mugodiskspace) - The purpose of this extension is to place statistics about disk space directly on your Exponential dashboard (or in any template you want).

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/mugodiskspace` · PHP )=8.0 · PHP · Fork of `mugoweb/mugodiskspace`

  </details>

- [mugoobjectrelations](https://github.com/se7enxweb/mugoobjectrelations) - The Mugo Object Relations extension enables you to add cross reference metadata to your Exponential object relations.

  <details><summary>☑️ Officially Approved</summary>

  The Mugo Object Relations extension is meant to allow using cross reference metadata on your Exponential object relations.

  Composer: `se7enxweb/mugoobjectrelations` · PHP )=8.0 · PHP · Fork of `mugoweb/mugoobjectrelations`

  </details>

- [mugorss](https://github.com/se7enxweb/mugorss) - The extension is a framework for displaying and exporting RSS feeds in Exponential.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/mugorss` · License: GPL-2.0-only · PHP · Fork of `mugoweb/mugorss`

  </details>

- [ngindexer](https://github.com/se7enxweb/ngindexer) - Netgen indexer is an extension that allows storing of data from a certain set of content objects directly to Solr document of another content object.

  <details><summary>☑️ Officially Approved</summary>

  The main purpose of the extension is to facilitate simple but powerful faceted search that would otherwise require great deal of trouble to enable or would not be possible at all.

  You have a folder full of article classes and below each article you have many images. Every image has a selection attribute that tells you where the picture was taken ( home, office, city, vacation... )

  Composer: `se7enxweb/ngindexer` · License: GPL-2.0 · PHP · Fork of `netgen/ngindexer`

  </details>

- [nxc_ajax_search_example](https://github.com/se7enxweb/nxc_ajax_search_example) - This is the best practice tutorial examples of AJAX techniques within Exponential ideology.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/nxc_ajax_search_example` · PHP )=8.0 · PHP · Fork of `nxc/nxc_ajax_search_example`

  </details>

- [nxc_news_sitemap](https://github.com/se7enxweb/nxc_news_sitemap) - Repository of the nxc_news_sitemap project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/nxc_news_sitemap` · PHP )=8.0 · PHP · Fork of `nxc/nxc_news_sitemap`

  </details>

- [nxc_sitemap](https://github.com/se7enxweb/nxc_sitemap) - Generates sitemap in xml.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/nxc_sitemap` · PHP )=8.0 · PHP · Fork of `nxc/nxc_sitemap`

  </details>

- [nxc_view_from_ga](https://github.com/se7enxweb/nxc_view_from_ga) - Update views count from google analytics.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `se7enxweb/nxc_view_from_ga` · PHP )=8.0 · PHP · Fork of `nxc/nxc_view_from_ga`

  </details>

- [nxcmetatags](https://github.com/se7enxweb/nxcmetatags) - Adding metatags to specified classes.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/nxcmetatags` · PHP )=8.0 · PHP · Fork of `nxc/nxcmetatags`

  </details>

- [ocsearchtools](https://github.com/se7enxweb/ocsearchtools) - Extension for Exponential that uses eZFind to expose new features and views.

  <details><summary>⏳ Status pending</summary>

  Estensione per Exponential che utilizza eZFind per esporre nuove funzionalità e visualizzazioni

  Composer: `opencontent/ocsearchtools-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocsearchtools`

  </details>

- [OwFilterSearch](https://github.com/se7enxweb/OwFilterSearch) - Exponential solution.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/owfiltersearch` · PHP )=8.0 · Smarty · Fork of `Open-Wide/OwFilterSearch`

  </details>

- [OWRobotsTxt](https://github.com/se7enxweb/OWRobotsTxt) - Exponential extension.

  <details><summary>☑️ Officially Approved</summary>

  Extension : OWRobotsTxt v0.1beta Requires : Exponential 4.x.x (not tested on 3.X) Author : Open Wide

  OW RobotsTxt provide a content class and its override to manage robot.txt on production and no-production environnement.

  This program is free software; you can redistribute it and/or modify it under the terms of version 2.0 of the GNU General Public License as published by the Free Software Foundation.

  Composer: `se7enxweb/owrobotstxt` · PHP )=8.0 · PHP · Fork of `Open-Wide/OWRobotsTxt`

  </details>

- [OWSeo](https://github.com/se7enxweb/OWSeo) - Provides Search Engine Optimisation datatype for Exponential.

  <details><summary>🤝 Official Community Project</summary>

  Extension : OWSeo v1.0 Requires : Exponential 4.x.x (not tested on 3.X) Author : Open Wide

  If some content exists in these fields, it will overwrite default value.

  You can use OWSeo variables like "SiteName", "PathString" or "ContentName" in your rules

  It's also possible to use attribute names like "{attributeidentifier}" in rules to create dynamic content. You can use condition with "/" {attributeidentifier1/attribute_identifier2} : if a content is not defined, it will use the other field

  Composer: `se7enxweb/owseo` · PHP )=8.0 · PHP · Fork of `Open-Wide/OWSeo`

  </details>

- [SevenxExpPlatformNGSubtreeCopyWithLayouts](https://github.com/se7enxweb/SevenxExpPlatformNGSubtreeCopyWithLayouts) - Exponential Platform Nexus v5 / Ibexa DXP OSS + NG Layouts - Copy Subtree and Retain Section, Object State, NG Layout Assignment Meta Datas. Great for active developers!

  <details><summary>⏳ Status pending</summary>

  Ibexa's built-in LocationService::copySubtree() creates new locations with new IDs but loses three pieces of metadata that are not part of content versions: the Netgen Layouts resolver rules, the section assignment, and the object state assignments.

  The project's existing composer.json autoload entry "App\\": "src/" covers this namespace automatically — no additional PSR-4 entry is needed and none was added adding a second overlapping entry triggers Symfony's DebugClassLoader to double-include the bundle ...

  Composer: `se7enxweb/exp-platform-ng-subtree-copy-with-layouts` · PHP )=8.2 · License: GPL-2.0-or-later · PHP

  </details>

- [xrowanychart](https://github.com/se7enxweb/xrowanychart) - An AnyChart Implementation for eZ Publish. A powertool to create any kind of graphs, diagramms, charts and visual statistics.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `xrow/xrowanychart-ls` · License: GPL-2.0 · PHP · Fork of `xrowgmbh/xrowanychart`

  </details>

- [xrowfeed](https://github.com/se7enxweb/xrowfeed) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `se7enxweb/xrowfeed` · PHP )=8.0 · PHP · Fork of `xrowgmbh/xrowfeed`

  </details>

- [xrowmetadata](https://github.com/se7enxweb/xrowmetadata) - Add seo meta data and sitemap capabilites to Exponential Platform.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  After this the extension has been installed. You should be able to generate the sitemap using the runcronjobs.php script. See "xrowsitemap.ini" for more configuration options.

  Running cronjob part 'sitemap' Running extension/xrowmetadata/cronjobs/sitemap.php at: 14.10.2011 12:31 Generating Regular Sitemaps...

  Adding 578 nodes to the sitemap. 578 / 578 (+++++++++++++++++++++++++++++++++++++++++++++++++++++++++)) 100,00%

  Composer: `se7enxweb/xrowmetadata` · License: GPL-2.0-or-later · PHP · Fork of `brookinsconsulting/xrowmetadata`

  </details>

- [xrowuniversalsearch](https://github.com/se7enxweb/xrowuniversalsearch) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `xrow/xrowuniversalsearch-ls` · License: GPL-2.0 · PHP · Fork of `xrowgmbh/xrowuniversalsearch`

  </details>

### AI and MCP

Exponential Intelligence: AI content creation in the editor and Exponential Tron, the open MCP server that lets AI agents read and work with an Exponential site.

- [expai](https://github.com/se7enxweb/expai) - Exponential Intelligence An Exponential Powered AI Content Creation Engine for Exponential 6.0.15++. Great for project managers and content writers!

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Exponential Intelligence is a writing assistant for the administration interface of Exponential 6. Editors ask in plain language for new content or for changes write three short articles about our spring events under this folder, rewrite the intro of this ...

  Works on Apache with PHP-FPM and on Exponential Velocity, on every database engine of the kernel (MySQL/MariaDB, PostgreSQL, SQLite, Oracle, MongoDB), in the admin, admin3 and admin4 designs; translations eng-US and ger-DE.

  Composer: `se7enxweb/expai` · PHP )=8.0 · License: GPL-2.0-or-later · PHP

  </details>

- [tron](https://github.com/se7enxweb/tron) - Exponential Tron is The True Blue open MCP server layer of Exponential. stdio and streamable HTTP transports, per-user tokens, Exponential roles and policies, an audit log, and programs loaded by convention. By 7x.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  The MCP server layer of Exponential. Exponential Tron takes what an ordinary MCP connector offers and gives it an edge a content platform can trust: an AI agent works inside your Exponential installation as one of its real users, under that user's roles and ...

  The result: you can give an agent real work in a live installation, and still say exactly who it is, what it may do, until when, and what it did.

  Composer: `se7enxweb/tron` · PHP )=7.4 (8.6 · License: GPL-2.0-or-later · PHP

  </details>

### Themes and designs

Front-end and admin designs: the media, simple and React themes, the classic and responsive admin designs, Bootstrap integrations and design extensions.

- [cjw_bootstrap5](https://github.com/se7enxweb/cjw_bootstrap5) - Exponential Extension for full bootstrap 5 integration and BS Icons. Great for Designers!

  <details><summary>✅ Officially Supported</summary>

  Base frontend extension for Exponential 6 (Exponential fork) that ships Bootstrap 5 and Bootstrap Icons — fully local, with no CDN dependency. Contains pure, unmodified Bootstrap; it is not tied to any specific customer, theme or corporate design.

  The Bootstrap files themselves are unmodified vendor downloads from getbootstrap.com and icons.getbootstrap.com and are covered by the MIT license of the Bootstrap authors. The glue templates of this extension are GPLv2.

  Composer: `se7enxweb/cjw-bootstrap5` · PHP )=8.0 · License: GPL-2.0-or-later · SCSS

  </details>

- [cjw_themes_jumper](https://github.com/se7enxweb/cjw_themes_jumper) - Converted Exponential Platform Nexus v2.5+ media-site based design theme for Exponential Legacy / Exponential 6 - hand-maintained eZ4 templates, media design, template operators and siteaccess settings for the CJW JAC ...

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  The design starter for Exponential 6: the look of the Nexus v2 CJW starter site, ported to plain Exponential template code. It draws the starter content (the CJW starter siteaccesses, English and German) with v2's markup, stylesheets and scripts.

  The extension is a global extension ActiveExtensions(). Global are only the custom XML tags settings/content.ini.append.php, the image aliases, the design and the extension's own settings files, so every siteaccess the admin and the online editor ...

  See INSTALL.md to set it up and CHANGELOG.md for the releases.

  Composer: `se7enxweb/cjw_themes_jumper` · PHP )=8.0 · License: GPL-2.0-or-later · Smarty

  </details>

- [cjw_tmv](https://github.com/se7enxweb/cjw_tmv) - Extension Solution (Exponential Extension) Provides required tools to use the web service via cli cronjob tools and more!

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  The events of the TMV event database (Tourismusverband Mecklenburg-Vorpommern, infomax imxplatform JSON API) for Exponential 6, imported as content objects.

  The templates use the design starter of cjwthemesjumper (content/itemparts/image.tpl, parts/pager.tpl, the cjwi* image aliases).

  The classes come with the cjwmultisitedemocontent package (Nexus v2 TmvBundle package tmv_classes-1.0-1).

  See INSTALL.md; the changes per release are in CHANGELOG.md.

  Composer: `se7enxweb/cjw_tmv` · PHP )=8.0 · License: GPL-2.0-or-later · PHP

  </details>

- [itobjectsync](https://github.com/se7enxweb/itobjectsync) - Synchronization of content classes between siteaccess Synchronization of tags (eZTags) between siteaccess Ability to schedule the automatic import of new content from a repository on a specific tag (Theme).

  <details><summary>☑️ Officially Approved</summary>

  Possibilità di schedulare l'importazione automatica di nuovi contenuti da un repository su un tag (Tematica) specifico.

  Composer: `se7enxweb/itobjectsync` · License: GPL-2.0 · PHP · Fork of `trentinodigitale/itobjectsync`

  </details>

- [ocbootstrap](https://github.com/se7enxweb/ocbootstrap) - OpenContent Exponential Design Base.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `opencontent/ocbootstrap-ls` · License: GPL-2.0 · JavaScript · Fork of `OpencontentCoop/ocbootstrap`

  </details>

- [ocopendata_forms_design](https://github.com/se7enxweb/ocopendata_forms_design) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocopendata_forms_design-ls` · License: GPL-2.0 · CSS · Fork of `OpencontentCoop/ocopendata_forms_design`

  </details>

- [ocsocialdesign](https://github.com/se7enxweb/ocsocialdesign) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocsocialdesign-ls` · License: GPL-2.0 · CSS · Fork of `OpencontentCoop/ocsocialdesign`

  </details>

- [openpa_bootstrapitalia](https://github.com/se7enxweb/openpa_bootstrapitalia) - Tema per il CMS EzPublish compliant con le linee guida Design Italia.

  <details><summary>🤝 Official Community Project</summary>

  Estensione grafico-funzionale per Openpa conforme alle linee guida per i siti web della PA.

  Grazie a questa licenza, qualsiasi utente gode delle quattro libertà fondamentali: Libertà di eseguire il programma come si desidera, per qualsiasi scopo (libertà 0).

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `opencontent/openpa_bootstrapitalia-ls` · License: GPL-2.0 · JavaScript · Fork of `OpencontentCoop/openpa_bootstrapitalia`

  </details>

- [openpa_bootstrapitalia_simpatico](https://github.com/se7enxweb/openpa_bootstrapitalia_simpatico) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/openpa_bootstrapitalia_simpatico` · License: GPL-2.0 · JavaScript · Fork of `OpencontentCoop/openpa_bootstrapitalia_simpatico`

  </details>

- [openpa_designitalia](https://github.com/se7enxweb/openpa_designitalia) - Design per Openpa conforme alle linee guida per i siti web della PA .

  <details><summary>🤝 Official Community Project</summary>

  Design per Openpa conforme alle linee guida per i siti web della PA 

  NB: modifiche all'estensione comportano l'installazione di Node e di altri componenti. Tale installazione non vai mai eseguita su un server di produzione, le modifiche all'estensione vanno eseguite in locale o in un ambiente di sviluppo dedicato.

  Per poter compilare i sorgenti (CSS / JS) è richiesta l’installazione di Node.js / npm.

  Composer: `opencontent/openpa_designitalia-ls` · License: GPL-2.0 · Smarty · Fork of `OpencontentCoop/openpa_designitalia`

  </details>

- [openpa_designs](https://github.com/se7enxweb/openpa_designs) - Customizzazioni di design per openpa (comunweb).

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `opencontent/openpa_designs-ls` · License: GPL-2.0 · CSS · Fork of `OpencontentCoop/openpa_designs`

  </details>

- [openpa_theme_2010](https://github.com/se7enxweb/openpa_theme_2010) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/openpa_theme_2010-ls` · License: GPL-2.0 · Smarty · Fork of `OpencontentCoop/openpa_theme_2010`

  </details>

- [openpa_theme_2014](https://github.com/se7enxweb/openpa_theme_2014) - Design per openpa.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `opencontent/openpa_theme_2014-ls` · License: GPL-2.0 · CSS · Fork of `OpencontentCoop/openpa_theme_2014`

  </details>

- [sevenx_themes_admin3](https://github.com/se7enxweb/sevenx_themes_admin3) - Exponential 7x : Default Repsonsive Admin Design Theme : Admin3! Great for Exponential Based Sites which require modern responsive admin design UI which supports mobile devices but does not require upgrading Exponential!

  <details><summary>⛔ Officially Deprecated</summary>

  sevenxthemesadmin3 is an extension that allows the integration of a new responsible admin siteaccesss design for the Exponential Administration UI. Supports mobile devices like cell phones and tablets!

  7x is a web design, developement, support and hosting company from North America operating for over 24 years. Formerly known as Brookins Consulting a leader in both the Exponential Partner Community and Exponential Open Source Project.

  None; Only Exponential is required. This solution is compatible with any version of Exponential software (3.x -) 6.x)

  Composer: `se7enxweb/sevenx_themes_admin3` · PHP )=5.0.0 · License: GPL-2.0-or-later · Smarty · Replaced by `kernel`

  </details>

- [sevenx_themes_admin_classic](https://github.com/se7enxweb/sevenx_themes_admin_classic) - A SSR compatibility-first, speed-friendly Exponential / Exponential Platform Legacy extension that introduces a controlled Admin Design Switch Toolbar, session-aware behavior toggling, and classic admin ergonomics for ...

  <details><summary>⛔ Officially Deprecated</summary>

  This project is an independent extension maintained by 7x for Exponential.

  sevenxthemesadmin_classic is actively maintained and intended for production use where editors need a classic, server-rendered administration interface next to the installation's default administration design.

  The switch itself, its toolbar tool (adminuiswitch), its policy and its session handling are part of the Exponential kernel. The extension ships no kernel overrides, no module and no toolbar tool of its own.

  Composer: `se7enxweb/sevenx_themes_admin_classic` · PHP )=5.6 · License: GPL-2.0-or-later · Smarty · Replaced by `kernel`

  </details>

- [sevenx_themes_media](https://github.com/se7enxweb/sevenx_themes_media) - Converted Netgen media-site theme for Exponential Legacy / Exponential 6 - hand-maintained eZ4 templates, media design, template operators and siteaccess settings for the Fit & Healthy (primary site design) and the Bold ...

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  7x Themes: Media (extension directory: sevenxthemesmedia) provides the media site design for Exponential 6 / Exponential: the Netgen media-site theme, originally written in Twig, converted to native eZ4 .tpl templates and now hand-maintained — every template ...

  54 operators registered via autoloads/eztemplateautoload.php and activated by (TemplateSettings) ExtensionAutoloadPath()=sevenxthemesmedia, including ngsite, app, exponential, path, contentlink, image, ngimagealias, intro, title, enhancedlink, embedimage ...

  Composer: `se7enxweb/sevenx-themes-media` · PHP ^8.0 or ^8.1 or ^8.2 or ^8.3 or ^8.4 · License: GPL-2.0-or-later · JavaScript

  </details>

- [sevenx_themes_react](https://github.com/se7enxweb/sevenx_themes_react) - The Official Exponential React Design react_media for Exponential 6: the media design rendered by React (Node.js SSR plus hydration) from the API contract, with the PHP media design as fallback.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  The design reactmedia for Exponential 6: the media design of sevenxthemes_media, rendered by React.

  Status: 0.0.1.0, early development. Only the page layout and the front page are rendered by React so far; every other page comes from media through the design chain.

  Activate the extension (ActiveExtensions()=sevenxthemesreact) and give a siteaccess the design list react_media, media, ezwebin, standard, base. doc/siteaccess/react/ sets up a test siteaccess next to the media site, on the same content.

  Composer: `se7enxweb/sevenx-themes-react` · PHP ^7.4 or ^8.0 · License: MIT OR LGPL-2.1-or-later OR GPL-2.0-or-later · TypeScript

  </details>

- [sevenx_themes_simple](https://github.com/se7enxweb/sevenx_themes_simple) - 7x Exponential : Default Design Theme : Simple.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Composer: `se7enxweb/sevenx_themes_simple` · PHP )=5.0.0 · License: GPL-2.0-or-later · Smarty

  </details>

### Developer, API and performance

APIs, template operators, caching backends, database drivers, job queues, import and export, command line tools and other building blocks for developers.

- [batchtool](https://github.com/se7enxweb/batchtool) - This is a command line utility to do the same operations on lots of selected objects/nodes. For instance to move, copy or delete a bunch of nodes.

  <details><summary>☑️ Officially Approved</summary>

  The version 2.0 of Batchtool have added support for class autoloading, making it more extensible. The filter/operation classes no longer depend on being stored in the Batchtool extension.

  I would appreciate feedback on wether the new version is working without problems for you, and what operations you have used.

  This is a command line utility to do the same operations on lots of selected objects/nodes. For instance to move, copy or delete a bunch of nodes.

  Composer: `se7enxweb/batchtool` · PHP )=8.0 · PHP · Fork of `arnebratt/Batchtool`

  </details>

- [bccie](https://github.com/se7enxweb/bccie) - BC CIE is an Exponential extension which provides a flexible solution for quick and simple export of collected information content in csv or sylk (excel) formatted files with Exponential Legacy. Great for reports!

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  BC CIE exports the information that the forms of an Exponential site collect (contact forms, polls, sign-up and feedback forms: any content object with information-collector fields) to CSV or SYLK files that open in Excel, LibreOffice Calc or Numbers.

  The legacy extension installer puts the files in extension/bccie.

  Download a release from (or Git clone extension/bccie) and place it so that the files are in extension/bccie of your installation. The folder must be called bccie.

  Composer: `se7enxweb/bccie` · PHP )=8.0 · License: GPL-2.0-or-later · PHP · Fork of `brookinsconsulting/bccie`

  </details>

- [bcezextensionskeleton](https://github.com/se7enxweb/bcezextensionskeleton) - BC eZ Extension Skeleton. Simple script to create, populate and brand a new extension's documenation templates to match the name of the extension.

  <details><summary>🤝 Official Community Project</summary>

  This extension which provides a simple ajax based alternative to the default shop/orderlist module view report.

  The complete license agreement is included in the LICENSE file.

  BC eZ Extension Skeleton is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 2 of the License or at your option a later version.

  Composer: `brookinsconsulting/bcezextensionskeleton` · PHP )=5.0.0 · License: GPL-2.0+ · PHP · Fork of `brookinsconsulting/bcezextensionskeleton`

  </details>

- [bcgeneratestaticcache](https://github.com/se7enxweb/bcgeneratestaticcache) - A command line script to use to generate Exponential static cache quickly!

  <details><summary>☑️ Officially Approved</summary>

  bcgeneratestaticcache is a command line script that provides a command line script to use to generate static cache using command line options

  This extension is now compatible and tested with Exponential 5.x+ (Legacy) and PHP 8.2.3

  Tested with Exponential Community Project 2014.07 and 2013.05 and 2019.11

  To use this script you must first regenerate autoloads for your installation

  Composer: `se7enxweb/bcgeneratestaticcache` · PHP )=7.0.0 · License: GPL-2.0+ · PHP · Fork of `brookinsconsulting/bcgeneratestaticcache`

  </details>

- [bcsubtreeremovebyrange](https://github.com/se7enxweb/bcsubtreeremovebyrange) - These scripts can remove a range of nodes. This is an improvement for some who do not wish to specify the nodeIDs of all nodes which one wishes to remove.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/bcsubtreeremovebyrange` · PHP )=8.0 · PHP · Fork of `brookinsconsulting/bcsubtreeremovebyrange`

  </details>

- [cacheblockpurge](https://github.com/se7enxweb/cacheblockpurge) - Purging Exponential cache-blocks from the API.

  <details><summary>⏳ Status pending</summary>

  PHP · Fork of `crevillo/cacheblockpurge`

  </details>

- [data_import](https://github.com/se7enxweb/data_import) - Flexible tool to import any type of content to Exponential.

  <details><summary>☑️ Officially Approved</summary>

  Extension : dataimport Requires : Exponential 4.x.x Authors : Marius Eliassen Philipp Kamps (pkamps(at_).mugo.ca)

  Summary : The purpose of that extension is to import data from a given data source (like xml/csv documents) into the Exponential content tree. This extension is under the GPL.

  Concepts : We choose a object oriented approach. Developers need to implement a SourceHandler that understands the given data source. The handler is completely independent from the import operators.

  Composer: `se7enxweb/data_import` · License: GPL-2.0 · PHP · Fork of `mugoweb/data_import`

  </details>

- [eabickmull](https://github.com/se7enxweb/eabickmull) - Exponential 4 extension to export articles in ICML format, suitable for import into Adobe InDesign.

  <details><summary>☑️ Officially Approved</summary>

  Exponential 'legacy' extension to export articles in ICML format, suitable for import into Adobe InDesign.

  It is a wrapper for ickmull and adds a button to the ezwt toolbar allowing a user to download the page's text in a ZIP file containing the content in ICML format plus required images.

  Composer: `se7enxweb/eabickmull` · License: GPL-2.0 · XSLT · Fork of `eab-dev/eabickmull`

  </details>

- [eep](https://github.com/se7enxweb/eep) - A developer's command line tool for working with Exponential.

  <details><summary>⏳ Status pending</summary>

  PHP · Fork of `mugoweb/eep`

  </details>

- [exp_static_html_imports](https://github.com/se7enxweb/exp_static_html_imports) - Exponential static site import framework: import static HTML, Markdown and crawled sites into the content tree by content classes.

  <details><summary>✅ Officially Supported</summary>

  Imports a static site into the content tree of Exponential, page by page, into content classes, and keeps the imported pages in step with their source on every later run.

  Composer: `se7enxweb/exp_static_html_imports` · PHP )=7.4 · License: GPL-2.0-or-later · PHP

  </details>

- [expchangeclass](https://github.com/se7enxweb/expchangeclass) - This Exponential extension allows to change a content object's content class. Great for active content developers!

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Change an existing content object's content class, mapping each attribute of the old class onto one of the new. Works on one object from the administration interface, or on every object of a class from the command line.

  This is a fork of eZChangeclass by Bartek Modzelewski. Two forks of it were in circulation and neither was safe to run here.

  Composer: `se7enxweb/expchangeclass` · PHP )=8.0 · License: GPL-2.0-or-later · PHP

  </details>

- [expcomponents-cache](https://github.com/se7enxweb/expcomponents-cache) - Exponential's maintained fork of Zeta Components Cache.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  A solution for caching, supporting multiple backends allowing you to specify the best performing solution for your caching-problem.

  This is the Exponential Components fork of zetacomponents/Cache, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components Cache component on current PHP versions.

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-cache` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/Cache`

  </details>

- [expcomponents-database](https://github.com/se7enxweb/expcomponents-database) - Exponential's maintained fork of Zeta Components Database.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  A lightweight database layer on top of PHP's PDO that allows you to utilize a database without having to take care of differences in SQL dialects.

  This is the Exponential Components fork of zetacomponents/Database, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components Database component on current PHP versions.

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-database` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/Database`

  </details>

- [expcomponents-debug](https://github.com/se7enxweb/expcomponents-debug) - Exponential's maintained fork of Zeta Components Debug.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  This component provides a set of classes that help you to debug an application. It provides timers and report generators for different formats that give a summary of warnings and errors that occurred within your application.

  This is the Exponential Components fork of zetacomponents/Debug, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components Debug component on current PHP versions.

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-debug` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/Debug`

  </details>

- [expcomponents-event-log](https://github.com/se7enxweb/expcomponents-event-log) - Exponential's maintained fork of Zeta Components EventLog.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  Allows you to log events or audit trails into files or other storage spaces in different formats.

  This is the Exponential Components fork of zetacomponents/EventLog, maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else who uses the Zeta Components EventLog component on current PHP versions.

  The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4 and 8.5.

  Composer: `se7enxweb/expcomponents-event-log` · PHP )=7.1 · License: Apache-2.0 · PHP · Fork of `zetacomponents/EventLog`

  </details>

- [exponentialbasic](https://github.com/se7enxweb/exponentialbasic) - Exponential Basic v2.4.0.3: PHP 8.4/8.5.9 + Maintained by 7x : Content Management System Powered by Web Server + PHP + Database (MySQL, PostgreSQL, SQLite, Informix).

  <details><summary>⏳ Status pending</summary>

  Exponential Basic is an open-source project to modernize the classic Exponential 2.x CMS, bringing its functionality up-to-date with PHP 8 standards while retaining its simplicity and community-focused design.

  This project is led by 7x and aims to ensure the long-term viability of Exponential 2.x for community portal solutions and their future portability (export to another cms).

  "Please Note: This project is not associated with the original Exponential software or its original developer, eZ Systems or Ibexa".

  Composer: `se7enxweb/exponentialbasic` · PHP ^8.2 · License: GPL-2.0-or-later · PHP · Fork of `brookinsconsulting/ezcommunity2`

  </details>

- [ez-google-api-php-client](https://github.com/se7enxweb/ez-google-api-php-client) - A Exponential PHP client library for accessing Google APIs.

  <details><summary>🤝 Official Community Project</summary>

  And then browsing to the host and port you specified in the above example,

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `google/apiclient` · PHP )=5.4 · License: Apache-2.0 · PHP · Fork of `lendormi/ez-google-api-php-client`

  </details>

- [ezapprove2](https://github.com/se7enxweb/ezapprove2) - Exponential extension providing enhanced collaboration approval solutions and features. Great for smart organizations and developers!

  <details><summary>☑️ Officially Approved</summary>

  Approval workflow event with support for selecting multiple approvers, and author selected approvers. It also allows the approves to edit the pending objects, and can be used to create multistep approval workflows.

  Composer: `se7enxweb/ezapprove2` · PHP )=8.0 · PHP · Fork of `eab-dev/ezapprove2`

  </details>

- [ezcontentstaging](https://github.com/se7enxweb/ezcontentstaging) - EZ Content Staging provides content synchronization from one Exponential installations to another via REST configured on both instalations of eZ Publish. Great for smarter developers!.

  <details><summary>☑️ Officially Approved</summary>

  The goal of the extension is to allow content synchronization between different Exponential installations.

  . on the source server, "synchronization feeds" are defined . every feed is used to relay content to one target server . for every feed, a set of "root nodes" has to be defined .

  . the extension aims to synchronize content with a 100% accuracy, including e.g. objects states, sections, multiple locations etc... . whenever a content is edited on the source server, the changes are recorded locally in the database (not sent immediately) .

  Composer: `se7enxweb/ezcontentstaging` · License: GPL-2.0-or-later · PHP · Fork of `gggeek/ezcontentstaging`

  </details>

- [ezdbintegrity](https://github.com/se7enxweb/ezdbintegrity) - Exponential extension allowing to check integrity of data in the database and filesystem storage.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ezdbintegrity` · License: GPL-2.0-or-later · PHP · Fork of `gggeek/ezdbintegrity`

  </details>

- [ezdevtools](https://github.com/se7enxweb/ezdevtools) - Developer tools extension for Exponential.

  <details><summary>☑️ Officially Approved</summary>

  eZDevTools is a REST based toolbox for Exponential developers.

  Its aim is to expose services providing useful information that can be displayed inside an IDE like NetBeans, Eclipse, PhpStorm, or even VIM.

  This extension is NOT a plugin for ANY IDE ! It's just a common base to help IDE plugin developers to develop a nice plugin for Exponential :-.

  eZDevTools requires at least Exponential 4.5 Matterhorn or superior (community edition starting from 2010.4), as it uses and extends REST API introduced in this version.

  Composer: `se7enxweb/ezdevtools` · PHP )=8.0 · PHP · Fork of `lolautruche/ezdevtools`

  </details>

- [ezgeshi](https://github.com/se7enxweb/ezgeshi) - Exponential Content Source Code Highlighter. Great for Developers!

  <details><summary>☑️ Officially Approved</summary>

  With this extension it is possible to highlight the syntax of all common languages including PHP, C, CPP, Java, CSS, XHTML and more, including eZ own .tpl and .ini files.

  It is a port of the "eZ Syntax Highlighter" extension originally written by Lukasz Serwatka, updated to the latest Exponential and GeSHi versions.

  It includes GeSHi files for eZ own .tpl and .ini syntaxes, that can be used in other applications outside of eZ Publish.

  Composer: `se7enxweb/ezgeshi` · License: GPL-2.0-or-later · PHP · Fork of `brookinsconsulting/ezgeshi`

  </details>

- [ezjscore](https://github.com/se7enxweb/ezjscore) - Exponential CSS Stylesheet and JavaScript Asset Packer Solution. Proven to improve your performence!

  <details><summary>⏳ Status pending</summary>

  ezjscore is the script and style backbone of Exponential: it packs your JavaScript and CSS into single cached files, loads jQuery, and lets JavaScript call PHP functions on the server through one simple endpoint.

  1.4.0 brings jQuery 4. ezjsc::jquery loads jQuery 4.0.0 together with jQuery Migrate 4.0.2, and ezjsc::jqueryUI loads jQuery UI 1.14.2. Older jQuery code keeps working, and the jQuery 3 files are still shipped for templates that name them directly.

  Composer: `se7enxweb/ezjscore` · PHP )=7.4 · License: GPL-2.0-or-later · PHP · Fork of `ezsystems/ezjscore`

  </details>

- [ezodf](https://github.com/se7enxweb/ezodf) - EZ ODF Enables import and export of OpenOffice.org Writer documents within Exponential.

  <details><summary>⏳ Status pending 📦 Installed by default</summary>

  ezodf imports documents into Exponential and exports items as documents: Word (DOCX, DOC), OpenDocument, RTF, PDF, Markdown, HTML, spreadsheets, presentations and the formats of OpenOffice.org 1.x and StarOffice, with LibreOffice as the converter.

  The manual is in doc/index.md (German: doc/ger-de/index.md) and in the help center of the administration.

  Activate ezodf in (ExtensionSettings) ActiveExtensions() (the installation wizard activates it by default), regenerate the autoloads (PHP bin/php/ezpgenerateautoloads.php -e) and clear the caches.

  Composer: `se7enxweb/ezodf` · PHP )=7.4 · License: GPL-2.0-or-later · PHP · Fork of `ezsystems/ezodf`

  </details>

- [ezpgraphql](https://github.com/se7enxweb/ezpgraphql) - Exponential GraphQL API v2 content provider for fetching and updating Exponential Content Remotely. Great for smarter developers!

  <details><summary>⏳ Status pending</summary>

  No package metadata.

  </details>

- [ezprestapi](https://github.com/se7enxweb/ezprestapi) - Exponential 6 REST API v2 content provider for updating Exponential Content Remotely. Great for smarter developers!

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  The REST content API of Exponential, versions 1 and 2 in one extension: list, read, create and remove content remotely over HTTP with an OAuth2 token or a personal API key.

  Nothing else changes: the v1 URLs, their response bodies, the OAuth clients and tokens stay as they were.

  The create, update and delete calls are written by the kernel's expContentWriter (Exponential 6.0.15 or later), so no other extension is needed; nxc_powercontent is no longer required. On an older kernel the write calls answer 501 and the reads work as before.

  Composer: `se7enxweb/ezprestapi` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP

  </details>

- [ezprestapiprovider](https://github.com/se7enxweb/ezprestapiprovider) - Exponential REST API v1 content provider for accessing Exponential Content Remotely. Great for smarter developers!

  <details><summary>⛔ Officially Deprecated</summary>

  The v1 URLs (/api/ezp/v1/content/node/ /list/offset/0/limit/20?ResponseGroups=Fields and the rest) answer with the same bodies as before.

  Official status: Officially Deprecated for Exponential 6 (replaced by se7enxweb/ezprestapi).

  Composer: `se7enxweb/ezprestapiprovider` · License: GPL-2.0-or-later · PHP · Fork of `ezsystems/ezprestapiprovider` · Replaced by `se7enxweb/ezprestapi`

  </details>

- [ezscriptmonitor](https://github.com/se7enxweb/ezscriptmonitor) - Exponential extension that aims to avoid timeout problems and database corruption by moving long running processes from the GUI to the background.

  <details><summary>⛔ Officially Deprecated</summary>

  This extension attempts to avoid timeout problems and database corruption by moving long running processes from the GUI to the background.

  Supports running the following in the background: - Content Class updates - Subtree removal (depends on patch for ezpublish-legacy as found in patches/trunk)

  Official status: Officially Deprecated for Exponential 6 (replaced by se7enxweb/expqueue).

  Composer: `se7enxweb/ezscriptmonitor` · License: GPL-2.0-or-later · PHP · Fork of `ezsystems/ezscriptmonitor` · Replaced by `se7enxweb/expqueue`

  </details>

- [ezssp](https://github.com/se7enxweb/ezssp) - Workflow event based publishing of skeleton node to any desired node to help create required content tree structure on demand. Great for the next level developers!

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ezssp` · License: GPL-2.0-or-later · PHP · Fork of `ezpublishlegacyprojects/ezssp`

  </details>

- [ezsvn](https://github.com/se7enxweb/ezsvn) - A subversion deployment system.

  <details><summary>⛔ Officially Deprecated</summary>

  Official status: Officially Deprecated for Exponential 6 (replaced by se7enxweb/git_manager).

  Composer: `se7enxweb/ezsvn` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP · Fork of `ezpublishlegacyprojects/ezsvn` · Replaced by `se7enxweb/git_manager`

  </details>

- [eztagdescription](https://github.com/se7enxweb/eztagdescription) - Repository of the eztagdescription project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/eztagdescription` · License: GPL-2.0 · Smarty · Fork of `OpencontentCoop/eztagdescription`

  </details>

- [ezurlmultisite](https://github.com/se7enxweb/ezurlmultisite) - Exponential kernel override extension featuring template operator PHP class overrides that replace at runtime the template operators like ezurl and ezroot to bind content trees to siteaccess host names for true\ ...

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Multisite-aware ezurl for Exponential. In an installation that serves several sites from one content tree, a link to content of another site points to the siteaccess that serves that content, instead of to the current siteaccess.

  Every site of a multisite installation has its own subtree, and its siteaccess hides that subtree's path with PathPrefix. A node of another site keeps that site's path in its URL alias.

  because the Bold Agency siteaccess has no fit-healthy subtree. With ezurlmultisite the same template code makes

  Composer: `se7enxweb/ezurlmultisite` · PHP )=7.4 · License: GPL-2.0-or-later · PHP

  </details>

- [ezxmlexport](https://github.com/se7enxweb/ezxmlexport) - Repository of the ezxmlexport project.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ezxmlexport-ls` · License: GPL-2.0 · PHP · Fork of `ezsystems/ezxmlexport`

  </details>

- [ggwebservices](https://github.com/se7enxweb/ggwebservices) - Exponential extension which makes it easy to act as webservices/rest client or server.

  <details><summary>☑️ Officially Approved</summary>

  Webservices for Exponential: serve and call JSON-RPC, XML-RPC, REST and SOAP, with a visual debugger in the administration interface.

  and adds a WS Debugger tab to the administration interface, where you can send any call to any server and see the request and response in full.

  A proxy view lets JavaScript in your pages call remote servers across domains, and even across protocols.

  It is meant for developers who integrate Exponential with other systems, and for administrators who need to see what a remote service really answers.

  Composer: `se7enxweb/ggwebservices` · PHP )=8.0 · License: GPL-2.0-or-later · JavaScript · Fork of `gggeek/ggwebservices`

  </details>

- [hwezimport](https://github.com/se7enxweb/hwezimport) - Generic Exponential import framework.

  <details><summary>⏳ Status pending</summary>

  HwImport is a generic handler-based import framework for Exponential (tested on 4.3.0).

  Options: --handler=VALUE Handler identifier --data=VALUE Data file --parentnode=VALUE Parent node ID --userid=VALUE ID of importing user

  Optional options: --offset=VALUE Offset from the starting row --limit=VALUE Limit number of imported records

  PHP · Fork of `holzweg/hwezimport`

  </details>

- [jvLogout](https://github.com/se7enxweb/jvLogout) - Extension for Exponential allowing to add logout hooks through dedicated handlers.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/jvlogout` · PHP )=8.0 · PHP · Fork of `lolautruche/jvLogout`

  </details>

- [mugo_i18n](https://github.com/se7enxweb/mugo_i18n) - Helps developers to create multi-language sites in Exponential.

  <details><summary>☑️ Officially Approved</summary>

  This extension helps you to create language translations for your Exponential extensions.

  2.1 Re-generate Exponential's autoload array to make the extensions classes available.

  As you can see the script takes the extension name as a parameter. We also redirect the output of the script into a file that we place into the German translation folder.

  To export a translation file as a CSV, build a URL like this mugoi18n/csv/&lt;extensionname&gt;/&lt;locale&gt;

  Composer: `se7enxweb/mugo_i18n` · License: GPL-2.0 · PHP · Fork of `mugoweb/mugo_i18n`

  </details>

- [mugo_memcache](https://github.com/se7enxweb/mugo_memcache) - Proof of Concept: stores cache-blocks and content cache in memcache.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `se7enxweb/mugo_memcache` · PHP )=8.0 · PHP · Fork of `mugoweb/mugo_memcache`

  </details>

- [mugo_queue](https://github.com/se7enxweb/mugo_queue) - A framework to handle queued tasks in Exponential.

  <details><summary>🤝 Official Community Project</summary>

  An example: You'd like to rebuild the eZ Find search index for all Article objects. To re-index all articles, you add multiple tasks into the queue. With this framework, you can also develop a task that can re-index a single article.

  What's the difference between Mugo Queue and an Exponential script or cronjob? -

  The end result is the same: a simple Exponential script can rebuild the eZ Find search index for all Article objects - and so can Mugo Queue.

  Composer: `mugoweb/mugo_queue` · License: GPL-2.0 · PHP · Fork of `mugoweb/mugo_queue`

  </details>

- [mugo_varnish](https://github.com/se7enxweb/mugo_varnish) - This extension integrates Exponential operations with Varnish; for example, it will purge the relevant Varnish caches when content is edited in Exponential.

  <details><summary>☑️ Officially Approved</summary>

  Mugo Varnish connects Exponential to a Varnish HTTP cache in front of the site. When content is published it works out which pages changed and tells Varnish to drop them, so visitors get fast cached pages that are never out of date.

  It is for sites that already run behind Varnish. The extension does not decide what Varnish caches or for how long (that is the job of your VCL and of the Cache-Control headers the site sends); it only makes sure the right objects are purged.

  Composer: `se7enxweb/mugo_varnish` · PHP )=8.0 · License: GPL-2.0-only · PHP · Fork of `mugoweb/mugo_varnish`

  </details>

- [mzcategoryselection](https://github.com/se7enxweb/mzcategoryselection) - A multi attribute content selection datatype. Great for developers!

  <details><summary>⏳ Status pending</summary>

  mzcategoryselection is a port of ezcategoryselection contribution for Exponential 4.1+

  Known Issues: if you export/import packages of a class using this attribute, you should bind categories and options again because the category attribute ID being referenced by mzcategoryselection options have changed

  Below a quick step by step to install and start using the datatype

  PHP

  </details>

- [ngclasslist](https://github.com/se7enxweb/ngclasslist) - NG Class List Datatype is an Exponential extension that provides a datatype to select and store a list of content classes. Great for advanced developers!

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Netgen Class List Datatype is an Exponential extension that provides a datatype to select and store a list of content classes.

  Composer: `se7enxweb/ngclasslist` · License: GPL-2.0-or-later · PHP · Fork of `netgen/ngclasslist`

  </details>

- [ngsymfonytools](https://github.com/se7enxweb/ngsymfonytools) - 7x Netgen Symfony Tools is an Exponential 6 extension that provides a way to include Twig templates, as well as running Symfony sub-requests, directly from the Exponential templates.

  <details><summary>☑️ Officially Approved</summary>

  Netgen Symfony Tools is an Exponential 4 extension that provides a way to include Twig templates, as well as running Symfony sub-requests, directly from the Exponential templates.

  This extension is published under GNU GPLv2 license and as such can be freely used and modified.

  Composer: `se7enxweb/ngsymfonytools` · License: GPL-2.0-or-later · PHP · Fork of `netgen/ngsymfonytools`

  </details>

- [nxc_export](https://github.com/se7enxweb/nxc_export) - Exponential 4.x extension which allows to export content objects data into different formats.

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `se7enxweb/nxc_export` · PHP )=8.0 · PHP · Fork of `nxc/nxc_export`

  </details>

- [nxc_import](https://github.com/se7enxweb/nxc_import) - Exponential import framework.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/nxc_import` · PHP )=8.0 · PHP · Fork of `nxc/nxc_import`

  </details>

- [nxc_memcache](https://github.com/se7enxweb/nxc_memcache) - Exponential extension.

  <details><summary>🤝 Official Community Project</summary>

  This extension is simplified distributed file system based on Memcache. The main feature is to store some files by Linux standard paths.

  But there is no any difference between dirs and files. Dir is just a file without content. Thus files also may contain other subfiles or subdirs.

  It has been implemented to provide an ablity to remove dirs and files recursively and to use it on cluster installations where several nodes must have rapid access to shared data.

  $m = new nxcMemcache( 'profiles/bill_gates.txt' ); $m-)store( 'some content' );

  Composer: `se7enxweb/nxc_memcache` · PHP )=8.0 · PHP · Fork of `nxc/nxc_memcache`

  </details>

- [nxc_restoretrash](https://github.com/se7enxweb/nxc_restoretrash) - Restore subtree from trash.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/nxc_restoretrash` · PHP )=8.0 · PHP · Fork of `nxc/nxc_restoretrash`

  </details>

- [nxc_test](https://github.com/se7enxweb/nxc_test) - Exponential 4.x CLI script to test performance of specified method.

  <details><summary>⏳ Status pending</summary>

  PHP · Fork of `nxc/nxc_test`

  </details>

- [nxc_translations](https://github.com/se7enxweb/nxc_translations) - Exponential 4.x CLI script to generate translation files.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/nxc_translations` · PHP )=8.0 · PHP · Fork of `nxc/nxc_translations`

  </details>

- [nxc_varnish](https://github.com/se7enxweb/nxc_varnish) - Exponential extension it clears object Varnish cache when it is published.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/nxc_varnish` · PHP )=8.0 · PHP · Fork of `nxc/nxc_varnish`

  </details>

- [occountchar](https://github.com/se7enxweb/occountchar) - Tool JavaScript per visualizzare il conteggio dei caratter nelle viste di edit dei datatype ezstring eztext e ezxmltext.

  <details><summary>☑️ Officially Approved</summary>

  Tool JavaScript per visualizzare il conteggio dei caratteri nelle viste di edit dei datatype ezstring eztext e ezxmltext

  L'estensione utilizza design.ini(StylesheetSettings) e design.ini(JavaScriptSettings) per includere gli asset, se il tuo design non usa queste configurazioni, devi includere manualmente i file javascript/jquery.ezinputcountchar.js e ...

  Composer: `se7enxweb/occountchar` · License: GPL-2.0 · JavaScript · Fork of `OpencontentCoop/occountchar`

  </details>

- [occronjobs](https://github.com/se7enxweb/occronjobs) - An Exponential extension that brings the site's cronjobs into the administration interface. From the admin you can:.

  <details><summary>☑️ Officially Approved</summary>

  It is meant for site administrators and integrators who want to check or re-run a cronjob without opening a shell on the server, for example after an import failed or while testing a new cronjob part.

  The extension was written by OpenContent and is maintained by 7x for Exponential 6.x.

  Composer: `se7enxweb/occronjobs` · PHP )=8.0 · License: GPL-2.0-only · PHP · Fork of `OpencontentCoop/occronjobs`

  </details>

- [ocembed](https://github.com/se7enxweb/ocembed) - OCEembed - Opencontent oEmbed operators.

  <details><summary>☑️ Officially Approved</summary>

  oEmbed is a format for allowing an embedded representation of a URL on third party sites.

  oEmbed was designed to avoid having to copy and paste HTML from the site hosting the media you wish to embed. It supports videos, images, text, and more.

  This eZ extension - loosely based on the WordPress oemabed implementation - offers the oEmbed easy embedding feature via some template operator.

  You can add your own handler by creating a PHP class which implements oEmbedProviderInterface and adding a oEmbedProviders() in ocembed.ini.

  Composer: `se7enxweb/ocembed` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocembed`

  </details>

- [ocexportas](https://github.com/se7enxweb/ocexportas) - Export tool for Exponential.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ocexportas` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocexportas`

  </details>

- [ocfoshttpcache](https://github.com/se7enxweb/ocfoshttpcache) - L'estensione integra la libreria FosHttpCache in Exponential 4.x (Legacy).

  <details><summary>🤝 Official Community Project</summary>

  Il principale vantaggio è la possibilità di cacheare pagine in base allo User Context utilizzando il metodo usato da FosHttpCache

  Composer: `opencontent/ocfoshttpcache-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocfoshttpcache`

  </details>

- [ocimportalbo](https://github.com/se7enxweb/ocimportalbo) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocimportalbo-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocimportalbo`

  </details>

- [ocoperatorscollection](https://github.com/se7enxweb/ocoperatorscollection) - Operatori di template per Exponential per la gioia dei grandi e dei piccini.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/ocoperatorscollection` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocoperatorscollection`

  </details>

- [ocselfimport](https://github.com/se7enxweb/ocselfimport) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocselfimport-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocselfimport`

  </details>

- [ocuserprofile](https://github.com/se7enxweb/ocuserprofile) - Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  <details><summary>🤝 Official Community Project</summary>

  Composer: `opencontent/ocuserprofile-ls` · License: GPL-2.0 · PHP · Fork of `OpencontentCoop/ocuserprofile`

  </details>

- [openpa_userprofile](https://github.com/se7enxweb/openpa_userprofile) - L'estensione - forza l'utente al completare il profilo se non ha tutti i campi obbligatori completati. - espone un modulo per visualizzare lo stato di completamento (/userprofile/status).

  <details><summary>🤝 Official Community Project</summary>

  Official status: Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.

  Composer: `opencontent/openpa_userprofile-ls` · License: GPL-2.0 · Smarty · Fork of `OpencontentCoop/openpa_userprofile`

  </details>

- [OWDatabaseCheckup](https://github.com/se7enxweb/OWDatabaseCheckup) - Checkup and maintenance command-line scripts to fix common inconsistencies in Exponential database.

  <details><summary>☑️ Officially Approved</summary>

  Extension : OWDatabaseCheckup v0.1 Requires : Exponential 4.x and 5.x Author : Open Wide

  OWDatabaseCheckup provides PHP cli scripts for common database maintenance.

  Removing a class attribute should also remove all corresponding object attributes. If it doesn't for any reason, object attributes remain orphans in ezcontentobject_attribute table and may cause fatal errors.

  This script gets all orphans object attributes and remove them from ezcontentobject_attribute table.

  Composer: `se7enxweb/owdatabasecheckup` · PHP )=8.0 · PHP · Fork of `Open-Wide/OWDatabaseCheckup`

  </details>

- [OWExportContent](https://github.com/se7enxweb/OWExportContent) - Exponential extension.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/owexportcontent` · PHP )=8.0 · PHP · Fork of `Open-Wide/OWExportContent`

  </details>

- [OWScriptLogger](https://github.com/se7enxweb/OWScriptLogger) - Script logger from Exponential.

  <details><summary>🤝 Official Community Project</summary>

  Extension : OW Script Logger v1.0 Requires : Exponential 4.x.x (not tested on 3.X) Author : Open Wide

  OW Script Logger provides a class to log events in different files depending on the script started. The logs are also recorded in database and visible from the back-end.

  This program is free software; you can redistribute it and/or modify it under the terms of version 2.0 of the GNU General Public License as published by the Free Software Foundation.

  Composer: `se7enxweb/owscriptlogger` · PHP )=8.0 · PHP · Fork of `Open-Wide/OWScriptLogger`

  </details>

- [owsimpleoperator](https://github.com/se7enxweb/owsimpleoperator) - An Exponential extension to simplify the creation of template operator and provide templates with INI settings whitelist PHP Function support.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  But sometimes you want to create some simples template operators, which don't need power.

  In this case, you can use OWSimpleOperator. You will save time and you will have more readable and maintainable operators.

  If an operator argument is optional, you have to set the default value to null.

  Composer: `se7enxweb/owsimpleoperator` · PHP )=5.0.0 · License: GPL-3.0-or-later · PHP · Fork of `brookinsconsulting/OWSimpleOperator`

  </details>

- [OWSortOperator](https://github.com/se7enxweb/OWSortOperator) - An Exponential extension to provide the PHP sort functions as template operators.

  <details><summary>☑️ Officially Approved</summary>

  This Exponential extension provide the PHP sort functionc as template operators.

  Due to the PHP function using the input array as result, it cannot be used via PHPOperatorList.

  Composer: `se7enxweb/owsortoperator` · PHP )=8.0 · PHP · Fork of `Open-Wide/OWSortOperator`

  </details>

- [responsys](https://github.com/se7enxweb/responsys) - Exponential wrapper for Responsys REST API.

  <details><summary>☑️ Officially Approved</summary>

  Composer: `se7enxweb/responsys` · PHP )=8.0 · PHP · Fork of `nxc/responsys`

  </details>

- [sevenx_exponential_platform_v5_database_translator](https://github.com/se7enxweb/sevenx_exponential_platform_v5_database_translator) - The solution in one sentence -- Intercept every SQL query just before it hits the wire and every result row just after it comes back from the wire — rewriting legacy names outbound and Ibexa names inbound — so neither ...

  <details><summary>🤝 Official Community Project</summary>

  An Exponential extension that makes a fully unmodified Exponential kernel operate transparently on top of an Ibexa DXP 5.0+ database schema — the database whose tables are named ibexa rather than the legacy ez, ezcobj, ezcontentobject prefixes.

  It works by subclassing the three concrete DB handler classes (eZMySQLiDB, eZSQLite3DB, and eZPostgreSQLDB) and intercepting every SQL statement and every result row at the lowest possible layer, rewriting legacy names outbound and Ibexa names inbound, so the ...

  Composer: `se7enxweb/sevenx_exponential_platform_v5_database_translator` · PHP )=8.0.0 · License: GPL-2.0-or-later · PHP

  </details>

- [sevenx_smarty](https://github.com/se7enxweb/sevenx_smarty) - Exponential extension which provides for a brand new way to use smarty based template engine templates enhanced with Exponential features for any Exponential compatible installations via a separate extension providing ...

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  Official status: Officially Supported for Exponential 6. Smarty templates are built into Exponential 6.0.15 as a kernel feature; this extension brings the same engine to installations without it.

  Exponential 6.0.15 requires this extension and activates it on every new installation. There the Smarty engine is the kernel's own (lib/smarty, settings/smarty.ini, the .stpl templates of the design fallback), and the extension defers to it: it ships no class ...

  Composer: `se7enxweb/sevenx_smarty` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP

  </details>

- [sevenx_valkey_cache](https://github.com/se7enxweb/sevenx_valkey_cache) - Exponential 6.x Based Extension Providing File Cache System Replacement Via Redis / Valkey Storage / Access PHP Layers.

  <details><summary>✅ Officially Supported</summary>

  A Redis/Valkey backed cache handler for Exponential 6.0.15 or later.

  Cache entries are stored in Redis/Valkey with TTL based expiry, generation locks and reverse node / subtree indexes so that publishing content selectively purges the affected cache entries.

  This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 2 of the License, or (at your option) any later version.

  Composer: `se7enxweb/sevenx_valkey_cache` · PHP )=8.0 · License: GPL-2.0-or-later · PHP

  </details>

- [sitelink](https://github.com/se7enxweb/sitelink) - A simple template operator solution for multi site content detection and linking. well tested. replaces ezurl in multisite settings.

  <details><summary>☑️ Officially Approved</summary>

  The sitelink operator is the root operator for all of the operators provided by this class by returning the URL string for the given input value.

  An integer value representing the id of an object. If this input option is desired, the node\id parameter must** be set to false.

  Specify if the returned URL string should be an absolute or relative URL.

  Composer: `se7enxweb/sitelink` · PHP )=8.0 · PHP · Fork of `ezpublishlegacy/sitelink`

  </details>

- [sqliimport](https://github.com/se7enxweb/sqliimport) - Content Import extension for eZ Publish. Simple to use, easy to configure. Very flexible. Great for smart developers!

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  7x SQLI Import brings content from elsewhere into Exponential: a spreadsheet, a feed, a website, an API, another database or another CMS, once (a migration), on a schedule (a nightly sync) or when another system calls it.

  Upgrading from 1.x: install 2.x over it, run install-schema, then ./console ext:sqliimport:migrate-1x (it reports first; add --apply to migrate, --roles to give the 1.x roles the 2.x policies). See doc/migration-1x.md.

  The whole first import, step by step with screenshots: doc/getting-started.md.

  Composer: `se7enxweb/sqliimport` · PHP )=8.0 · License: GPL-2.0-only · PHP · Fork of `lolautruche/sqliimport`

  </details>

- [str_replace](https://github.com/se7enxweb/str_replace) - Exponential Template Operator Extension : str_replace provides the ezstr_replace template operator function.

  <details><summary>☑️ Officially Approved</summary>

  strreplace is an Exponential extension that exposes PHP's native strreplace() function as the {ezstr_replace} template operator, allowing search-and-replace operations directly inside Exponential templates.

  The extension registers a single template operator, ezstrreplace, which wraps PHP's built-in strreplace(). It is lightweight, dependency-free, and compatible with any Exponential installation.

  If the (ExtensionSettings) block already exists, just append the second line.

  Composer: `se7enxweb/str_replace` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP

  </details>

- [styleflasher-paradoxpdf](https://github.com/se7enxweb/styleflasher-paradoxpdf) - ParadoxPDF is an Exponential (Legacy) extension that provides a simple way to export views in PDF format. It's platform independent, easy to use and performant.

  <details><summary>☑️ Officially Approved</summary>

  ParadoxPDF uses a java jar : paradoxpdf.jar built uppon Flying Saucer. Flying saucer is An XML/XHTML/CSS 2.1 Rendrer that has a native PDF output. Paradoxpdf.jar is a wrapper jar that can be used from command line. It contains all dependencies.

  Composer: `se7enxweb/styleflasher-paradoxpdf` · PHP )=8.0 · PHP · Fork of `styleflasher/paradoxpdf`

  </details>

- [svg-twig-extension](https://github.com/se7enxweb/svg-twig-extension) - Add inline svg with twig.

  <details><summary>⏳ Status pending</summary>

  Composer: `manuelodelain/svg-twig-extension` · PHP · Fork of `manuelodelain/svg-twig-extension`

  </details>

- [swark](https://github.com/se7enxweb/swark) - The Swark extension implements many template operators and a couple of workflow events which are needed very often, yet missing in eZ Publish. The master branch is compatible with Exponential 5.x+.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  The master and 5.x branches are compatible with Exponential 5.x+

  Composer: `se7enxweb/swark` · PHP )=5.0.0 · License: GPL-2.0-or-later · PHP · Fork of `brookinsconsulting/swark`

  </details>

- [wordpressimport](https://github.com/se7enxweb/wordpressimport) - The wordpressimport extension offers tools to migrate your WordPress site to Exponential 6.x.

  <details><summary>⏳ Status pending</summary>

  PHP · Fork of `brookinsconsulting/wordpressimport`

  </details>

- [xrowextract](https://github.com/se7enxweb/xrowextract) - Exponential solutions providing advanced Content Import / Export Platform for CSV,XML,JSON,eZPKG Formated Imports and Exports.

  <details><summary>✅ Officially Supported 📦 Installed by default</summary>

  xrowextract gets content out of an Exponential site and back in. It exports the objects of a class (or of a whole site) as CSV, XML, JSON or a content package, previews the file before you download it, runs large exports in the background, and reads the same ...

  Everything is reached from the Export tab of the administration (shown with the upload icon in admin4: data goes out of the site), from the content tree's context menus, from the console and from a cronjob part.

  Each page also names the features the server cannot offer there.

  Composer: `se7enxweb/xrowextract` · PHP )=8.0 · License: GPL-2.0-or-later · PHP · Fork of `brookinsconsulting/xrowextract`

  </details>

- [xrowmssql](https://github.com/se7enxweb/xrowmssql) - A full-featured open source Microsoft SQL Server database plugin for eZ Publish.

  <details><summary>🤝 Official Community Project</summary>

  ﻿Microsoft SQL Server database extension for Exponential 4.x and SQL Server 2005/2008

  2.1. Copy the proper dll from extension/mssql/share/sqlsrv to your PHP extension directory 2.2. Edit the php.ini php.ini extension=phpsqlsrv53tsvc9.dll

  1. Install the dblib PHP extension ) yum install php-5.3-mssql-zend-server 2. Add the following line to the /etc/freetds.conf

  (sqlserver) host = 192.168.0.xxx client charset = UTF-8 port = 1433 tds version = 8.0

  Composer: `se7enxweb/xrowmssql` · PHP )=8.0 · Rich Text Format · Fork of `xrowgmbh/xrowmssql`

  </details>

## Forks of upstream projects

7x keeps forks of the projects Exponential builds on or grew next to, so that installations keep working when the original stops: Symfony bundles of the platform line, libraries and frameworks. They follow their upstream and carry 7x fixes where needed.

### Platform, Ibexa and Netgen bundles

Forks of the Symfony bundles of the Exponential Platform line (eZ Platform, Ibexa) and of Netgen, Novactive, Kaliop, Open Wide and other vendors, kept installable for the Platform distributions.

- [.github](https://github.com/se7enxweb/.github) - Default community health files.
- [admin-ui](https://github.com/se7enxweb/admin-ui) - This repository is dedicated to the Ibexa Admin UI Bundle, which contains all the necessary parts to run the Ibexa DXP Back ...
- [admin-ui-assets](https://github.com/se7enxweb/admin-ui-assets) - To prepare a tag for release you have to run the following command from the root directory of the bundle:.
- [admin-ui-styles](https://github.com/se7enxweb/admin-ui-styles) - Npm package providing base styles for building admin UI interfaces.
- [alcapon](https://github.com/se7enxweb/alcapon) - Give your Exponential installation the power of Capistrano.
- [AlmaviaCXCalameoBundle](https://github.com/se7enxweb/AlmaviaCXCalameoBundle) - Repository of the AlmaviaCXCalameoBundle project.
- [AlmaviaCXIbexaRichTextExtraBundle](https://github.com/se7enxweb/AlmaviaCXIbexaRichTextExtraBundle) - Bundle that extend the Ibexa Richtext Editor with new features.
- [AlmaviaCXIbexaTranslationUiBundle](https://github.com/se7enxweb/AlmaviaCXIbexaTranslationUiBundle) - This repository is what we call a "subtree split": a read-only copy of one directory of the main repository.
- [AlmaviaCXRestrictedSiteAccessBundle](https://github.com/se7enxweb/AlmaviaCXRestrictedSiteAccessBundle) - AlmaviaCX Restricted SiteAccess Bundle provide a restriction of one or more siteaccess by IP addresses for ibexa 4.x in case it ...
- [AlmaviaCXSyllabsBundle](https://github.com/se7enxweb/AlmaviaCXSyllabsBundle) - Bundle which provide an interface for the Syllabs API.
- [automated-translation](https://github.com/se7enxweb/automated-translation) - A - Ibexa Business Use License Agreement Ibexa BUL, version 2.4 or later versions as license terms may be updated from time to ...
- [BcDocumentReaderBundle](https://github.com/se7enxweb/BcDocumentReaderBundle) - This bundle implements a solution to detect file download links within XMLBlock content object attribute content and display the ...
- [BehatBundle](https://github.com/se7enxweb/BehatBundle) - Bundle for common reusable sentance implementations & other common needs for Behat testing in eZ bundles/projects.
- [better-ibexa-admin-ui](https://github.com/se7enxweb/better-ibexa-admin-ui) - Implements an enhanced administration UI for Ibexa DXP.
- [bundle-generator](https://github.com/se7enxweb/bundle-generator) - Symfony Bundle generator for Ibexa DXP based projects.
- [CjwAdminBundle](https://github.com/se7enxweb/CjwAdminBundle) - Technology Study for an AngularJS/eZ REST API based backend.
- [CjwConfigProcessorBundle](https://github.com/se7enxweb/CjwConfigProcessorBundle) - A bundle for the content management system Ibexa Platform / eZPlatform and the popular Symfony framework.
- [CjwMultiSiteBundle](https://github.com/se7enxweb/CjwMultiSiteBundle) - Allows multiple fully independant sites within a single eZ Platform installation.
- [CjwPublishToolsBundle](https://github.com/se7enxweb/CjwPublishToolsBundle) - For Exponential 5 and Symfony.
- [CjwSummerCampBundle](https://github.com/se7enxweb/CjwSummerCampBundle) - Stuff for eZ Summercamp 2014.
- [cli](https://github.com/se7enxweb/cli) - The unified tool for managing your Platform.sh services from the command line.
- [CommentsBundle](https://github.com/se7enxweb/CommentsBundle) - Comment bundle for eZ Platform integrating with Disqus & Facebook and allowing custom integrations.
- [compatibility-layer](https://github.com/se7enxweb/compatibility-layer) - Repository of the compatibility-layer project.
- [content-browser](https://github.com/se7enxweb/content-browser) - Netgen Content Browser is a Symfony bundle that provides an interface which selects items from any kind of backend and returns ...
- [content-browser-docs](https://github.com/se7enxweb/content-browser-docs) - Developer docs for Netgen Content Browser.
- [content-browser-ezplatform](https://github.com/se7enxweb/content-browser-ezplatform) - Netgen Content Browser & eZ Platform integration.
- [content-browser-ibexa](https://github.com/se7enxweb/content-browser-ibexa) - Netgen Content Browser & Ibexa DXP integration.
- [content-forms](https://github.com/se7enxweb/content-forms) - This package provides form-based integration for the Symfony Forms into Content and User objects in Kernel.
- [cookbook-bundle](https://github.com/se7enxweb/cookbook-bundle) - Exponential Platform / eZ Platform Cookbook Examples. Good Docs!
- [core](https://github.com/se7enxweb/core) - Exponential Platform DXP (Core v4/v5).
- [core-persistence](https://github.com/se7enxweb/core-persistence) - This source code is available separately under the following licenses:.
- [core-search](https://github.com/se7enxweb/core-search) - This source code is available separately under the following licenses:.
- [crevillo-ezplatform-legacy](https://github.com/se7enxweb/crevillo-ezplatform-legacy) - Install eZ Platfrom and Exponential in one go.
- [crevillo-ezplatform-sylius](https://github.com/se7enxweb/crevillo-ezplatform-sylius) - Exponential aka eZPlatform and sylius together in one distro.
- [datatables-bundle](https://github.com/se7enxweb/datatables-bundle) - For Symfony.
- [ddev-ibexa4-solr](https://github.com/se7enxweb/ddev-ibexa4-solr) - Ibexa 4 Apache Solr installation for DDEV.
- [DebugManGame](https://github.com/se7enxweb/DebugManGame) - Bug hunting game played on Web Summer Camp.
- [DemoBundle](https://github.com/se7enxweb/DemoBundle) - Represent a front end web site on Exponential 5, for newer examples for eZ Platform see ezplatform-demo.
- [design-engine](https://github.com/se7enxweb/design-engine) - This package allows to define fallback order for templates and assets.
- [design-system](https://github.com/se7enxweb/design-system) - Main repository for Design System - Assets, React Components and Storybook.
- [design-system-twig](https://github.com/se7enxweb/design-system-twig) - Repository for Design System components made in twig for Symfony.
- [diff](https://github.com/se7enxweb/diff) - Implementation for PHP, factored out of PHPUnit into a stand-alone component.
- [docker-development-setup](https://github.com/se7enxweb/docker-development-setup) - Netgen's Docker Development Setup.
- [docker-redis-cluster](https://github.com/se7enxweb/docker-redis-cluster) - Run a Redis cluster behind a HaProxy server.
- [doctrine-dbal-schema](https://github.com/se7enxweb/doctrine-dbal-schema) - This Symfony Bundle provides basic abstraction layer for cross-DBMS schema import.
- [doctrine-schema](https://github.com/se7enxweb/doctrine-schema) - This Symfony Bundle provides basic abstraction layer for cross-DBMS schema import.
- [DoctrineBundle](https://github.com/se7enxweb/DoctrineBundle) - Symfony Bundle for Doctrine ORM and DBAL.
- [DoctrineMongoDBBundle](https://github.com/se7enxweb/DoctrineMongoDBBundle) - Integrates Doctrine MongoDB ODM with Symfony.
- [DpnXmlSitemapBundle](https://github.com/se7enxweb/DpnXmlSitemapBundle) - This bundle generates XML sitemaps for your favourite search engine by extracting sitemap information out of your application's ...
- [dspe-MyBashConfig](https://github.com/se7enxweb/dspe-MyBashConfig) - This is my .bashrc and .gitconfig file. Use it is at your own risk !
- [EabCommentBundle](https://github.com/se7enxweb/EabCommentBundle) - An integration of FOSCommentBundle with Exponential.
- [EabFancyGalleryBundle](https://github.com/se7enxweb/EabFancyGalleryBundle) - A simple gallery bundle for Exponential, using FancyBox.
- [EabImageFilterBundle](https://github.com/se7enxweb/EabImageFilterBundle) - Exponential 5 bundle for image variation filters.
- [EabRelatedNodesBundle](https://github.com/se7enxweb/EabRelatedNodesBundle) - Exponential 5 bundle providing a very simple Related Nodes (Related Locations) datatype for Exponential 5.
- [EabShareButtonsBundle](https://github.com/se7enxweb/EabShareButtonsBundle) - An Exponential 5 bundle extending EzSystemsShareButtonsBundle to add a provider for Pinterest.
- [EasyAdminBundle](https://github.com/se7enxweb/EasyAdminBundle) - EasyAdmin is a fast, beautiful and modern admin generator for Symfony applications.
- [EdgarCronBundle](https://github.com/se7enxweb/EdgarCronBundle) - This bundle offer a command that you should use as a cronjob :.
- [EdgarEzTFABundle](https://github.com/se7enxweb/EdgarEzTFABundle) - Repository of the EdgarEzTFABundle project.
- [EdgarEzUIAuditBundle](https://github.com/se7enxweb/EdgarEzUIAuditBundle) - This bundle offers interface to configure and exploit information provided when content created, deleted ...
- [EdgarEzUICronBundle](https://github.com/se7enxweb/EdgarEzUICronBundle) - This bundle offer a command that you should use as a cronjob :.
- [EmbedTagBundle](https://github.com/se7enxweb/EmbedTagBundle) - Exponential 5 bundle providing custom tags for embedding content (YouTube, Vimeo, DailyMotion...).
- [eslint-config-ibexa](https://github.com/se7enxweb/eslint-config-ibexa) - If there are is no ui-dev modules, remove corresponding paths from two last commands.
- [EWZRecaptchaBundle](https://github.com/se7enxweb/EWZRecaptchaBundle) - This bundle provides easy reCAPTCHA form field for Symfony.
- [example-3rd-party-extension](https://github.com/se7enxweb/example-3rd-party-extension) - This package contains the currency-exchange-rate functionality for Ibexa DXP.
- [ExtendFormBuilderFieldsBundle](https://github.com/se7enxweb/ExtendFormBuilderFieldsBundle) - Demo Bundle - Extending FormBuilder Fields using eZ Platform Enterprise v2.3+.
- [ez-amp-bundle](https://github.com/se7enxweb/ez-amp-bundle) - EZ Platform Bundle that provides Accelerated Mobile Pages (AMP) Support.
- [ez-beginner-tutorial](https://github.com/se7enxweb/ez-beginner-tutorial) - Here are the needed files: assets (CSS, images, JavaScript), complete HTML the files in a state as they are after each step.
- [ez-class-select-bundle](https://github.com/se7enxweb/ez-class-select-bundle) - Exponential 5 / eZPlatform fieldtype to allow for the selection of classes.
- [ez-support-tools](https://github.com/se7enxweb/ez-support-tools) - Bundle, provides functionality for system information and in the future tools for identifying issues.
- [ez47-vagrant](https://github.com/se7enxweb/ez47-vagrant) - Works with Vagrant 1.6.2, VirtualBox 4.3.6. This VagrantFile provide all necessary tools to use Exponential 4.7.
- [ez5-vagrant](https://github.com/se7enxweb/ez5-vagrant) - Install Exponential 5.x with Vagrant.
- [ez5_cheatsheet](https://github.com/se7enxweb/ez5_cheatsheet) - In order to have a better experience with this cheatsheet, please visit: (beta version).
- [EzAccordionBlockBundle](https://github.com/se7enxweb/EzAccordionBlockBundle) - Adding Landingpage accordion block in eZ Platform 1.x Enterprise Edition.
- [EzBlogBundle](https://github.com/se7enxweb/EzBlogBundle) - Repository showing you step by step how to create a simple blog in pure Exponential 5.
- [EzCDNBundle](https://github.com/se7enxweb/EzCDNBundle) - This bundle aims to replace or add CDN domain to specific resource provided by web page.
- [ezcomments-ezpackage](https://github.com/se7enxweb/ezcomments-ezpackage) - EZ Comments introduces a number features which extend the functionality for commenting on content online.
- [ezcommunity2-contributions](https://github.com/se7enxweb/ezcommunity2-contributions) - (Deprecated Contribution Archives) eZ Community 2.x PHP/MySQL CMS based on Exponential 2.x.
- [EzCoreExtraBundle](https://github.com/se7enxweb/EzCoreExtraBundle) - Extra features for eZ Platform (v1.x compatible with Exponential 5.4).
- [ezcs](https://github.com/se7enxweb/ezcs) - This repository contains the configuration for various tools to check the eZ coding standards in different languages.
- [EzCustomScheduleBlockTemplateBundle](https://github.com/se7enxweb/EzCustomScheduleBlockTemplateBundle) - Customizing eZ Platform 1.x schedule block template.
- [ezdatabasemigrationschema](https://github.com/se7enxweb/ezdatabasemigrationschema) - This bundle comes with several commands to export, import and drop database table(s) using schema files during or after site ...
- [ezdataflow-bundle](https://github.com/se7enxweb/ezdataflow-bundle) - Import/export bundle for eZ Platform / Ibexa Content based on Code-Rhapsodie Dataflow.
- [ezdemo-ezpackage](https://github.com/se7enxweb/ezdemo-ezpackage) - Exponential demo design, released with Exponential Etna (4.7), for 5.x see also corresponding DemoBundle.
- [ezdemositemenubundle](https://github.com/se7enxweb/ezdemositemenubundle) - This bundle build a navigation in the same way like using KnpMenuBundle.
- [ezeventdemo](https://github.com/se7enxweb/ezeventdemo) - Repository of the ezeventdemo project.
- [ezexceed-guide](https://github.com/se7enxweb/ezexceed-guide) - The actual documentation site uses GitHub pages and the gh-pages branch is merged in from master.
- [eZExceedBundle](https://github.com/se7enxweb/eZExceedBundle) - Symfony / Exponential Platform bundle providing the eZ Exceed solution.
- [ezextensions](https://github.com/se7enxweb/ezextensions) - Exponential extensions (archive).
- [ezfind-solr-scripts](https://github.com/se7enxweb/ezfind-solr-scripts) - EZ Find init scripts.
- [ezfindsearchenginebundle](https://github.com/se7enxweb/ezfindsearchenginebundle) - An eZPublish5 / eZPlatform bundle that wraps the legacy eZFind extension to allow using Solr via the eZ5 API.
- [ezflow-ezpackage](https://github.com/se7enxweb/ezflow-ezpackage) - Dynamic Content Layouts.
- [ezforms-bundle](https://github.com/se7enxweb/ezforms-bundle) - Flexible way to associate Symfony forms to Exponential contents.
- [ezformtoken](https://github.com/se7enxweb/ezformtoken) - This repository is not used anymore, the code has been moved in the Exponential repository in the extension folder.
- [EzGfmBundle](https://github.com/se7enxweb/EzGfmBundle) - Bundle example.
- [ezgmaplocation-ezpackage](https://github.com/se7enxweb/ezgmaplocation-ezpackage) - Exponential Google Mapping Location solution within an extension.
- [ezidentitymanagementbundle](https://github.com/se7enxweb/ezidentitymanagementbundle) - An eZPublish5 / eZPlatform bundle designed to cater all your needs for custom user authentication scenarios.
- [eziftttbundle](https://github.com/se7enxweb/eziftttbundle) - IFTTT Exponential 5 connector.
- [ezini](https://github.com/se7enxweb/ezini) - Repository of the ezini project.
- [EzLandingPageLayoutsBundle](https://github.com/se7enxweb/EzLandingPageLayoutsBundle) - Adding layouts to eZ Platform 1.x Enterprise Edition.
- [ezlegacy-tools-bundle](https://github.com/se7enxweb/ezlegacy-tools-bundle) - Exponential Tools bundle.
- [ezloremipsumbundle](https://github.com/se7enxweb/ezloremipsumbundle) - A bundle for eZPublish5 / eZPlatform dedicated to mass-creation of sample/test content.
- [EzMatrixFieldTypeBundle](https://github.com/se7enxweb/EzMatrixFieldTypeBundle) - Bundle that aims to provide ezmatrix field type for Exponential Platform 5.x and higher.
- [ezmenubundle](https://github.com/se7enxweb/ezmenubundle) - EzPlatformMenuBundle is a bundle to create multi level navigation in eZ frontend Applications. This bundle is using KnpMenuBundle.
- [ezmigrationbundle](https://github.com/se7enxweb/ezmigrationbundle) - This bundle makes it easy to handle eZ Platform content upgrades/migrations.
- [eznetbeans](https://github.com/se7enxweb/eznetbeans) - Repository of the eznetbeans project.
- [ezoe](https://github.com/se7enxweb/ezoe) - Online Editor for Exponential.
- [ezpedia](https://github.com/se7enxweb/ezpedia) - Se7enx.com is a community documentation website for Exponential Platform.
- [ezplatform-activities-log](https://github.com/se7enxweb/ezplatform-activities-log) - UI Interface for several system activities and user history for eZ Platform 3+.
- [ezplatform-admin-ui](https://github.com/se7enxweb/ezplatform-admin-ui) - Repository dedicated to the Exponmential Platform Admin UI Bundle, Admin UI for eZ Platform v2+.
- [ezplatform-admin-ui-assets](https://github.com/se7enxweb/ezplatform-admin-ui-assets) - To prepare a tag for release you have to run the following command from the root directory of the bundle:.
- [ezplatform-admin-ui-modules](https://github.com/se7enxweb/ezplatform-admin-ui-modules) - Repository dedicated to re-useable React JS components for eZ Platform Admin UI.
- [ezplatform-advanced-search](https://github.com/se7enxweb/ezplatform-advanced-search) - Repository of the ezplatform-advanced-search project.
- [ezplatform-automated-translation](https://github.com/se7enxweb/ezplatform-automated-translation) - Repository of the ezplatform-automated-translation project.
- [ezplatform-captcha](https://github.com/se7enxweb/ezplatform-captcha) - One of the request me and my teammates at The Cocktail receive in the last times is to have a captcha mechanism in the admin ...
- [ezplatform-com](https://github.com/se7enxweb/ezplatform-com) - Choose.exponential.earth - The Exponential Developer Hub for the Open Source PHP CMS Exponential Platform.
- [ezplatform-content-forms](https://github.com/se7enxweb/ezplatform-content-forms) - This package provides form-based integration for the Symfony Forms into Content and User objects in Kernel.
- [ezplatform-content-variables](https://github.com/se7enxweb/ezplatform-content-variables) - Fork to contribute.
- [ezplatform-core](https://github.com/se7enxweb/ezplatform-core) - Repository dedicated to the eZ Platform Core Bundles & Components.
- [ezplatform-cron](https://github.com/se7enxweb/ezplatform-cron) - This package exposes cron/cron package for use in eZ Platform (or just plain Symfony) via a simle command ezplatform:cron:run.
- [ezplatform-demo](https://github.com/se7enxweb/ezplatform-demo) - Fork of "ezplatform" meta repository, contains code and dependencies for demo distribution of eZ Platform.
- [ezplatform-design-engine](https://github.com/se7enxweb/ezplatform-design-engine) - Design fallback system for eZ Platform similar to legacy design fallback system.
- [ezplatform-drafts-tools](https://github.com/se7enxweb/ezplatform-drafts-tools) - Repository of the ezplatform-drafts-tools project.
- [ezplatform-ee](https://github.com/se7enxweb/ezplatform-ee) - Fork of the "ezplatform" meta repository, contains changes to composer.json that pull in all dependencies from updates.ez.no for ...
- [ezplatform-graphql](https://github.com/se7enxweb/ezplatform-graphql) - GraphQL server for eZ Platform, the open source Symfony CMS.
- [ezplatform-graphql-bundle](https://github.com/se7enxweb/ezplatform-graphql-bundle) - GraphQL server for eZ Platform, the open source Symfony CMS.
- [ezplatform-graphql-page](https://github.com/se7enxweb/ezplatform-graphql-page) - EZ Platform Enterprise GraphQL integration for the Page FieldType.
- [ezplatform-http-cache](https://github.com/se7enxweb/ezplatform-http-cache) - HTTP cache handling for eZ Platform, using multi tagging (incl Varnish xkey).
- [ezplatform-hubspot](https://github.com/se7enxweb/ezplatform-hubspot) - Social Hubspot Bundle for eZ Platform3.0+.
- [ezplatform-i18n-en_US](https://github.com/se7enxweb/ezplatform-i18n-en_US) - This repository contains the english (United States) eZ Platform translations.
- [ezplatform-kernel](https://github.com/se7enxweb/ezplatform-kernel) - Exponential Platform Kernel (Repository, MVC layer, Symfony integration).
- [ezplatform-matrix-fieldtype](https://github.com/se7enxweb/ezplatform-matrix-fieldtype) - Repository dedicated to Matrix Field Type for eZ Platform, it replaces previous version found on ...
- [ezplatform-omnibox](https://github.com/se7enxweb/ezplatform-omnibox) - Omnibox search for Ibexa DXP (eZ Platform) backend.
- [ezplatform-query-fieldtype](https://github.com/se7enxweb/ezplatform-query-fieldtype) - EZ Platform field type that lists content items based by querying the repository.
- [ezplatform-query-fieldtype-original](https://github.com/se7enxweb/ezplatform-query-fieldtype-original) - This Field Type will let a content manager map an executable Repository Query to a Field.
- [ezplatform-rest](https://github.com/se7enxweb/ezplatform-rest) - Repository containing eZ Platform REST API.
- [ezplatform-richtext](https://github.com/se7enxweb/ezplatform-richtext) - EZ Platform Rich Text Field Type Bundle.
- [ezplatform-search](https://github.com/se7enxweb/ezplatform-search) - See the official documentation to learn more about features of Ibexa DXP and Ibexa Open Source.
- [ezplatform-search-extra](https://github.com/se7enxweb/ezplatform-search-extra) - Netgen's extra bits for eZ Platform search.
- [ezplatform-site-api](https://github.com/se7enxweb/ezplatform-site-api) - 7x Netgen's Site API is site building productivity layer for Exp/eZ/Ibexa Platform.
- [ezplatform-socialloginbundle](https://github.com/se7enxweb/ezplatform-socialloginbundle) - EZ Platform is the 6th generation of Exponential, it is built on top of the Symfony framework (Full Stack).
- [ezplatform-solr-search-engine](https://github.com/se7enxweb/ezplatform-solr-search-engine) - Solr powered search handler for eZ Platform (and branch 1.0 for Exponential 5.4).
- [ezplatform-standard-design](https://github.com/se7enxweb/ezplatform-standard-design) - This Bundle defines standard Design and Theme to be handled by ezplatform-design-engine.
- [ezplatform-sylius](https://github.com/se7enxweb/ezplatform-sylius) - EZ Platform and Sylius eCommerce integration.
- [ezplatform-tinymce-html-fieldtype](https://github.com/se7enxweb/ezplatform-tinymce-html-fieldtype) - EZ Platform TinyMCE HTML Editor for content datatype. Great for flexible developers!
- [ezplatform-ui-2.0-introduction](https://github.com/se7enxweb/ezplatform-ui-2.0-introduction) - Repo for introduction of v2 UI, "v2_extending_admin" for latests up to-date v2.x steps, for other previews see ...
- [ezplatform-user](https://github.com/se7enxweb/ezplatform-user) - Repository dedicated to eZ Platform User management.
- [ezplatform-vagrant](https://github.com/se7enxweb/ezplatform-vagrant) - Install eZ Platform on a VM stack built with Vagrant and Ansible.
- [ezplatform-xmltext-fieldtype](https://github.com/se7enxweb/ezplatform-xmltext-fieldtype) - (Community co-maintained) XmlText field type for eZ Platform.
- [ezplatform_rest_api_postman](https://github.com/se7enxweb/ezplatform_rest_api_postman) - Repository of the ezplatform_rest_api_postman project.
- [ezplatform_symfony_react_demo](https://github.com/se7enxweb/ezplatform_symfony_react_demo) - This example is using Symfony with react integratoin using ezplatform as headless CMS. It is more about the CMS capabilities.
- [ezpnormalizelatlng](https://github.com/se7enxweb/ezpnormalizelatlng) - An Exponential script extension which provides a simple example of how to normalize content attribute data / content.
- [EzPriceBundle](https://github.com/se7enxweb/EzPriceBundle) - Support for products price in Exponential 5.x.
- [ezpricesbundle](https://github.com/se7enxweb/ezpricesbundle) - Repository of the ezpricesbundle project.
- [ezprofilerblock](https://github.com/se7enxweb/ezprofilerblock) - Repository of the ezprofilerblock project.
- [ezpublish-community](https://github.com/se7enxweb/ezpublish-community) - (OBSOLETE) Exponential (5.x), has been obsoleted by eZ Platform, the 6th/7th generation of eZ Publish.
- [ezpublish-community-sylius](https://github.com/se7enxweb/ezpublish-community-sylius) - Exponential 5 & Sylius E-Commerce integration.
- [ezpublish-configurator](https://github.com/se7enxweb/ezpublish-configurator) - A way to configure Exponential, when using a multi stage environment.
- [ezpublish-documentation](https://github.com/se7enxweb/ezpublish-documentation) - Exponential Documentation (from mugo.ca Partners).
- [ezpublish-informaticatrentina-project](https://github.com/se7enxweb/ezpublish-informaticatrentina-project) - Installation of the eZ-Publish Informatica Trentina environment Installation guide.
- [ezpublish-kernel](https://github.com/se7enxweb/ezpublish-kernel) - Kernel (Repository, MVC layer, REST) for eZ Platform.
- [ezpublish-tools-bundle](https://github.com/se7enxweb/ezpublish-tools-bundle) - Novactive tools for Exponential 5.
- [ezpublish-version-tester](https://github.com/se7enxweb/ezpublish-version-tester) - Smoke test for known wersions of eZ: install via composer and run test suite if available.
- [ezpublishblog_imagemap](https://github.com/se7enxweb/ezpublishblog_imagemap) - Free Exponential Extension.
- [eZPublishProxyConnect](https://github.com/se7enxweb/eZPublishProxyConnect) - Vanilla Proxy Connect plugin for Exponential.
- [EzQueryTypeBackportBundle](https://github.com/se7enxweb/EzQueryTypeBackportBundle) - Backport of the eZ Platform QueryType feature to Exponential 5.
- [ezregion](https://github.com/se7enxweb/ezregion) - EZ region is an extension to the Exponential 2.x web cms. eZ region is not a killer app, but it made Exponential one for me!
- [EzRelatedInverseContentBundle](https://github.com/se7enxweb/EzRelatedInverseContentBundle) - Repository of the EzRelatedInverseContentBundle project.
- [eZRestDebugger](https://github.com/se7enxweb/eZRestDebugger) - Debugger application for Exponential REST interface.
- [ezrestdemobundle](https://github.com/se7enxweb/ezrestdemobundle) - Repository of the ezrestdemobundle project.
- [ezscan](https://github.com/se7enxweb/ezscan) - Repository of the ezscan project.
- [ezseobundle](https://github.com/se7enxweb/ezseobundle) - 7x Novactive Exponential / eZ Platform SEO Bundle.
- [ezsh](https://github.com/se7enxweb/ezsh) - PsySH implementation for Exponential 5+.
- [ezsiteaccessmatchers-bundle](https://github.com/se7enxweb/ezsiteaccessmatchers-bundle) - EZ platform Bundle providing additional siteaccess matchers.
- [ezsmartcacheclear-bundle](https://github.com/se7enxweb/ezsmartcacheclear-bundle) - This eZ Platform bundle intends to provide an Exponential like smart cache clearing mechanisme.
- [ezsocialloginbundle](https://github.com/se7enxweb/ezsocialloginbundle) - Social login for eZ Platform.
- [ezstarrating-ezpackage](https://github.com/se7enxweb/ezstarrating-ezpackage) - Star Rating is an extension that allows the addition of a rating system to Exponential content objects via a dedicated datatype.
- [EzSyliusBundle](https://github.com/se7enxweb/EzSyliusBundle) - Bridge between DemoBundle and Sylius.
- [EzSystemsPrivacyCookieBundle](https://github.com/se7enxweb/EzSystemsPrivacyCookieBundle) - This bundle adds privacy cookie banner into Symfony applications.
- [eztagsattributetype](https://github.com/se7enxweb/eztagsattributetype) - An attribute type tags to the Landing Page blocks for eZ Platform.
- [eztoolbox](https://github.com/se7enxweb/eztoolbox) - Bundle used in SQLI projects gathering some bundles like SQLI Entities Manager, SQLI ContentType Installer, SQLI Command ...
- [ezupgrade](https://github.com/se7enxweb/ezupgrade) - Stand-alone application (not an Exponential extension) automating the process of upgrading an Exponential installation.
- [ezurlfilterchinese](https://github.com/se7enxweb/ezurlfilterchinese) - Exponential URL Filter for Chinese websites.
- [EzURLTranslatorBundle](https://github.com/se7enxweb/EzURLTranslatorBundle) - Url Translation for eZ Platform.
- [ezwebin-ezpackage](https://github.com/se7enxweb/ezwebin-ezpackage) - Future home of a refreshed design extension for Exponential.
- [ezworkflowenginebundle](https://github.com/se7enxweb/ezworkflowenginebundle) - A workflow engine for eZPublish5 / eZPlatform.
- [ezwt-ezpackage](https://github.com/se7enxweb/ezwt-ezpackage) - Exponential website toolbar extension. Great for editing small to medium sized website content by untrained end users.
- [EzXmlSitemapBundle](https://github.com/se7enxweb/EzXmlSitemapBundle) - Simple Exponential Symfony Stack Sitemap Generator.
- [fieldtype-matrix](https://github.com/se7enxweb/fieldtype-matrix) - Repository dedicated to Matrix Field Type for Ibexa DXP and Ibexa Open Source.
- [fieldtype-query](https://github.com/se7enxweb/fieldtype-query) - This Field Type allows the content manager to map an executable Repository Query to a Field.
- [fieldtype-richtext](https://github.com/se7enxweb/fieldtype-richtext) - This package contains the RichText (ibexa_richtext) Field Type for Exponential Platform DXP.
- [FkrCssURLRewriteBundle](https://github.com/se7enxweb/FkrCssURLRewriteBundle) - A small assetic filter for Symfony to fix all url paths at css documents to correct urls.
- [flysystem-cloudinary](https://github.com/se7enxweb/flysystem-cloudinary) - Cloudinary adapter for Flysystem.
- [ForlagshusetLegacyIniBundle](https://github.com/se7enxweb/ForlagshusetLegacyIniBundle) - Replace Exponential INI settings files with yaml configuration files.
- [FOSHttpCache](https://github.com/se7enxweb/FOSHttpCache) - Integrate your PHP application with your HTTP caching proxy.
- [FOSHttpCacheBundle](https://github.com/se7enxweb/FOSHttpCacheBundle) - Use the FOSHttpCache library in your Symfony2 projects.
- [FOSJsRoutingBundle](https://github.com/se7enxweb/FOSJsRoutingBundle) - A pretty nice way to expose your Symfony routing to client applications.
- [Galahad-MailChimp-Synchronizer](https://github.com/se7enxweb/Galahad-MailChimp-Synchronizer) - Lets you synchronize an existing mailing list with MailChimp. The synchronization is one directional (from existing to MailChimp) ...
- [GampBundle](https://github.com/se7enxweb/GampBundle) - Google Analytics Measurement Protocol bundle for Symfony.
- [gh-workflows](https://github.com/se7enxweb/gh-workflows) - A - Ibexa Business Use License Agreement Ibexa BUL, version 2.4 or later versions as license terms may be updated from time to ...
- [githubMarkdown](https://github.com/se7enxweb/githubMarkdown) - Convert markdown to html file offline.
- [graphql](https://github.com/se7enxweb/graphql) - This package contains a GraphQL server implementation for Ibexa DXP and Ibexa Open Source.
- [graphql-php](https://github.com/se7enxweb/graphql-php) - A PHP port of GraphQL reference implementation.
- [HtmlPdfApi](https://github.com/se7enxweb/HtmlPdfApi) - An easy way for generating PDF documents from HTML code.
- [HtmlPdfApiBundle](https://github.com/se7enxweb/HtmlPdfApiBundle) - HTMLPDFAPI provides an easy way for generating PDF documents from HTML code.
- [http-cache](https://github.com/se7enxweb/http-cache) - This package contains the advanced caching features to provide HTTP cache handling for Ibexa DXP.
- [hybrid-platform-ui](https://github.com/se7enxweb/hybrid-platform-ui) - Repository of the hybrid-platform-ui project.
- [i18n](https://github.com/se7enxweb/i18n) - This is a meta repository that centralizes Ibexa translations to ease synchronization with Crowdin.
- [ibexa-2fa-bundle](https://github.com/se7enxweb/ibexa-2fa-bundle) - This repository is forked from Novactive/NovaeZ2FABundle and upgraded to work with Ibexa 4.x.
- [ibexa-admin-ui-extra](https://github.com/se7enxweb/ibexa-admin-ui-extra) - Netgen's extra bits for Ibexa CMS Admin UI.
- [ibexa-breadcrumbs-bundle](https://github.com/se7enxweb/ibexa-breadcrumbs-bundle) - Basic breadcrumb system for ibexa dxp / ezplatform websites.
- [ibexa-dataflow-bundle](https://github.com/se7enxweb/ibexa-dataflow-bundle) - Ibexa DataflowBundle is a bundle integrating Code Rhapsodie Dataflow bundle into Ibexa 4.0+.
- [ibexa-docker](https://github.com/se7enxweb/ibexa-docker) - This package contains unsupported Docker building blocks used for some of automated functional testing infrastructure at Ibexa.
- [Ibexa-documentation-developer](https://github.com/se7enxweb/Ibexa-documentation-developer) - Source for the developer documentation for Ibexa DXP (Formerly eZ Platform).
- [ibexa-documentation-user](https://github.com/se7enxweb/ibexa-documentation-user) - Source for the user documentation for Ibexa DXP.
- [ibexa-fieldtype-enhanced-link](https://github.com/se7enxweb/ibexa-fieldtype-enhanced-link) - Enhanced link field type for Ibexa CMS.
- [ibexa-fieldtype-external-video](https://github.com/se7enxweb/ibexa-fieldtype-external-video) - Repository of the ibexa-fieldtype-external-video project.
- [ibexa-fieldtype-html-text](https://github.com/se7enxweb/ibexa-fieldtype-html-text) - Html text field type for Ibexa CMS offers the possibility to render WYSIWYG field both on the frontend and in Ibexa ...
- [ibexa-forms-bundle](https://github.com/se7enxweb/ibexa-forms-bundle) - Integration of Symfony's Form component with Ibexa Platform Public API.
- [ibexa-legacy-bridge](https://github.com/se7enxweb/ibexa-legacy-bridge) - Formerly LegacyBundle, this was moved out and can be used as a optional bridge between Ibexa OSS and Exponential to simplify ...
- [ibexa-location-relationlist-fieldtype](https://github.com/se7enxweb/ibexa-location-relationlist-fieldtype) - This Ibexa dxp v.4.x bundle allow developer to add relation to location instead of content.
- [ibexa-migration-bundle](https://github.com/se7enxweb/ibexa-migration-bundle) - This bundle makes it easy to handle Ibexa DXP 4 content upgrades/migrations.
- [ibexa-scheduled-visibility](https://github.com/se7enxweb/ibexa-scheduled-visibility) - Content visibility scheduling for Ibexa CMS.
- [ibexa-search-extra](https://github.com/se7enxweb/ibexa-search-extra) - Netgen's extra search bits for Ibexa CMS.
- [ibexa-search-filter](https://github.com/se7enxweb/ibexa-search-filter) - Run the following from your website root folder to install Netgen Ibexa Search Filter:.
- [ibexa-site-api](https://github.com/se7enxweb/ibexa-site-api) - Site building productivity layer for the Ibexa CMS.
- [ibexa-xmltext-fieldtype](https://github.com/se7enxweb/ibexa-xmltext-fieldtype) - XmlText field type for Ibexa OSS.
- [IbexaLegacyWorkflow](https://github.com/se7enxweb/IbexaLegacyWorkflow) - Port of the Exponential Workflow framework to Ibexa.
- [icalBundle](https://github.com/se7enxweb/icalBundle) - Symfony Bundle to manage .ics iCal file (creating and eventually reading).
- [InlinePdfBundle](https://github.com/se7enxweb/InlinePdfBundle) - An Exponential bundle providing routing and a controller for inline display of PDF files with friendly URL aliases.
- [javascript-cookie-control](https://github.com/se7enxweb/javascript-cookie-control) - JavaScript module for controling cookie consent on your website.
- [jdfilter](https://github.com/se7enxweb/jdfilter) - URL Alias Filter for multilingual Exponential websites with a Chinese siteaccess to create URLs based on the English object names.
- [JjalvarezlPDFjsViewerBundle](https://github.com/se7enxweb/JjalvarezlPDFjsViewerBundle) - PDF.js bundle for Symfony 4.
- [JMSPaymentBridge](https://github.com/se7enxweb/JMSPaymentBridge) - This bridge allows you to use jms payment plugins but in payum like way.
- [JMSTranslationBundle](https://github.com/se7enxweb/JMSTranslationBundle) - Puts the Symfony2 Translation Component on steroids.
- [jquery.ngResponsiveTables](https://github.com/se7enxweb/jquery.ngResponsiveTables) - This jQuery plugin converts regular table view into user friendly table for mobile devices.
- [KeyMediaBundle](https://github.com/se7enxweb/KeyMediaBundle) - Symfony / Exponential Platform bundle for KeyMedia.
- [KnpMenu](https://github.com/se7enxweb/KnpMenu) - Menu Library for PHP.
- [KnpMenuBundle](https://github.com/se7enxweb/KnpMenuBundle) - Object Oriented menus for your Symfony project.
- [kueueingbundle](https://github.com/se7enxweb/kueueingbundle) - A Symfony Bundle offering functionality related to message queuing systems.
- [kueueingbundle-demos](https://github.com/se7enxweb/kueueingbundle-demos) - Demos for the Kaliop Queueing Bundle.
- [kueueingbundle-kinesis](https://github.com/se7enxweb/kueueingbundle-kinesis) - Adds support for AWS Kinesis to the Kaliop Queueing Bundle.
- [kueueingbundle-sqs](https://github.com/se7enxweb/kueueingbundle-sqs) - Kaliop Queueing Bundle - Amazon SQS plugin.
- [kueueingbundle-stomp](https://github.com/se7enxweb/kueueingbundle-stomp) - Kaliop Queueing Bundle - STOMP plugin.
- [launchpad](https://github.com/se7enxweb/launchpad) - CLI tool to bootstrap an eZ Platform project Docker stack / #justcode.
- [layouts-coding-standard](https://github.com/se7enxweb/layouts-coding-standard) - Coding standard for Netgen Layouts.
- [layouts-core](https://github.com/se7enxweb/layouts-core) - Netgen Layouts enables you to build and manage complex web pages in a simpler way and with less coding.
- [layouts-docs](https://github.com/se7enxweb/layouts-docs) - Developer docs for Netgen Layouts.
- [layouts-ezplatform](https://github.com/se7enxweb/layouts-ezplatform) - Netgen Layouts & Exponential / eZ Platform integration.
- [layouts-ezplatform-relation-list-query](https://github.com/se7enxweb/layouts-ezplatform-relation-list-query) - This bundle provides Netgen Layouts query that makes it possible to add items to block via relation list field type available in ...
- [layouts-ezplatform-site-api](https://github.com/se7enxweb/layouts-ezplatform-site-api) - Netgen Layouts & eZ Platform Site API integration.
- [layouts-ezplatform-tags-query](https://github.com/se7enxweb/layouts-ezplatform-tags-query) - This bundle provides Netgen Layouts query that makes it possible to add items to block via Tags field type available in any ...
- [layouts-ibexa](https://github.com/se7enxweb/layouts-ibexa) - Netgen Layouts & Ibexa DXP integration.
- [layouts-ibexa-relation-list-query](https://github.com/se7enxweb/layouts-ibexa-relation-list-query) - This bundle provides Netgen Layouts query that makes it possible to add items to block via relation list field type available in ...
- [layouts-ibexa-site-api](https://github.com/se7enxweb/layouts-ibexa-site-api) - Netgen Layouts & Ibexa Site API integration.
- [layouts-ibexa-tags-query](https://github.com/se7enxweb/layouts-ibexa-tags-query) - This bundle provides Netgen Layouts query that makes it possible to add items to block via Tags field type available in any ...
- [layouts-remote-media](https://github.com/se7enxweb/layouts-remote-media) - Netgen Layouts & Remote Media integration.
- [layouts-routing](https://github.com/se7enxweb/layouts-routing) - Repository of the layouts-routing project.
- [layouts-standard](https://github.com/se7enxweb/layouts-standard) - Netgen Layouts enables you to build and manage complex web pages in a simpler way and with less coding.
- [layouts-symfony-site](https://github.com/se7enxweb/layouts-symfony-site) - Skeleton project allowing you to bootstrap a new site based on Netgen Layouts and Symfony.
- [layouts-ui](https://github.com/se7enxweb/layouts-ui) - Netgen Layouts user interface.
- [layouts-ui-components](https://github.com/se7enxweb/layouts-ui-components) - A set of Lit based web components for driving frontend editing features.
- [legacy-cli](https://github.com/se7enxweb/legacy-cli) - This is the legacy version of Platform.sh's command-line interface. The new version is at:.
- [LegacyBridge](https://github.com/se7enxweb/LegacyBridge) - (7x and Community co-maintained) Formerly LegacyBundle, this was moved out and can be used as a optional bridge between ...
- [LiipImagineBundle](https://github.com/se7enxweb/LiipImagineBundle) - Symfony Bundle to assist in imagine manipulation using the imagine library.
- [ListenersDebugCommandBundle](https://github.com/se7enxweb/ListenersDebugCommandBundle) - A Symfony 2 console command to debug listeners.
- [LiveVotingBundle](https://github.com/se7enxweb/LiveVotingBundle) - Voting application for Web Summer Camp.
- [local-development-setup](https://github.com/se7enxweb/local-development-setup) - Netgen's Local Development Setup.
- [LoginByEmailBundle](https://github.com/se7enxweb/LoginByEmailBundle) - An Exponential 5 / eZ Platform bundle enabling users to login to Exponential using either username or email address.
- [LolautruchePaylineBundle](https://github.com/se7enxweb/LolautruchePaylineBundle) - Symfony integration for Payline payment system.
- [MasevSettingsBundle](https://github.com/se7enxweb/MasevSettingsBundle) - Masev SettingsBundle introduce a settings system into Exponential 5.x, administration is possible thanks to an interface in ...
- [MatrixFieldTypeBundle](https://github.com/se7enxweb/MatrixFieldTypeBundle) - Repo for Joe to contribute initial eZ Matrix FieldType bundle.
- [media-site](https://github.com/se7enxweb/media-site) - 7x Netgen Media Site (Powered by Netgen Layouts & Exponential Platform).
- [media-site-data](https://github.com/se7enxweb/media-site-data) - Demo data for 7x Netgen Media Site.
- [media-site-docs](https://github.com/se7enxweb/media-site-docs) - If any of the following steps fail, rerun the commands with sudo.
- [media-site-legacy](https://github.com/se7enxweb/media-site-legacy) - 7x Netgen Media Site Legacy - A variant of Netgen Media Site with Ibexa v4 OSS and Exponential Legacy (Powered by Netgen Layouts).
- [media-site-legacy-data](https://github.com/se7enxweb/media-site-legacy-data) - Demo data for Netgen Media Site with Ibexa and Exponential.
- [messenger](https://github.com/se7enxweb/messenger) - This source code is available separately under the following licenses:.
- [metadata-bundle](https://github.com/se7enxweb/metadata-bundle) - 7x Exponential Platform Metadata bundle for Exponential / eZ Platform.
- [mixedfeed](https://github.com/se7enxweb/mixedfeed) - A PHP library to get social networks feeds and merge them.
- [netgen-coding-standard](https://github.com/se7enxweb/netgen-coding-standard) - Coding standard for Netgen packages.
- [netgen-ezpublish-kernel](https://github.com/se7enxweb/netgen-ezpublish-kernel) - Exponential API and kernel. This is the heart of Exponential 5. This is a v2014.11 kernel, maintained for bugfixes by Netgen.
- [netgen-toolbar](https://github.com/se7enxweb/netgen-toolbar) - To add the Netgen Toolbar to your Symfony project, use Composer for easy installation. Run the following command:.
- [netgen-vagrant-ansible-ezplatform](https://github.com/se7enxweb/netgen-vagrant-ansible-ezplatform) - Vagrant & Ansible setup for eZ Platform.
- [netgen-vagrant-ansible-ezpublish](https://github.com/se7enxweb/netgen-vagrant-ansible-ezpublish) - Vagrant setup with Ansible provisioner configured for running Exponential projects.
- [NetgenAdminUIBundle](https://github.com/se7enxweb/NetgenAdminUIBundle) - Netgen Admin UI (Maintained by 7x) which implements an alternate administration UI for eZ Platform, based on Exponential ...
- [NetgenAdminUISyliusBundle](https://github.com/se7enxweb/NetgenAdminUISyliusBundle) - This bundle integrates Sylius into Netgen Admin UI.
- [NetgenBirthdayBundle](https://github.com/se7enxweb/NetgenBirthdayBundle) - This bundle provides an Exponential / eZ Platform field type that stores the date in the format of YYYY-MM-DD in the attribute ...
- [NetgenContentTypeListBundle](https://github.com/se7enxweb/NetgenContentTypeListBundle) - Netgen Content Type List Bundle is an Exponential and eZ Platform bundle that provides a field type to select and store a list of ...
- [NetgenDemoSiteApp](https://github.com/se7enxweb/NetgenDemoSiteApp) - Netgen Demo Site App is a prototype application built with React Native (v0.33) that fetches content from Exponential REST API.
- [NetgenDocs](https://github.com/se7enxweb/NetgenDocs) - If any of the following steps fail, rerun the commands with sudo.
- [NetgenEnhancedBinaryFileBundle](https://github.com/se7enxweb/NetgenEnhancedBinaryFileBundle) - Netgen Enhanced Binary FIle Bundle is an eZ Platform bundle that provides a field type that reimplements ezbinaryfile field type.
- [NetgenEnhancedSelectionBundle](https://github.com/se7enxweb/NetgenEnhancedSelectionBundle) - Netgen Enhanced Selection Bundle is an Exponential and eZ Platform bundle that provides a field type that reimplements ...
- [NetgenEzFormsBundle](https://github.com/se7enxweb/NetgenEzFormsBundle) - Integration of Symfony's Form component with Exponential / eZ Platform Public API.
- [NetgenEzSocialConnectBundle](https://github.com/se7enxweb/NetgenEzSocialConnectBundle) - Integration of HWIOAuth bundle for social login with eZ Platform / Exponential.
- [NetgenEzSyliusBundle](https://github.com/se7enxweb/NetgenEzSyliusBundle) - Bundle supporting integration of eZ Platform & Sylius eCommerce.
- [NetgenHybridApproachBundle](https://github.com/se7enxweb/NetgenHybridApproachBundle) - Exponential Summer Camp 2014 workshop repo.
- [NetgenInformationCollectionBundle](https://github.com/se7enxweb/NetgenInformationCollectionBundle) - Information collection alike feature for Exponential 5/eZ Platform.
- [NetgenOpenGraphBundle](https://github.com/se7enxweb/NetgenOpenGraphBundle) - Netgen Open Graph Bundle is an Exponential and eZ Platform bundle that allows simple integration with Open Graph protocol.
- [NetgenOpenWeatherMapBundle](https://github.com/se7enxweb/NetgenOpenWeatherMapBundle) - Netgen OpenWeatherMap Bundle is an Exponential / eZ Platform bundle for working with API.
- [NetgenRemoteMediaBundle](https://github.com/se7enxweb/NetgenRemoteMediaBundle) - Netgen Remote Media Bundle is an eZ Platform and Exponential extension providing field type which supports remote resource ...
- [NetgenRichTextDataTypeBundle](https://github.com/se7enxweb/NetgenRichTextDataTypeBundle) - 7x Netgen RichText datatype bundle allows Exponential to work with rich text (ezrichtext) field type available in eZ Platform.
- [NetgenRSSFeedBundle](https://github.com/se7enxweb/NetgenRSSFeedBundle) - This bundle implements RSS feed feature in eZ Platform stack.
- [netgensearchandfilterbundle](https://github.com/se7enxweb/netgensearchandfilterbundle) - Netgen Search And Filter Bundle is an Exponential 5 solution for configuring pages with custom searching and filtering.
- [NetgenSiteAccessRoutesBundle](https://github.com/se7enxweb/NetgenSiteAccessRoutesBundle) - Netgen Siteaccess Routes Bundle is an Exponential / eZ Platform bundle which allows you to specify in which siteaccesses or ...
- [ngsymfonytools-bundle](https://github.com/se7enxweb/ngsymfonytools-bundle) - Integration of netgen/ngsymfonytools as a Legacy Bundle.
- [Nova-eZPlatform-Bundles](https://github.com/se7enxweb/Nova-eZPlatform-Bundles) - This is the Mono Repo that manages all the Ibexa (and eZ Platform) bundles provided by AlmaviaCX (former Novactive).
- [NovaAssetsBundler](https://github.com/se7enxweb/NovaAssetsBundler) - API for generating Webpack encore config.
- [NovaCollection](https://github.com/se7enxweb/NovaCollection) - Collection implementation that wraps regular PHP arrays.
- [NovaeZAccelerator](https://github.com/se7enxweb/NovaeZAccelerator) - Novactive eZ Accelerator is an eZ Platform bundle for performance optimizations.
- [NovaeZAlgoliaSearchEngine](https://github.com/se7enxweb/NovaeZAlgoliaSearchEngine) - This repository is what we call a "subtree split": a read-only copy of one directory of the main repository.
- [NovaeZCloudinaryBundle](https://github.com/se7enxweb/NovaeZCloudinaryBundle) - Novactive eZ Cloudinary Bundle is an eZPlatform bundle for Images optimizations and manipulations.
- [NovaeZEditHelpBundle](https://github.com/se7enxweb/NovaeZEditHelpBundle) - This repository is what we call a "subtree split": a read-only copy of one directory of the main repository.
- [NovaeZEnhancedImageAssetBundle](https://github.com/se7enxweb/NovaeZEnhancedImageAssetBundle) - Provide enhanced "image" and "image asset" field for ezplatform.
- [NovaeZExtraBundle](https://github.com/se7enxweb/NovaeZExtraBundle) - This repository is what we call a "subtree split": a read-only copy of one directory of the main repository.
- [NovaeZFastlyImageOptimizerBundle](https://github.com/se7enxweb/NovaeZFastlyImageOptimizerBundle) - This repository is what we call a "subtree split": a read-only copy of one directory of the main repository.
- [NovaeZFormBuilderMigrationBundle](https://github.com/se7enxweb/NovaeZFormBuilderMigrationBundle) - Bundle to ease the migration from ezstudio-form-builder forms to ezplatform-form-builder forms.
- [NovaeZLdapAuthenticatorBundle](https://github.com/se7enxweb/NovaeZLdapAuthenticatorBundle) - Provide an LDAP authenticator for eZPlatform.
- [NovaeZMailingBundle](https://github.com/se7enxweb/NovaeZMailingBundle) - Nova eZ Mailing - A Mailing/Newsletter bundle for eZ Platform.
- [NovaeZMaintenanceBundle](https://github.com/se7enxweb/NovaeZMaintenanceBundle) - This repository is what we call a "subtree split": a read-only copy of one directory of the main repository.
- [NovaeZMenuManagerBundle](https://github.com/se7enxweb/NovaeZMenuManagerBundle) - This repository is what we call a "subtree split": a read-only copy of one directory of the main repository.
- [NovaeZProtectedContentBundle](https://github.com/se7enxweb/NovaeZProtectedContentBundle) - An eZ Platform bundle that provides quick protection on Contents.
- [NovaeZRssFeedBundle](https://github.com/se7enxweb/NovaeZRssFeedBundle) - A bundle used to generate RSS feeds based on ez contents.
- [NovaeZSiteAccessFactoryBundle](https://github.com/se7enxweb/NovaeZSiteAccessFactoryBundle) - EZ Platform SiteAccess Factory Bundle: A bundle that creates SiteAccess on the fly.
- [NovaeZSlackBundle](https://github.com/se7enxweb/NovaeZSlackBundle) - EZ Platform bundle that provides a complete Slack integration.
- [NovaeZSolrSearchExtraBundle](https://github.com/se7enxweb/NovaeZSolrSearchExtraBundle) - An eZ Platform bundle which extend the Solr search handler.
- [NovaeZStaticTemplatesBundle](https://github.com/se7enxweb/NovaeZStaticTemplatesBundle) - Access Twig template thanks to an auto-injected SiteAccess to simplify Front-End Development.
- [NovaFormBuilderBundle](https://github.com/se7enxweb/NovaFormBuilderBundle) - A bundle to create dynamic Symfony form.
- [NtlmBundle](https://github.com/se7enxweb/NtlmBundle) - NTLM authentication provider for Symfony2, with form login failover.
- [oauth2-server-bundle](https://github.com/se7enxweb/oauth2-server-bundle) - Symfony bundle for the OAuth2 Server.
- [openapi](https://github.com/se7enxweb/openapi) - Netgen's OpenAPI implementation.
- [openapi-ibexa](https://github.com/se7enxweb/openapi-ibexa) - OpenAPI implementation for Ibexa CMS.
- [OpenMagazineBundle](https://github.com/se7enxweb/OpenMagazineBundle) - Exponential 5 OpenMagazine bundle.
- [oss](https://github.com/se7enxweb/oss) - 7x Exponential Platform OSS (Pure).
- [oss-skeleton](https://github.com/se7enxweb/oss-skeleton) - A - Ibexa Business Use License Agreement Ibexa BUL, version 2.4 or later versions as license terms may be updated from time to ...
- [PageBundle](https://github.com/se7enxweb/PageBundle) - Ibexa OSS alternative to old eZ Flow extension for eZ publish.
- [payum-redsys-bundle](https://github.com/se7enxweb/payum-redsys-bundle) - Symfony bundle to work with payum-redsys library.
- [personalization-client](https://github.com/se7enxweb/personalization-client) - This source code is available separately under the following licenses:.
- [php-idml](https://github.com/se7enxweb/php-idml) - A simple class to handle file management of Adobe InDesign IDML files.
- [PierSongs](https://github.com/se7enxweb/PierSongs) - Geeky drinking songs from PHP Summer Camp.
- [platform-samples](https://github.com/se7enxweb/platform-samples) - A public place for all platform sample projects.
- [PlatformUIBundle](https://github.com/se7enxweb/PlatformUIBundle) - Main Bundle to provide YUI based editorial/admin UI for eZ Platform v1 on top of REST API In v2 replaced by ezplatform-admin-ui ...
- [polyfill-php82](https://github.com/se7enxweb/polyfill-php82) - This package provides access to functions not otherwise provided by Symfony Polyfills.
- [product-catalog-date-attribute](https://github.com/se7enxweb/product-catalog-date-attribute) - This package contains the product-catalog-date-attribute functionality for Ibexa DXP.
- [ProductCategoryBundle](https://github.com/se7enxweb/ProductCategoryBundle) - Support for Product Categories in eZ 5.
- [PsyshBundle](https://github.com/se7enxweb/PsyshBundle) - A command line REPL bundle for Symfony using PsySH.
- [pvrEzCommentBundle](https://github.com/se7enxweb/pvrEzCommentBundle) - The pvrEzCommentBundle adds support for comments for Exponential 5.
- [PvrEzSocialBundle](https://github.com/se7enxweb/PvrEzSocialBundle) - Publish your content on Social Networks.
- [query-translator](https://github.com/se7enxweb/query-translator) - A search query translator with AST representation.
- [query-translator-demo](https://github.com/se7enxweb/query-translator-demo) - Demo project for the Query Translator library.
- [rector](https://github.com/se7enxweb/rector) - Ibexa Rector refactoring tool rule sets.
- [remote-media-ibexa](https://github.com/se7enxweb/remote-media-ibexa) - Netgen Remote Media & Ibexa DXP integration.
- [repository-forms](https://github.com/se7enxweb/repository-forms) - Bundle provides form-based integration for the Symfony Forms into Repository Value objects in Kernel.
- [rest](https://github.com/se7enxweb/rest) - This bundle adds REST remote API to Ibexa DXP and Ibexa Open Source.
- [search](https://github.com/se7enxweb/search) - See the official documentation to learn more about features of Ibexa DXP and Ibexa Open Source.
- [SemaMinifierBundle](https://github.com/se7enxweb/SemaMinifierBundle) - This Symfony2 bundle allows you to minify html code, combine and minify JavaScript files and CSS files without Java VM.
- [SensioDistributionBundle](https://github.com/se7enxweb/SensioDistributionBundle) - Base bundle for Symfony Distributions.
- [sensiolabs-security-checker](https://github.com/se7enxweb/sensiolabs-security-checker) - PHP frontend for security.symfony.com.
- [site-bundle](https://github.com/se7enxweb/site-bundle) - 7x Netgen Site Bundle is an Exponential Platform bundle that implements common features that are used by 7x Netgen Suite to ...
- [site-generator-bundle](https://github.com/se7enxweb/site-generator-bundle) - This bundle generates a Netgen Site project.
- [site-legacy-bundle](https://github.com/se7enxweb/site-legacy-bundle) - 7x Netgen Site Legacy Bundle is an Exponential Platform / eZ Platform bundle that implements common features that are used by ...
- [Slurpy](https://github.com/se7enxweb/Slurpy) - A PHP wrapper for the pdftk command-line tool for working with PDF.
- [solr](https://github.com/se7enxweb/solr) - This package contains the Solr search engine implementation for Ibexa DXP.
- [standard-design](https://github.com/se7enxweb/standard-design) - This package contains the standard Ibexa DXP design and theme to be handled by ezplatform-design-engine.
- [summercamp-2015](https://github.com/se7enxweb/summercamp-2015) - Vagrant setup with Ansible provisioner configured for running Summer Camp 2015 virtual machine.
- [summercamp-2016](https://github.com/se7enxweb/summercamp-2016) - Repository with all workshops presented at Web Summer Camp 2016.
- [summit-2025-collaboration](https://github.com/se7enxweb/summit-2025-collaboration) - Code for the Collaboration presentation during Ibexa Summit 2025.
- [summit-2025-creating-field-type](https://github.com/se7enxweb/summit-2025-creating-field-type) - Code for the Creating Field Type presentation during Ibexa Summit 2025.
- [summit-2025-http-caching](https://github.com/se7enxweb/summit-2025-http-caching) - The code in this repo was used for the presentation "The Art of Caching" at Ibexa Summit 2025.
- [summit-2025-private-ai](https://github.com/se7enxweb/summit-2025-private-ai) - This is a Symfony Flex website skeleton allowing installation of all editions of Ibexa DXP and Ibexa Open Source.
- [summit-2025-rector](https://github.com/se7enxweb/summit-2025-rector) - Ibexa Summit 2025 Rector talk materials.
- [summit-2025-search](https://github.com/se7enxweb/summit-2025-search) - Repository of the summit-2025-search project.
- [sword-bundle](https://github.com/se7enxweb/sword-bundle) - Modern WordPress development with Symfony.
- [SyliusAkeneoPlugin](https://github.com/se7enxweb/SyliusAkeneoPlugin) - This Sylius plugin allows you to import data from Akeneo PIM.
- [symfony-bundle-plugins](https://github.com/se7enxweb/symfony-bundle-plugins) - Allow Symfony bundles to have plugins.
- [symfony-tools](https://github.com/se7enxweb/symfony-tools) - Collection of polyfill (backport) and incubator features for Symfony 3.
- [system-info](https://github.com/se7enxweb/system-info) - 7x Exponential Platform DXP System Info Bundle.
- [taggify](https://github.com/se7enxweb/taggify) - Small library to create tags by typing.
- [TagsBundle](https://github.com/se7enxweb/TagsBundle) - Netgen Tags Bundle is an eZ Platform bundle for taxonomy management and easier classification of content, providing more ...
- [TedivmStashBundle](https://github.com/se7enxweb/TedivmStashBundle) - Symfony Bundle for the Stash Caching Library.
- [templated-uri-bundle](https://github.com/se7enxweb/templated-uri-bundle) - Fork of hautelook/templated-uri-bundle. Symfony Bundle for the library.
- [templated-uri-router](https://github.com/se7enxweb/templated-uri-router) - Fork of hautelook/templated-uri-router. Symfony2 UrlGenerator that provides a RFC-6570 compatible router and URL Generator.
- [TuteiSitemapBundle](https://github.com/se7enxweb/TuteiSitemapBundle) - Sitemap bundle for Exponential 5. Keywords: Exponential, ezpublish5, symfony2, Symfony.
- [twig-components](https://github.com/se7enxweb/twig-components) - Ibexa Twig Components is bundle that enables dynamic component registration and rendering in Ibexa applications.
- [UniqueDatatypesBundle](https://github.com/se7enxweb/UniqueDatatypesBundle) - Exponential 5 bundle providing unique datatypes by wrapping the legacy ezuniquedatatypes extension.
- [user](https://github.com/se7enxweb/user) - Repository dedicated to Ibexa DXP and Ibexa Open Source User management.
- [UserProfilingBlockBundle](https://github.com/se7enxweb/UserProfilingBlockBundle) - The EzUserProfilingBlockBundle allow you to personalize the content of the landingpage when using eZ Platform 1.x Enterprise ...
- [vagrant-ezpublish](https://github.com/se7enxweb/vagrant-ezpublish) - Repository of the vagrant-ezpublish project.
- [VCSLiveViewer](https://github.com/se7enxweb/VCSLiveViewer) - An example how to have a live representation of your content with Varnish Custom Statistic, d3.js and eZ Studio Demo.
- [website-skeleton](https://github.com/se7enxweb/website-skeleton) - This is a Symfony Flex website skeleton allowing installation of all editions of Ibexa DXP and Ibexa Open Source.
- [wikidata](https://github.com/se7enxweb/wikidata) - A PHP client for working with Wikidata API.
- [wordpress-bundle](https://github.com/se7enxweb/wordpress-bundle) - Use WordPress and Symfony together using a Symfony bundle.
- [Wordpress2Ibexa](https://github.com/se7enxweb/Wordpress2Ibexa) - This bundle import data from WordPress into ibexa. this is a Beta-version Content imported from WordPress - Catagory - post and ...
- [WscLiveVoting](https://github.com/se7enxweb/WscLiveVoting) - Voting application for Web Summer Camp.
- [xrowmetadata-bundle](https://github.com/se7enxweb/xrowmetadata-bundle) - (deprecated) Fixes custom xrow datatypes xrowMetadata for eZ5.

### Libraries and frameworks

Forks of the libraries and frameworks Exponential depends on or works next to: Symfony components, Zeta (expcomponents), Twig, Flysystem, database tools and other PHP and JavaScript projects.

- [adminneo](https://github.com/se7enxweb/adminneo) - 🛠️ Powerful database manager in a single PHP file.
- [ansible-role-aws-tools](https://github.com/se7enxweb/ansible-role-aws-tools) - Ansible role for installing AWS tools, like awscli, cloudwatch logs agent, codedeploy agent, etc...
- [Asciiville](https://github.com/se7enxweb/Asciiville) - ASCII Art, Animation, and Utilities.
- [autopgsqlbackup](https://github.com/se7enxweb/autopgsqlbackup) - Automatic PostgreSQL Backup Script.
- [awesome](https://github.com/se7enxweb/awesome) - 😎 Awesome lists about all kinds of interesting topics.
- [awesome-plone](https://github.com/se7enxweb/awesome-plone) - Add-ons and resources for the CMS Plone.
- [cal.com](https://github.com/se7enxweb/cal.com) - Scheduling infrastructure for absolutely everyone.
- [Chat-API](https://github.com/se7enxweb/Chat-API) - The PHP WhatsApp library.
- [cjw-network.github.io](https://github.com/se7enxweb/cjw-network.github.io) - CJW Network Website.
- [cjw-summercamp-slides](https://github.com/se7enxweb/cjw-summercamp-slides) - EZ Summercamp Slides 2015.
- [cmd-chat](https://github.com/se7enxweb/cmd-chat) - My ISP tried to block this repo. 🤐 A truly peer-to-peer, end-to-end encrypted CLI chat that leaves NO logs. Perfect for...
- [ComposerParameterHandler](https://github.com/se7enxweb/ComposerParameterHandler) - Composer script handling your ignored parameter file.
- [cookieconsent](https://github.com/se7enxweb/cookieconsent) - A JavaScript based solution for blocking/allowing even 3rd party cookies to comply with GDPR.
- [DatabaseSchema](https://github.com/se7enxweb/DatabaseSchema) - Repository of the DatabaseSchema project.
- [dbbackup](https://github.com/se7enxweb/dbbackup) - A simple MySQL backup tool to handle MySQL backups from multiple servers and projects via SSH.
- [docker-symfony-deprecation-detector](https://github.com/se7enxweb/docker-symfony-deprecation-detector) - A Docker image to run Symfony Deprecation Detector.
- [Document](https://github.com/se7enxweb/Document) - Repository of the Document project.
- [docx-editor](https://github.com/se7enxweb/docx-editor) - Open-source WYSIWYG .docx editor library with canonical OOXML, tracked changes, and real-time collaboration.
- [educenter-hugo](https://github.com/se7enxweb/educenter-hugo) - Educenter is an educational website template powered by Hugo. It can be used as an online teaching platform, school and ...
- [ember-cloudflare](https://github.com/se7enxweb/ember-cloudflare) - Open Source Slack and Campfire inspired chat with one click deploy to Cloudflare.
- [error-pages](https://github.com/se7enxweb/error-pages) - 🚧 Pretty server's error pages in the Docker image & Git repository (for traefik, Kubernetes, nginx and so on).
- [EventLogDatabaseTiein](https://github.com/se7enxweb/EventLogDatabaseTiein) - Repository of the EventLogDatabaseTiein project.
- [ExcalidrawZ](https://github.com/se7enxweb/ExcalidrawZ) - Excalidraw app for mac. Powered by pure SwiftUI.
- [Execution](https://github.com/se7enxweb/Execution) - Repository of the Execution project.
- [expcomponents-archive](https://github.com/se7enxweb/expcomponents-archive) - Create, modify and extract archive files: Tar (ustar, v7, pax and GNU) and Zip.
- [ez-react-todo](https://github.com/se7enxweb/ez-react-todo) - EZ Platform JS CAPI React.js demo.
- [ez5oecustomtag](https://github.com/se7enxweb/ez5oecustomtag) - Show eZ Online Editor custom tags in new Sf Stack.
- [ez_solr_cores](https://github.com/se7enxweb/ez_solr_cores) - Repository of the ez_solr_cores project.
- [ezplatform-alloyeditor-element-width](https://github.com/se7enxweb/ezplatform-alloyeditor-element-width) - 7x Exponential Platform bundle: UI to edit element width in Online Editor — se7enxweb fork with se7enxweb/* dependency fixes.
- [Faker](https://github.com/se7enxweb/Faker) - A PHP library that generates fake data for you.
- [File](https://github.com/se7enxweb/File) - Repository of the File project.
- [find_images_with_gps_exif_data](https://github.com/se7enxweb/find_images_with_gps_exif_data) - Search GPS info in images in a directory (recursively) - useful for privacy issue.
- [flysystem](https://github.com/se7enxweb/flysystem) - 1.x with security backports, as se7enxweb/flysystem (fork of thephpleague/flysystem).
- [freshping-telegram](https://github.com/se7enxweb/freshping-telegram) - Use freshping.io webhook to send notification through Telegram App when website is down.
- [github-trends](https://github.com/se7enxweb/github-trends) - 🚀 Level up your GitHub profile readme with customizable cards including LOC statistics!
- [glow](https://github.com/se7enxweb/glow) - Render markdown on the CLI, with pizzazz! 💅🏻.
- [googlesheet](https://github.com/se7enxweb/googlesheet) - Repository of the googlesheet project.
- [GraphDatabaseTiein](https://github.com/se7enxweb/GraphDatabaseTiein) - Repository of the GraphDatabaseTiein project.
- [Hacker-News](https://github.com/se7enxweb/Hacker-News) - A native macOS client for Hacker News, built with SwiftUI.
- [HackerNewsRestAPI](https://github.com/se7enxweb/HackerNewsRestAPI) - Documentation and Samples for the Official HN API.
- [httpd_exporter](https://github.com/se7enxweb/httpd_exporter) - A apache exporter for prometheus via mod_status.
- [llm.asm](https://github.com/se7enxweb/llm.asm) - Qwen3-0.6B inference (12 KB), bare-metal bootable OS (22 KB), and from-scratch Mini-GPT trainer with live Braille TUI (32 KB) in ...
- [LYNX-SHARE](https://github.com/se7enxweb/LYNX-SHARE) - Lightweight open-source DAW in C++20/JUCE with the FL Studio workflow: Channel Rack, Piano Roll, Playlist, Mixer and .flp import.
- [makefiletutorial](https://github.com/se7enxweb/makefiletutorial) - Learn make by example.
- [marmot](https://github.com/se7enxweb/marmot) - A distributed SQLite server with MySQL wire compatible interface.
- [mediata-ezpage-fieldtype-bundle](https://github.com/se7enxweb/mediata-ezpage-fieldtype-bundle) - Exponential Platform v4 / Ibexa4 eZ Flow / eZ Page FieldType Bundle (Tested as working) via 7x NG Admin UI and Pure Symfony ...
- [mugo_lovestack_demo](https://github.com/se7enxweb/mugo_lovestack_demo) - Installation Package.
- [MvcAuthenticationTiein](https://github.com/se7enxweb/MvcAuthenticationTiein) - Repository of the MvcAuthenticationTiein project.
- [MvcFeedTiein](https://github.com/se7enxweb/MvcFeedTiein) - Repository of the MvcFeedTiein project.
- [MvcMailTiein](https://github.com/se7enxweb/MvcMailTiein) - Repository of the MvcMailTiein project.
- [MvcTemplateTiein](https://github.com/se7enxweb/MvcTemplateTiein) - Repository of the MvcTemplateTiein project.
- [notetux-plus-plus](https://github.com/se7enxweb/notetux-plus-plus) - Porting of the famous npp for Mac Apple Silicon on Linux.
- [nusoap](https://github.com/se7enxweb/nusoap) - Advanced Soap Web Service API Library for Exponential (Tested with Exponential 6.0).
- [oci18n](https://github.com/se7enxweb/oci18n) - Script per aggiornare i file di traduzione di estensioni Exponential usando come sorgente un Google Spreadsheet.
- [ocsensorapi](https://github.com/se7enxweb/ocsensorapi) - Repository of the ocsensorapi project.
- [Payum](https://github.com/se7enxweb/Payum) - PHP Payment processing library. It offers everything you need to work with payments: Credit card & offsite purchasing ...
- [payum-redsys](https://github.com/se7enxweb/payum-redsys) - An open source, community-driven project. Pull requests are very welcome.
- [pdf-bot](https://github.com/se7enxweb/pdf-bot) - 🤖 A Node queue API for generating PDFs using headless Chrome. Comes with a CLI, S3 storage and webhooks for notifying subscribers ...
- [PersistentObjectDatabaseSchemaTiein](https://github.com/se7enxweb/PersistentObjectDatabaseSchemaTiein) - Repository of the PersistentObjectDatabaseSchemaTiein project.
- [php-interview-exercises](https://github.com/se7enxweb/php-interview-exercises) - Some exercises to practice whiteboard interview questions in PHP.
- [PHP-Parser](https://github.com/se7enxweb/PHP-Parser) - A PHP parser written in PHP.
- [php-ssh](https://github.com/se7enxweb/php-ssh) - An experimental object oriented SSH api in PHP.
- [phpdox](https://github.com/se7enxweb/phpdox) - Documentation generator for PHP Code using standard technology (SRC, DOCBLOCK, XML and XSLT).
- [PhpGenerator](https://github.com/se7enxweb/PhpGenerator) - Repository of the PhpGenerator project.
- [primer](https://github.com/se7enxweb/primer) - 7x Primer v1.5.0.x - The official continuation of the original Symfony v1.x Framework maintained by 7x.
- [projects-ez-no](https://github.com/se7enxweb/projects-ez-no) - Source code caption for the now deprecated projects.ez.no forge website.
- [Reflection](https://github.com/se7enxweb/Reflection) - Repository of the Reflection project.
- [request-shield](https://github.com/se7enxweb/request-shield) - A mini web application firewall for PHP. Harden any PHP website in minutes — even on simple shared hosting.
- [rpg](https://github.com/se7enxweb/rpg) - Modern PostgreSQL terminal written in Rust. psql-compatible, with built-in DBA diagnostics and AI assistant.
- [s3-backed-ftp](https://github.com/se7enxweb/s3-backed-ftp) - Factual's open source dockerfiles.
- [schemadoc](https://github.com/se7enxweb/schemadoc) - Primary goal: documentation of the Exponential database schema For this time, foreign keys will only be applied to the DB so that ...
- [setup-php](https://github.com/se7enxweb/setup-php) - GitHub action to set up PHP with extensions, php.ini configuration, coverage drivers, and various tools.
- [ShellTalk](https://github.com/se7enxweb/ShellTalk) - Simple, deterministic text-to-bash CLI in Swift.
- [slack-archive-bot-dockerized](https://github.com/se7enxweb/slack-archive-bot-dockerized) - Docker container that archive Slack messages and make them searchable, fork from docmariunum1.
- [Stash](https://github.com/se7enxweb/Stash) - The place to keep your cache.
- [SVG-Icon-Font-Generator](https://github.com/se7enxweb/SVG-Icon-Font-Generator) - Creates a SVG font from a set of SVG files and vice versa. The glyph mapping is based on the file names – that makes updating and ...
- [Sylius-Standard](https://github.com/se7enxweb/Sylius-Standard) - Open Source eCommerce Application on top of Symfony.
- [SyliusRedsysPlugin](https://github.com/se7enxweb/SyliusRedsysPlugin) - Use Redsys Payment Gateway from Sylius.
- [symfony](https://github.com/se7enxweb/symfony) - The 7x Symfony PHP framework. This fork branches 3.x and 5.x are uniquely maintained and upgraded to PHP 8.5+ For General Use.
- [symfony-cache](https://github.com/se7enxweb/symfony-cache) - Provides extended PSR-6, PSR-16 (and tags) implementations.
- [symfony-error-handler](https://github.com/se7enxweb/symfony-error-handler) - 7x Symfony composer package which provides tools to manage errors and ease debugging PHP code;.
- [symfony-mime](https://github.com/se7enxweb/symfony-mime) - Allows manipulating MIME messages.
- [Symfony-Upgrade-Fixer](https://github.com/se7enxweb/Symfony-Upgrade-Fixer) - Analyzes your Symfony project and tries to make it compatible with the new version of Symfony framework.
- [syncular](https://github.com/se7enxweb/syncular) - Offline-first SQL sync with TypeScript and Rust cores.
- [Template](https://github.com/se7enxweb/Template) - Repository of the Template project.
- [TemplateTranslationTiein](https://github.com/se7enxweb/TemplateTranslationTiein) - Repository of the TemplateTranslationTiein project.
- [terminal-code](https://github.com/se7enxweb/terminal-code) - VS Code in the terminal.
- [Translation](https://github.com/se7enxweb/Translation) - Repository of the Translation project.
- [TranslationCacheTiein](https://github.com/se7enxweb/TranslationCacheTiein) - Repository of the TranslationCacheTiein project.
- [Tree](https://github.com/se7enxweb/Tree) - Repository of the Tree project.
- [TreeDatabaseTiein](https://github.com/se7enxweb/TreeDatabaseTiein) - Repository of the TreeDatabaseTiein project.
- [TreePersistentObjectTiein](https://github.com/se7enxweb/TreePersistentObjectTiein) - Repository of the TreePersistentObjectTiein project.
- [Twig](https://github.com/se7enxweb/Twig) - 7x Twig, the flexible, fast, and secure template language for PHP. V2.x Compatible With PHP 8.x.
- [twig-truncate-extension](https://github.com/se7enxweb/twig-truncate-extension) - Twig Extension to truncate nested HTML, safely!
- [UnitTest](https://github.com/se7enxweb/UnitTest) - Repository of the UnitTest project.
- [Url](https://github.com/se7enxweb/Url) - Repository of the Url project.
- [UserInput](https://github.com/se7enxweb/UserInput) - Repository of the UserInput project.
- [vectorcraft](https://github.com/se7enxweb/vectorcraft) - An open-source, clean-room reimplementation of Adobe Illustrator, built in pure Rust.
- [webamp](https://github.com/se7enxweb/webamp) - Winamp 2 reimplemented for the browser.
- [websummercamp2022](https://github.com/se7enxweb/websummercamp2022) - A temporary repository containing material for participants of the workshop Asynchronous Applications with Symfony at Web Summer ...
- [WHMCS-Hook-Sitejet-Deactivate](https://github.com/se7enxweb/WHMCS-Hook-Sitejet-Deactivate) - Single hook file to deactivate Sitejet throughout WHMCS client and admin area.
- [winamp](https://github.com/se7enxweb/winamp) - Iconic media player Winamp!
- [wkhtmltopdf](https://github.com/se7enxweb/wkhtmltopdf) - Convert HTML to PDF using Webkit (QtWebKit).
- [WorkflowDatabaseTiein](https://github.com/se7enxweb/WorkflowDatabaseTiein) - Repository of the WorkflowDatabaseTiein project.
- [WorkflowEventLogTiein](https://github.com/se7enxweb/WorkflowEventLogTiein) - Repository of the WorkflowEventLogTiein project.
- [WorkflowSignalSlotTiein](https://github.com/se7enxweb/WorkflowSignalSlotTiein) - Repository of the WorkflowSignalSlotTiein project.
- [xrowecommerce](https://github.com/se7enxweb/xrowecommerce) - Repository of the xrowecommerce project.
- [xrowmultibinary](https://github.com/se7enxweb/xrowmultibinary) - Xrow multi binary data type.
- [zcomplete](https://github.com/se7enxweb/zcomplete) - Mistype a command and zcomplete runs the one you meant, worked out from the commands you usually run. zsh, bash and fish.
- [zeta-components-coding-standard](https://github.com/se7enxweb/zeta-components-coding-standard) - The ez/Zeta Components Coding Standard has always been a bit of a snowflake, this standard tries to automate as much of this as ...
- [zetacomponents.github.com](https://github.com/se7enxweb/zetacomponents.github.com) - Website.

## Whole list

The [whole list](WHOLE_LIST.md) shows every public repository of every 7x GitHub account (se7enxweb, ezpublishlegacyprojects, ezpublishlegacy, brookinsconsulting, ezecosystem and the Exponential organizations) as one outline per account, grouped by category and sorted by name, without pagination.

## Contributing

Contributions are welcome. Read the [contribution guidelines](contributing.md) first.

---

Copyright (C) 1998 - 2026 Exponential Foundation and 7x; All rights reserved. Permission is granted to copy, distribute and/or modify this document under the terms of the GNU Free Documentation License, Version 1.3 or any later version published by the Free Software Foundation; with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts. A copy of the license is included in the file [LICENSE](LICENSE).
