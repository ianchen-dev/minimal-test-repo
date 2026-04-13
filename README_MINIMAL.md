# Minimal Test Repository

This is a minimal version of the repository created for debugging "Indexing Failed" issues.

## What's Included

- Core source code (`src/`)
- Essential configuration files (pyproject.toml, .gitignore)
- Documentation (README.md, CLAUDE.md)

## What's Excluded

- Tests (`test/`)
- Evaluation scripts (`evaluation/`)
- Documentation (`docs/`)
- Build artifacts and caches

## Purpose

This minimal repository helps identify whether indexing failures are caused by:

1. **Repository content issues** (large files, binary files, submodules)
2. **Platform or permission issues** (OAuth tokens, rate limits)
3. **File-specific issues** (problematic file types or sizes)

## Next Steps

1. Push this minimal repo to GitHub
2. Try indexing it with your tool (DeepWiki, etc.)
3. Compare results with the full repository

If the minimal repo indexes successfully:
- The issue is likely with the excluded content
- Try adding back directories one at a time

If the minimal repo also fails:
- The issue is likely platform/permission related
- Check your OAuth tokens and repository access settings
