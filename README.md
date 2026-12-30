# WP Content Publisher Pro

A browser-based tool for preparing WordPress posts and uploading article images as media, then saving the post as a **draft** through the WordPress REST API.

> This project is independently developed. It is not affiliated with or endorsed by WordPress or Automattic.

## What it does

The current standalone HTML application includes:

- WordPress site profiles and connection testing.
- Article input with Markdown/HTML parsing and content preview.
- Image matching against article headings.
- Optional featured, introduction, extra-section, and listicle images.
- Pinterest hidden-pin images and bulk Pinterest metadata matching.
- Image compression controls and embedded metadata cleanup.
- Optional text/logo overlay processing for listicle images.
- WordPress media uploads with progress reporting and resume support.
- Creation of a WordPress post with status set to **draft**.

The tool does not publish posts automatically. Review and publish drafts from your WordPress dashboard.

## Requirements

- A self-hosted WordPress site with the WordPress REST API available.
- A WordPress user account that can create posts and upload media.
- A WordPress Application Password for that user.
- A modern browser such as Chrome or Edge.

## Run the application

1. Download the HTML file from this repository.
2. Open it in Chrome or Edge.
3. Add your WordPress site URL and WordPress username.
4. Generate an Application Password in WordPress under **Users → Profile → Application Passwords**.
5. Enter the Application Password in the tool and test the connection.
6. Add your article and images, review the preview and image matches, then choose **Upload images and save draft**.
7. Open the resulting draft in WordPress and review it before publishing.

No build step or server-side installation is required for the standalone HTML version.

## Security and privacy notes

- The application uses the WordPress REST API from the browser.
- Site profile details (such as the site name, URL, and username) are stored in browser local storage. WordPress Application Passwords are kept in page memory only and are not written to local storage. You must re-enter each password after reloading the page.
- On first launch after this security update, any Application Passwords saved by older versions are removed from browser storage. Re-enter them in the site settings before connecting.
- Use this tool only on a trusted, private device. Do not share your Application Password, browser storage, or screenshots containing credentials.
- Use a dedicated WordPress account with only the permissions needed for media uploads and draft creation.
- Use HTTPS for your WordPress site.
- Do not share your Application Password, browser storage, or screenshots containing credentials.
- Revoke an Application Password from your WordPress profile when it is no longer needed.
- Image metadata cleanup and image compression options are performed in the browser before upload.

## Limitations

- This is a standalone browser application, not a WordPress plugin.
- Browser compatibility, WordPress REST API permissions, hosting configuration, and cross-origin (CORS) settings can affect connectivity.
- The tool saves posts as drafts. Always inspect the draft and uploaded media in WordPress before publishing.
- The repository currently distributes the application as a single HTML file.

## Project structure

```
.
├── README.md
└── WP Content Publisher Pro (3).html
```

## Reporting issues

Please open a GitHub issue and include:
- Browser and operating system.
- WordPress version, if known.
- Steps to reproduce the problem.
- The exact error message, with passwords, tokens, and private site details removed.

## License

No open-source license has been added yet. Until a license is selected and added, normal copyright applies and reuse, modification, and redistribution are not automatically granted. If you are the copyright holder and choose to release this project under the MIT License, add a `LICENSE` file containing the official MIT license text and your chosen copyright notice.

## Author

Created and maintained by [balamurugan309](https://github.com/balamurugan309).
