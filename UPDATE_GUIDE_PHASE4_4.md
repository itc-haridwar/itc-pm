# ITC Haridwar · Utilities Command Centre — full bundle (Phase 4.4b)

This zip holds the whole site: every module, the portal, and Boiler v2.3 (3D DSG plant with liquid-glass design).

**Do NOT upload firebase-config.js.** It is not in this zip. Keep the copy that is already on GitHub.

## 4.4b — the missing "Update" button
**Why you saw no button:** `boiler.html` is on GitHub, so the Boiler tab opened that GitHub page directly. The **⟳ Update** button only appears when a tab is opened through the portal viewer, and that happens only for files loaded into Firebase.

**Fix:** for admins, every tab inside a main tab (Utility Academy → Boiler, and any tab you add) now has a **⟳ Update** button on its tile, next to "Open". A tab with nothing loaded yet shows **⤒ Upload** instead. One tap opens the file picker for that tab.

### Steps (do once)
1. Upload `index.html` and `view.html` from `1_upload_to_github/` to the GitHub repo root, replacing the old ones.
2. Open the site, sign in as admin and go to **Utility Academy**. The Boiler tile now shows **⟳ Update**.
3. Tap **⟳ Update**, pick `boiler.html` from `2_upload_in_Boiler_tab/`, then tap **Load**.
4. Done. Boiler now opens from Firebase, behind the sign-in, with **⌂ All modules** and **⟳ Update** also in its page header.
5. *(Recommended)* Delete `boiler.html` from GitHub. The Firebase copy always opens first now, and the GitHub copy can be opened by anyone with the link.

*Quick path before step 1:* while signed in as admin, open `…/view.html?t=boiler` in the browser, tap **Load HTML file** and pick `boiler.html`.

Non-admins and signed-out visitors do not see the button. Typing `&load=1` in the address does nothing for them.

## What is in the zip
| Folder / file | What it is | Changed? |
|---|---|---|
| `1_upload_to_github/index.html` | Portal home — Utilities Command Centre | **Yes (4.4b):** admin ⟳ Update / ⤒ Upload on tab tiles |
| `1_upload_to_github/view.html` | Common viewer for uploaded modules (EHS, Boiler, …) | **Yes (4.4b):** opens the loader directly from ⟳ Update |
| `1_upload_to_github/pm-login.html` | Sign-in page for the PM module | No |
| `1_upload_to_github/app.html` | COT PM Module | No |
| `1_upload_to_github/motor-pm.html` | Motor PM | No |
| `1_upload_to_github/panel-pm.html` | Panel PM | No |
| `1_upload_to_github/asset-integrity.html` | Asset Integrity & Statutory Compliance | No |
| `1_upload_to_github/complaint.html` | Complaints | No |
| `1_upload_to_github/passport.html` | Factory Passport | No |
| `1_upload_to_github/ehs.html` | Small redirect to `view.html?t=ehs` (EHS content stays in Firebase) | No |
| `1_upload_to_github/itc-module.js` | Shared sign-in and Firebase plumbing | No |
| `2_upload_in_Boiler_tab/boiler.html` | Boiler · 3D DSG Live Boiler + Efficiency Console v2.3 | Same as 4.4 |

## Boiler v2.3 (from 4.4)
- **3D plant behind the whole console.** A holographic model of the DSG plant. Each tab has its own camera: when you change tab, the camera flies to that tab's part of the plant, the old page tilts back and dissolves, and the new cards swing up out of depth.
- **3D window at the top of every tab.**
- **Liquid-glass tabs and pills.** On a computer, the header, left rail and cards are real frosted glass.
- **Bolder headings.**
- **Calculations unchanged.** All 68 results and 18 verdicts are identical to the original console. Yellow #FFF7DA inputs are kept.

## Tests
| Suite | Result |
|---|---|
| 4.4b Update button: admin vs others, GitHub-served vs Firebase tab, loader opens straight away, upload, tile still opens normally, keyboard, phone | 13 / 13 |
| 4.3 home-page suite, re-run on the 4.4b files | 45 / 45 |
| 4.2 viewer and modules suite, re-run on the 4.4b files | 61 / 61 |
| Boiler v2.3 suite | 47 / 47 |
