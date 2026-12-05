# Contributing to Journal Lens

Thank you for helping improve this open-access Claude plugin!

## Development Workflow
1. Fork the repository and create a feature branch.
2. Edit files inside `plugins/journal-lens/`.
3. Validate manifests, frontmatter, and structure before committing:
   ```bash
   python scripts/validate_plugin.py
   ```
4. Test locally with Claude Code:
   ```bash
   claude --plugin-dir ./plugins/journal-lens
   ```
5. Optionally build a test archive:
   ```bash
   python scripts/build_release.py
   ```

## Guidelines
- Keep `SKILL.md` focused and place detailed frameworks or templates in `references/`.
- Ensure all filenames and manifest identifiers follow `kebab-case`.
- Avoid adding mandatory third-party runtime dependencies so the plugin continues to work out-of-the-box across Claude.ai, Claude Desktop, and Claude Code.
