# Working on Anyblob Light

- Keep edits inside this repository and preserve existing changes.
- Edit theme/custom.css directly. Keep user settings at the top and the PNG beside the stylesheet. Do not add a compiler, installer, scripts, external assets or Anytype API calls.
- Follow Anytype Desktop's existing layout. Check selectors against the target release source and update the installation guide when setup changes.
- Test changes in isolated dark mode fixtures. Check selections, keyboard focus, hover previews, banner loading and board spacing. Never restart, automate or modify a running Anytype instance without explicit permission.
- Keep the license and BlobUI attribution intact. Exclude local paths, personal data and build output.
- Use fix/, feat/, refactor/ or chore/ branches. Give commits a typed subject and a description. Run git diff --check before handoff.
