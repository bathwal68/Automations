# LabourNet Housing - Hosting and Real-time Setup

This is a static single-page app (index.html + assets). You can host it free and add real-time collaboration so everyone sees updates instantly.

## Easiest: GitHub Pages (auto)
1. Create a GitHub repository and push this folder (root contains index.html).
2. Ensure the included workflow `.github/workflows/pages.yml` exists in the repo.
3. Push to `main` (or `master`). The workflow will publish automatically to GitHub Pages.
4. In the repo Settings → Pages, ensure Source = GitHub Actions. Copy the public URL and share it.

No build step needed.

## Real-time sync (no code edits)
You can paste the Firebase config in the app itself, under Settings → Cloud Sync.
- Open your deployed site
- Click Settings → Cloud Sync
- Paste JSON like:

```
{
  "firebase": {
    "apiKey": "...",
    "authDomain": "<project>.firebaseapp.com",
    "projectId": "<project>",
    "appId": "..."
  },
  "firestore": {
    "collection": "ln_housing",
    "doc": "prod"
  }
}
```

- Click Connect Cloud

The app will sign in anonymously, subscribe to `ln_housing/prod`, and sync changes in real time. This config is saved in your browser and used on reload. If you want it baked into the site, create `assets/config.json` with the same JSON.

### Firebase quick setup
- Console → Add Project
- Authentication → Sign-in method → Enable Anonymous
- Firestore Database → Create (test mode for trials)
- Project Settings → Add app → Web → copy config
- Firestore rules (basic trial):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /ln_housing/{docId} {
      allow read, write: if request.auth != null;
    }
  }
}
```

For production, tighten rules and switch to an identity provider (Google/Microsoft) as needed.

## Other free hosts
- Netlify: drag-and-drop the folder; publish dir is "/".
- Vercel/Cloudflare Pages: as a static site.

## Notes
- Offline-first: Service Worker caches app shell. LocalStorage mirrors data; remote merges keep everyone aligned when cloud is connected.
- Conflicts: last-writer-wins at document level. For heavy concurrency, consider per-request docs.
- Privacy: Don’t commit `assets/config.json` to a public repo if it includes sensitive metadata. The Firebase web apiKey is not secret, but rules should protect data.
