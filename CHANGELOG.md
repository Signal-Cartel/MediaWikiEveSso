# Changelog

## v0.1.1

### Fixed

- Corrected a fatal navigation error caused by the removal
  of Skin::makeSpecialUrlSubpage() from MediaWiki.
- Updated both EVE SSO login URL references to use
  MediaWiki\Skin\Components\SkinComponentUtils.

### Compatibility

- Tested with MediaWiki 1.47.2 and PHP 8.3.38.
- Verified anonymous navigation, existing-user EVE SSO
  authentication, account association, and logout.
- All nine functional compatibility tests passed.
- Compatibility with earlier MediaWiki versions has not
  been verified.

### Scope

- No authentication architecture changes.
- No dependency or database schema changes.
- Existing EVE SSO behavior preserved within the tested
  scenarios.
