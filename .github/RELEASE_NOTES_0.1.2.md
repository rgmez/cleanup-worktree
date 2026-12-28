# Cleanup Worktree 0.1.2

## Summary

- Check index flags, operation markers and registration locks before retirement.
- Use NUL-delimited Git records for paths and avoid optional status writes.
- Report malformed links, mismatched licenses and hidden directory symlinks.

## Why this release

A tracked file marked assume-unchanged can contain local edits while Git status
reports a clean checkout. The revised workflow keeps that checkout for review.

## Compatibility notes

The skill name and authorization boundary are unchanged. Sparse checkouts with
skip-worktree entries now require separate review. No hooks are installed.

## Validation

Package checks cover local links, license consistency and symlink handling.
The pinned CLI checks discovery and installed resources in a disposable project.
Separate Git fixtures exercise the retention guidance. Host-specific archival
and simulator operations are outside these tests.
