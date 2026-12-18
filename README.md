# Family Secret Santa

A static, mobile-friendly Secret Santa app for 10 people. No backend or database required.

## Deploy with GitHub Pages

1. Create a new **public** GitHub repository, for example `family-secret-santa`.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/(root)`, then click **Save**.
6. Wait for GitHub Pages to publish. Your site URL will look like:
   `https://YOUR-USERNAME.github.io/family-secret-santa/`

## How to use

1. Open the published website.
2. Enter exactly 10 unique names, one per line.
3. Click **Generate private links**.
4. Copy each person's link and send it privately to that person.
5. Each person opens their own link to see whom they should buy a gift for.

## Privacy note

This is a frontend-only app. Each private link contains that person's giver/recipient pair encoded in the URL fragment. The fragment is not sent to GitHub's web server, but anyone who obtains a person's link can see that assignment. Do not share the complete list of links in a group chat. Generate a fresh draw if links are exposed.

The draw is generated in the browser and is not stored on a server. Keep a copy of the generated links until everyone has opened theirs.
