# GitHub Profile README - setup guide for github.com/LogeshITHub

Files in this folder:

```text
github-profile/
├── README.md          <- copy this to the root of the repo  LogeshITHub/LogeshITHub
├── SETUP.md           <- this guide
└── assets/
    └── banner.png     <- upload to assets/banner.png in that repo
```

The README already has **LogeshITHub** filled in for links, stats cards and profile views, and **logesh24it@gmail.com** for email. LinkedIn / X badges are not included yet - send the handles and they can be added in one edit.

## Why the page looks plain right now

You are looking at the **Repositories** tab (`?tab=repositories`). The profile README appears on the **Overview** tab (`github.com/LogeshITHub`) - and only after this special repo exists:

> **`LogeshITHub/LogeshITHub`** - a **public** repository whose name is exactly your username, containing `README.md` and `assets/banner.png`.

Your 15 existing repos stay as they are; this one extra repo adds the designed profile page on top of them.

## Step-by-step (5 minutes)

### 1. Create the special repo

1. Go to <https://github.com/new>
2. **Repository name:** `LogeshITHub` (GitHub should show the green hint: "You found a secret! `LogeshITHub/LogeshITHub` is a special repository...").
3. Visibility: **Public**.
4. Do **not** tick "Add a README file" (we already have one).
5. Click **Create repository**.

### 2. Upload the files

**Option A - from the GitHub website (no git needed):**

1. In the new repo, click **uploading an existing file**.
2. Drag `github-profile\README.md` into the page → **Commit changes**.
3. Click **Add file → Create new file**, type `assets/banner.png` in the name box (typing `/` creates the folder), then drag `assets\banner.png` into the file box → **Commit changes**.

**Option B - with git (PowerShell):**

```powershell
cd "D:\Logesh\Project\POC\Practice1\github-profile"
git init -b main
git add README.md assets/banner.png SETUP.md
git commit -m "docs: add profile README and banner"
git remote add origin https://github.com/LogeshITHub/LogeshITHub.git
git push -u origin main
```

### 3. Optional extras

- Want LinkedIn / X badges? Send your LinkedIn profile URL and X handle - they will be added next to the GitHub + Email badges.
- Everything else in `README.md` is already filled in (no placeholders left).

### 4. Push AI-Roadmap-Projects so links work

The roadmap table links to `https://github.com/LogeshITHub/AI-Roadmap-Projects/tree/main/...`. Push the roadmap folder to a public repo named **`AI-Roadmap-Projects`** (branch `main`). If you choose a different repo name, tell me and I will update all links.

### 5. Finish the profile

- Open `https://github.com/LogeshITHub` (Overview tab) - the README appears at the top.
- **Pin repositories** (profile → Customize your pins): pin `AI-Roadmap-Projects` and your best projects (e.g. `LogeshITHub-Kodai-Trails`, `CompanyFlow`, `RideShare`).
- **Bio suggestion** (profile → Edit profile): `Learning AI from scratch · Python → ML → DL → LLMs → Agents · Building in public · Trichy`
- Optional: tick **"Include private contributions on my profile"** in profile settings so private work counts in stats.

## Updating later

- Finished a roadmap stage? Update the **Status** column (`🔄` / `✅` / `⬜`) and **Currently Learning** tree in `README.md`.
- Built a new project? Add one row to **Featured Builds**, push the project, and ask the `daily-ai-update` skill for the social posts.
- If a stats card is slow (free public services sometimes hiccup), it usually recovers by itself.

## Checklist

- [ ] Repo `LogeshITHub/LogeshITHub` created (public) with `README.md`
- [ ] `assets/banner.png` uploaded at that exact path
- [ ] Email is correct (`logesh24it@gmail.com`); add LinkedIn / X badges if wanted
- [ ] `AI-Roadmap-Projects` repo pushed (branch `main`, same folder names)
- [ ] Status column + Currently Learning updated to real progress
- [ ] Repos pinned + bio updated
