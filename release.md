```
pnpm changeset version
gcam 'chore: release'
pnpm changeset tag
ggpush --follow-tags

# ci will publish to npm
# pnpm publish -r --access public
```