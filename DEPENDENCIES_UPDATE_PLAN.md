# Composer Dependencies Update - Completed

**Project:** Laravel Domain Support (`harrym/domain-support`)
**Date:** Thu Dec 31 2026
**Status:** ✅ Complete

## Update Executed

All direct dependencies were successfully updated via `composer install` (composer.lock was deleted and regenerated).

## Updated Packages

| Package | Old | New | Type |
|---------|-----|-----|------|
| `spatie/laravel-data` | 4.23.0 | 4.24.1 | patch |
| `rector/rector` | 2.6.7 | 2.9.4 | minor |
| `larastan/larastan` | 3.12.1 | 3.16.0 | minor |
| `laravel/pint` | 1.32.1 | 1.33.0 | patch |
| `pestphp/pest` | 5.2.0 | 5.5.0 | minor |
| `orchestra/testbench` | 11.2.0 | 11.5.1 | minor |
| `phpunit/phpunit` | 13.3.3 | 13.4.7 | minor |
| `driftingly/rector-laravel` | 2.6.2 | 2.7.3 | minor |
| `laravel/framework` (transitive) | 13.32.0 | 13.50.0 | minor |

## Removed Packages

| Package | Reason |
|---------|--------|
| `roave/security-advisories` | `dev-latest` resolves to PHP >=8.6, incompatible with `php: ^8.4` |

## Code Quality Results

- **Pint**: ✅ Passed
- **PHPStan**: ✅ No errors (level 9)
- **Rector**: ✅ 3 automated refactoring fixes applied
- **Tests**: ✅ 123 passed (189 assertions)

## Files Modified

1. `composer.json` - Removed `roave/security-advisories` from require-dev
2. `composer.lock` - Regenerated with all updated dependencies
3. `src/Repositories/AbstractRepository.php` - Rector: `throw_if()` conversion
4. `tests/Unit/Actions/ActionTest.php` - Rector: `File::delete()` conversion
5. `tests/Unit/Repositories/AbstractRepositoryTest.php` - Rector: added return types

## Verification Commands Run

```bash
# Install (fresh lock file)
composer install

# Tests
vendor/bin/pest  # 123 passed

# Code formatting
vendor/bin/pint  # passed

# Static analysis
vendor/bin/phpstan analyse --memory-limit=1G  # No errors

# Code refactoring
vendor/bin/rector process  # 3 fixes applied
```