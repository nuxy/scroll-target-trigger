# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2023-10-06

- Replaced/removed deprecated dependencies
- Accurately trigger "target" callback

## [0.1.1] 2023-10-31

- Upgraded outdated NPM packages (devDependencies)

# [0.1.2] 2024-04-01

NPM security update ([CVE-2023-42282](https://github.com/advisories/GHSA-78xj-cgh5-2h22))

- Replaced Travis-CI with Github workflow

## [0.1.3] 2024-08-04
  
- NPM security updates ([ws override](https://github.com/advisories/GHSA-3h5v-q93c-6h6q))

## [0.1.4] 2026-05-03

- Override serialize-javascript (see mochajs/mocha#5781)
- Upgraded Babel to latest release
- Upgraded Webdriver.IO to latest (9.27.1)
- Replaced ESLint deprecated release

## [0.1.5] 2026-07-13

- Dropped support for Node.js v21.x
- Upgraded outdated NPM packages
- NPM security updates

## [0.1.6] 2026-12-07

- Replaced scrollTo with animated equiv.
- Upgraded outdated NPM packages
- NPM security updates

## [0.2.0] 2026-12-25

- Upgraded ESLint to v10 major release
- Upgraded Babel to v8 major release
- Removed @babel/core (bundled with CLI)
- Removed unused preset/configuration
