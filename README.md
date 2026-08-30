# Fantasy Draft Assistant Website

This folder contains a simple static website suitable for publishing with GitHub Pages.

## Publish with GitHub Pages

1. Create a free GitHub account if you do not already have one.
2. Create a new **public** repository named `fantasy-draft-assistant`.
3. Upload `index.html` to the repository.
4. Open the repository's **Settings**.
5. Select **Pages**.
6. Under **Build and deployment**, choose:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ (root)`
7. Save.
8. GitHub will provide a public URL similar to:
   `https://YOUR-USERNAME.github.io/fantasy-draft-assistant/`

Use that public URL in the Yahoo Fantasy Sports API access application.

## Security

Do not upload:
- Yahoo Client Secret
- Claude/Anthropic API key
- `.env` files
- OAuth tokens

Those belong only in your private application environment.
