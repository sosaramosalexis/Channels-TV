# Channels TV — Website

A responsive, static product website for Channels TV. This repository hosts the public landing page and documentation only.

**The Channels TV application is a separate Python server** that runs on a PC or server on the customer's local network. GitHub Pages does not host the TV server, uploaded media, admin panel, or customer data.

## Live website

After GitHub Pages is enabled, the site will be available at:

https://sosaramosalexis.github.io/Channels-TV/

## Deploy with GitHub Pages

This repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`.

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. The workflow deploys the static site after changes are pushed to `main`.
4. Check the **Actions** tab for the deployment status.

No build tools, package manager, or backend are required.

## Project structure

```
.
├── index.html
├── assets/
│   ├── css/style.css
│   └── js/main.js
├── .github/workflows/pages.yml
└── README.md
```

## Customize before launch

- Replace `YOUR-EMAIL@example.com` in the quote button's mailto link in `index.html`.
- Replace the illustrative interface previews with real product screenshots when available.
- Add final licensing, download, and support links when those details are ready.
- Review product capability descriptions against the released Channels TV server before publishing claims as final.

## Product overview

Channels TV is designed as a self-hosted local-network channel display system:
- A channel guide at the server's root URL.
- Direct channel pages such as `/c/menu` and `/c/lobby`.
- A protected web admin for channels, video uploads, playlists, connected screens and settings.
- Local playback without a cloud service requirement.

Recommended video format: MP4 with H.264 video and AAC audio. Smart TV browsers may block autoplay with sound; the Play control is the fallback.

## License

Add the product's chosen software and website license before public distribution.
