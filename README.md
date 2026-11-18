# Dinamina

[![Build][badge-build]][link-build]
[![License: OFL 1.1][badge-license]][link-license]
[![Repository: private][badge-repo]][link-repo]

[badge-build]: https://img.shields.io/badge/build-GitHub%20Actions-blue?logo=githubactions&logoColor=white
[badge-license]: https://img.shields.io/badge/license-OFL--1.1-green
[badge-repo]: https://img.shields.io/badge/repo-private-lightgrey
[link-build]: https://github.com/mooniak/dinamina-font/actions
[link-license]: OFL.txt
[link-repo]: https://github.com/mooniak/dinamina-font

Dinamina is a Sinhala typeface by Pushpananda Ekanayake, from the FontMaster legacy collection, converted to Unicode and revived by [Mooniak](https://mooniak.com/). It is built as a variable font with a weight axis (Light to Bold) and is published as a free font under the SIL Open Font License.

![Dinamina specimen](documentation/image1.png)
![Dinamina character set](documentation/image2.png)

## Building

Fonts are built automatically by GitHub Actions - take a look in the "Actions" tab for the latest build.

If you want to build fonts manually on your own computer:

- `make build` will produce font files.
- `make test` will run [FontBakery](https://github.com/googlefonts/fontbakery)'s quality assurance tests.
- `make proof` will generate HTML proof files.

The proof files and QA tests are also available from the GitHub Actions run for each build.

## License

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is available with a FAQ at https://openfontlicense.org

## Repository Layout

This font repository structure is inspired by [Unified Font Repository v0.3](https://github.com/unified-font-repository/Unified-Font-Repository), modified for the Google Fonts workflow.
