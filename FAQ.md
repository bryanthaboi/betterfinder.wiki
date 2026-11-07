# faq

## does this fully replace finder?

no. macos keeps desktop icons, open/save dialogs and finder-only features. [what moves over](Replacing-Finder).

## does it write .DS_Store?

no. betterfinder keeps its own settings/cache.

## can i get finder back?

yes. restore finder as default in settings. undo optional finder tweaks there too.

## can mods read everything?

normal file calls use scoped handles and grants. unrestricted process execution is different: full account authority. [read the permissions guide](Permissions) before enabling one.

## does validate mean safe to enable?

no. inspect all checks. the ordinary cli can exit 0 when its dry run didnt run. the real host still needs preflight + native approval. [troubleshooting](Troubleshooting).

## can an agent publish for me?

only through the actual server's supported tools and explicit native confirmation for external actions. see [mcp](Using-the-MCP-Server).
