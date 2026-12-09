STILLY PRODUCTION TRACKING – OFFLINE DEVICE APP
================================================

What's in this folder
  index.html             the app
  manifest.webmanifest   lets phones/tablets install it with its own icon
  sw.js                  keeps the app available with no signal
  icons/                 home-screen icons

A. GOOGLE APPS SCRIPT (once)
  1. Replace Code.gs with the new Code.gs.txt and click Save.
  2. In the function menu pick  createDeviceCode  and click Run.
     Open the Execution log and copy the 10-character setup code.
  3. Deploy > Manage deployments > pencil (Edit):
       Who has access: Anyone
       Version: New version  > Deploy
     (Use Edit, not New deployment, so the link stays the same.)

B. PUT THE APP ONLINE (free, GitHub Pages, once)
  1. Create a free account at github.com.
  2. New repository > name it  stilly-production  > Public > Create.
  3. Click "uploading an existing file". Drag in index.html,
     manifest.webmanifest, sw.js AND the icons folder. Commit changes.
  4. Settings > Pages > Source: Deploy from a branch > Branch: main, / (root) > Save.
  5. After about a minute your app is at:
       https://YOUR-GITHUB-NAME.github.io/stilly-production/
  The page holds no production data and no setup code. Entries go
  straight from each device to your Google Sheet.

C. EACH PHONE OR TABLET (once, with Wi-Fi or data)
  1. Open the app link.
     iPhone/iPad: Safari > Share > Add to Home Screen.
     Android: Chrome > menu > Install app (or Add to Home screen).
  2. Open the app FROM THE NEW ICON and enter the setup code > Connect.
     (On iPhone the home-screen app is separate from Safari, so connect
      from the icon.)
  3. Done. From now on it opens and saves entries with no signal.

How offline works
  - Every entry is saved on the device first, then uploaded.
  - The bar under the date shows the status:
      green  "All entries uploaded"
      amber  "Offline · 3 entries saved on this device"  (uploads by itself)
      red    "1 entry not saved"  (tap it: the sheet refused it, e.g. the
             run was already finished on another device)
  - Entries keep the date and time they were made, not the upload time.
  - A run started offline shows "Not uploaded yet" and can still be
    finished on the same device. Other devices see it after it uploads.
  - Don't delete the app or clear browser data while entries are waiting.

Later changes
  - New setup code: run createDeviceCode again. Devices with the old
    code will ask for the new one.
  - Updated app files: upload the new index.html to GitHub, and in sw.js
    change VERSION (e.g. stilly-pt-v1 to stilly-pt-v2) so devices update.
