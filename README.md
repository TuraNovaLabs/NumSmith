# NumSmith website

Dependency-free GitHub Pages site for NumSmith by TuraNovaLabs.

## Publish

1. Commit the `website/` directory to GitHub.
2. In repository settings, enable GitHub Pages from the branch/folder that serves these files. If the repository root is published, move or copy these files to that publishing root.
3. Confirm that `index.html`, `privacy.html`, `terms.html`, and `delete-account.html` are public over HTTPS.
4. Put the resulting URLs in `src/config/legalLinks.ts`.
5. Use the same Privacy Policy and Account Deletion URLs in Google Play Console.

All navigation and asset paths are relative, so project sites such as `https://example.github.io/repository/` work without a custom domain.
