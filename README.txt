SOURAV JEWELLERS - INSTALLABLE APP (GitHub Pages)

1. On GitHub, create a new repository (for example "sourav-jewellers"). Public or private both work,
   but free GitHub Pages needs a public repository.
2. Upload ALL files in this folder to the repository root:
   index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png
3. Repository > Settings > Pages > Build and deployment > Source: "Deploy from a branch",
   Branch: main, Folder: / (root). Save.
4. After a minute the app is at https://<your-username>.github.io/sourav-jewellers/
5. Open that address in Chrome or Edge on the computer. Click the install icon in the
   address bar (or menu > Install Sourav...). It then opens in its own window and works offline.

IMPORTANT
- Data is stored in the browser for that web address. Use Data Backup > Download backup (JSON)
  regularly, and before clearing browser data or switching computers.
- After any update to index.html, change CACHE in sw.js (e.g. "sourav-v2" to "sourav-v3")
  so installed copies load the new version.
