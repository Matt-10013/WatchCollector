# Watches: setup

First working slice, built 5 Dec 2026. Until step 6 is done the app runs in demo mode and saves nothing.
Firebase and GitHub screen labels change over time, so a label below may differ slightly from what you see.

## Firebase (about 15 minutes)

1. Go to console.firebase.google.com and add a new project. Any name works, for example "watches".
2. Upgrade the project to the Blaze plan. Firebase requires Blaze for image storage. Free usage still applies. Set a budget alert while you are there.
3. Build > Authentication > Sign-in method: turn on Google.
4. Build > Firestore Database: create the database in production mode. Open the Rules tab, replace the contents with `firestore.rules` from this folder, and publish.
5. Build > Storage: get started. Open the Rules tab, replace the contents with `storage.rules` from this folder, and publish.
6. Project settings > Your apps: add a Web app. Copy the six values it shows into `firebase-config.js`. Put your Google account email in `ALLOWED_EMAIL`.

## GitHub Pages

7. Create a new repository under matt-10013, for example `watches`. Pages on a private repository needs a paid GitHub plan. A public repository works on the free plan, and the data stays private because the rules in steps 4 and 5 only admit your signed-in account.
8. Upload every file in this folder through the GitHub web page. `SETUP.md` and the two `.rules` files can stay out.
9. Settings > Pages: deploy from the main branch, root folder.
10. Back in Firebase, Authentication > Settings > Authorized domains: add `matt-10013.github.io`.

## First test (this is the image-saving proof)

11. Open `https://matt-10013.github.io/watches/` on your phone and sign in.
12. Tap + Add, give the watch a name and a collection, choose one photo, and save.
13. The photo appears on the watch page: image saving works. Close the app, reopen it, and check the photo is still there.
14. A red message appears instead: it carries the provider's own error code. Send that text to Claude.
15. In Safari, Share > Add to Home Screen.

## What this slice does

- Google sign-in, limited to one account
- Wall of covers with collection filters and search
- New watch with name, maker, collections and a Roam page link
- Photos from the phone library or camera, and drop or paste on a Mac
- Each photo is stored three ways: the untouched original, a 1600 px copy for viewing, a 480 px copy for the grid
- Watch page with large image, numbered thumbnails and Open in Roam
- Full-screen viewer with swipe, set as cover, open original, delete
- Edit and delete a watch

## Not built yet

- Saving an image from a web address, and the iPhone share sheet Shortcut
- Inbox for unfiled images
- Role, part and style tags on images, captions, manual ordering
- Merge two watches, export everything
