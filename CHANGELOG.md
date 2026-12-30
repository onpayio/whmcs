# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
- Added SECURITY.md
- Use trimmed valued for SCA
- Introduce hook that enforces address lengths on `address1` and `address2` fields to 50 characters both client-side and server-side in WHMCS
- Set the website when generating the payment window since this is required for Apple Pay.
- Fix automatic capture failing when WHMCS passes the invoice number as an integer
- Round amounts when converting to minor units, so e.g. 19.99 is no longer charged as 19.98

## [1.3.0] - 2023-01-30
- Add support for defining settings for multiple currencies (e.g. change `gatewayID`, `windowSecret`, `windowDesign` and `apiKey`)
- Fix a deprecations with variables and handle postal codes containing spaces

## [1.2.0] - 2021-03-10
- Removed dependencies from repo, and instead added buildscript to create a zip file with installed dependencies.
- Updated changelog with changelog standard.

## [1.1.0] - 2021-03-10
- Add refund functionality
- Add translations for buttons

## [1.0.0] - 2021-02-15
- Initial release
