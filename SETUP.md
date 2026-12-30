# Setup Guide — GitHub Profile README

Follow these simple steps to publish and customize your GitHub profile README.

---

## Step 1 — Create Your Profile Repository

GitHub only displays a README on your profile page when the repository has the **exact same name as your GitHub username**.

Example:

```text
Username:   exampledeveloper
Repository: exampledeveloper
```

1. Go to [github.com/new](https://github.com/new).
2. Set **Repository name** to your exact GitHub username.
3. Choose **Public**.
4. Click **Create repository**.

---

## Step 2 — Upload Files

Upload all files keeping the exact folder structure:

```text
YOUR_GITHUB_USERNAME/
├── README.md
├── SETUP.md
├── assets/
│   ├── header.svg
│   ├── header-static.svg
│   ├── footer.svg
│   └── icons/
│       ├── css3.svg
│       ├── docker.svg
│       ├── express.svg
│       ├── git.svg
│       ├── github.svg
│       ├── html5.svg
│       ├── java.svg
│       ├── javascript.svg
│       ├── mongodb.svg
│       ├── mysql.svg
│       ├── nodejs.svg
│       ├── react.svg
│       ├── spring.svg
│       └── vscode.svg
└── .github/
    └── workflows/
        └── snake.yml
```

You can push using Git:

```bash
git init
git add .
git commit -m "feat: add custom GitHub profile README"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/YOUR_GITHUB_USERNAME.git
git push -u origin main
```

---

## Step 3 — Configure Personal Details

Open `README.md` and replace every placeholder with your real details:

| Placeholder | Replace With |
| --- | --- |
| `YOUR_GITHUB_USERNAME` | Your GitHub username (exact casing) |
| `YOUR_LEETCODE_USERNAME` | Your LeetCode username |
| `YOUR_LINKEDIN_URL` | Your full LinkedIn URL (e.g., `https://www.linkedin.com/in/your-handle`) |
| `YOUR_EMAIL` | Your email address |
| `YOUR_RESUMERADAR_REPO` | Actual repository name for ResumeRadar |
| `YOUR_DEADLINEIQ_REPO` | Actual repository name for DeadlineIQ |
| `YOUR_CHITTHI_REPO` | Actual repository name for Chitthi |
| `YOUR_LIVE_DEMO_URL` | Actual live demo URL (or remove the link if there is none) |
| `VERIFY_TECH_STACK` | Verified technologies actually used in each project |
| `VERIFY_STATUS` | Actual status (e.g., `Completed` or `In Progress`) |

Also remove the two small `> <sub>Note: ...</sub>` helper lines in `README.md` once you have verified your details.

> **Banner fallback:** `README.md` uses `./assets/header.svg` (subtle animation). If you ever prefer zero animation, change the path to `./assets/header-static.svg`.

---

## Step 4 — Enable the Contribution Snake Workflow

The workflow file `.github/workflows/snake.yml` uses `Platane/snk/svg-only@v3` with GitHub's built-in `GITHUB_TOKEN` (no personal access token required).

1. Open your profile repository on GitHub.
2. Go to **Settings → Actions → General**.
3. Under **Workflow permissions**, select **Read and write permissions**, then click **Save**.
4. Go to the **Actions** tab.
5. Click **Generate Contribution Snake** in the left sidebar.
6. Click **Run workflow → Run workflow** to run it immediately.
7. Wait for the green checkmark. This creates a new `output` branch containing:
   - `github-snake-dark.svg`
   - `github-snake.svg`
8. In `README.md`, confirm both `YOUR_GITHUB_USERNAME` values inside the `<picture>` URL match your username.

The workflow will now run automatically **every day at 00:00 UTC** and whenever you push to `main`.

---

## Step 5 — Verify Your Profile

Open `https://github.com/YOUR_GITHUB_USERNAME` and check:

- [ ] Header banner and footer SVGs load cleanly.
- [ ] All 14 technology icons are crisp and visible in dark mode.
- [ ] Every link (Portfolio, GitHub, LinkedIn, LeetCode, Email, projects) opens correctly.
- [ ] The LeetCode stats card loads with your real username.
- [ ] The contribution snake animation loads from the `output` branch.
- [ ] Layout looks readable on both desktop and mobile.
- [ ] No placeholder text (`YOUR_...`, `VERIFY_...`) remains.

---

## Step 6 — Update Projects Later

To add, remove, or reorder a project in `README.md`:

1. Locate the `## Featured Projects` section.
2. Copy an existing project block (`### 01 — ...` down to `---`).
3. Update the number (`01`, `02`, `03`, ...), title, one-line summary, 2–3 verified bullet points, actual tech stack, and links.
4. Commit and push to `main` — your profile updates immediately.

---

## External Service Dependencies

| Service | Purpose | Fallback |
| --- | --- | --- |
| [leetcard.jacoblin.cool](https://github.com/JacobLinCool/LeetCode-Stats-Card) | Renders dynamic LeetCode stats card as SVG | Direct link to your LeetCode profile included below the card |
| [Platane/snk](https://github.com/Platane/snk) (`svg-only@v3`) | Generates contribution snake SVG via GitHub Actions | Generated SVGs are committed to your own `output` branch; direct link to GitHub profile included |
| [crazy-max/ghaction-github-pages](https://github.com/crazy-max/ghaction-github-pages) (`v3.1.0`) | Pushes generated snake SVGs to the `output` branch | None needed once deployed |
| [Devicon](https://devicon.dev/) | Source of the 14 technology icons stored locally in `assets/icons/` | Stored locally — zero runtime CDN dependency |
