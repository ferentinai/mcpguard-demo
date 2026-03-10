# PR: Fix null pointer exception in UserService

## Changes

- Added null check before accessing `user.getEmail()` in `UserService.java:142`
- Added unit test for the null case
- Updated error handling to return 400 instead of 500

## Testing

- [x] Unit tests pass
- [x] Integration tests pass
- [x] Manual testing done locally

## Performance

Before fix: avg 12ms per request
After fix: avg 11ms per request (negligible impact)

## Related Issues

Fixes #42
