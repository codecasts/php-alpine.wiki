# Release Cycle.

This document describes how both `Alpine` and `PHP` versions will be supported on this project.

## 1 - Release rules.


### 1.1 - Alpine Support.
2 `Alpine` stable versions will be supported on this project.

Using Debian's naming of releases, we can say that Alpine versions supported will be `stable` and `oldstable`.

Examples:
- When Alpine `v3.8` gets available, this project will support Alpine `v3.7` and `v3.8`, dropping support for Alpine `v3.6` immediately.

> Dropping support, does not mean we will remove the already available builds, it just means it will stop receiving bug fixes and updates.

### 1.2 - PHP Versions.
Following the same rule as Alpine, PHP will have also 2 stable minor versions supported.

The versions supported on each Alpine version will be determined by the current stable PHP version available when a given stable release of Alpine gets released.

If for some reason, a new version of PHP gets available before a new version of Alpine, this new version will be supported on the current stable version of Alpine, but not on the (oldstable).

----

## Examples
The following examples are **`fictional`** only to explain how the release cycle rules would work in case of release events.

### Alpine 3.7 was released
Since the current stable version of PHP is 7.2 _(they got released on the same day in this particular occasion)_