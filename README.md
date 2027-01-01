# Narrow Path Doctrine Study Bible

Official GitHub Pages website for the Narrow Path Doctrine Study Bible, developed by Narrow Path Doctrine Ministries.

This is an independent repository, separate from VerseMosaic, Unbroken Word, Waymark Launcher, and Android App Testers.

## Website

- Homepage and downloads: https://narrowpathdoctrine.github.io/study-bible/
- Privacy Policy: https://narrowpathdoctrine.github.io/study-bible/privacy.html
- Support: https://narrowpathdoctrine.github.io/study-bible/support.html

The Android download points to the Google Play listing for package `com.narrowpathdoctrine.studybible`. The EPUB edition is marked coming soon until the complete publication has been validated and released.

## Files

- `index.html`: homepage and download hub.
- `downloads.css`: homepage-specific responsive styling.
- `assets/`: actual Study Bible app icon and a rendered preview from the John EPUB pilot.
- `privacy.html`: Android app Privacy Policy for Google Play.
- `support.html`: support and contact information.
- `style.css`: shared website styling.
- `.nojekyll`: static deployment.

All website files are in the repository root and its assets directory.

## Publishing the EPUB

Once the complete Study Bible EPUB is ready, upload the validated file to a published GitHub Release as `Narrow_Path_Doctrine_Study_Bible.epub`. Keep the exact asset name for each new release.

Replace the coming-soon status in `index.html` with a download button pointing to:

https://github.com/NarrowPathDoctrine/study-bible/releases/latest/download/Narrow_Path_Doctrine_Study_Bible.epub

Only enable the button after confirming that the file downloads successfully. Update the edition date and coverage statistics if they have changed.

## GitHub Pages

In Settings → Pages, deploy from the `main` branch, folder `/ (root)`. The privacy policy should be reviewed against any material changes to Android data handling, permissions, dependencies, and Google Play Data safety declarations.
