# Nibble App — Jira ↔ GitHub Team Playbook

*A super detailed, copy‑and‑use guide for our team. Read this once, then follow it every time.*

---

## 0) What we’re doing (in one picture)

* **Jira** = plan the work (Epics → Stories/Tasks → Sprints).
* **GitHub** = do the work (Branches → Commits → Pull Requests → Merge).
* **Bridge** = we include the **Jira issue key** (e.g., `NP-12`) in **branch names, commit messages, and PR titles** so everything is traceable.

---

## 1) Prerequisites (one‑time per person)

1. You have accounts for **Jira** and **GitHub**.
2. You have access to:

   * Jira project: **Nibble Project (NP)**
   * GitHub repo: **Maribelhdz04/Nibble-App-** (write access)
3. We’ll primarily use **GitHub Codespaces**. (Optional: local clone for backup.)

---

## 2) Team conventions (memorize this 💡)

**Branches**: `feature/NP-###-short-name`
**Commits**: `NP-###: short message`
**PR titles**: `NP-###: short description`

> Example for Story *“Implement login”* (NP-12):
> Branch → `feature/NP-12-auth-login`
> Commit → `NP-12: add login form UI`
> PR → `NP-12: implement login (UI + Firebase Auth)`

Why? This keeps Jira ↔ GitHub in sync (and easy to read for the professor).

---

## 3) Full cycle example (NP‑12: Authentication → Login)

Follow these exact steps for **any** Story.

### A) In Jira — pick up the work

1. Open the Story **NP-12** in Jira.
2. Click **Assign to me**.
3. Move status to **In Progress**.
4. Read **Description** and **Acceptance Criteria**.
5. Add Labels if missing (e.g., `mvp`).

### B) Create your branch (from `dev`)

In Codespaces (or local terminal):

```bash
# 1) Make sure dev is up to date
git checkout dev
git pull origin dev

# 2) Create your feature branch
git checkout -b feature/NP-12-auth-login
```

### C) Implement the feature (code)

* Make small, focused changes.
* Run/test locally:

  * Flutter analyze: `flutter analyze`
  * Run app (Android emulator or device): `flutter run`
* Commit bite‑sized chunks often.

**Commit example:**

```bash
git add .
git commit -m "NP-12: add email/password login form UI"
```

Make multiple commits as you progress:

```bash
git commit -m "NP-12: wire up FirebaseAuth signInWithEmailAndPassword"
git commit -m "NP-12: handle auth errors + show messages"
```

### D) Push branch & open Pull Request (PR)

```bash
git push -u origin feature/NP-12-auth-login
```

Then on GitHub:

1. Click **Compare & pull request**.
2. **Base branch** = `dev` (not `main`).
3. **PR title** = `NP-12: implement login (UI + Firebase Auth)`.
4. **PR description** — paste this template and fill it:

**PR Template**

```
Jira: NP-12
Summary: Implement email/password login.
Changes:
- Login screen UI
- FirebaseAuth sign-in
- Error handling & validation

How to test:
1) Open app → Login
2) Enter email+password from seeded user
3) Expect navigation to Home on success

Screenshots:
[attach if UI changed]
```

5. **Request a reviewer** (any teammate).
6. If we don’t have the GitHub↔Jira app installed, copy the PR URL and **paste it into Jira issue NP-12** (Web links or a comment).

### E) Code review → changes → re‑push

* Reviewer leaves comments in the PR.
* You fix code and commit again:

```bash
git add .
git commit -m "NP-12: address review comments (null checks, UI tweaks)"
git push
```

* When approved, click **Merge** → choose **Squash and merge** (keeps history clean).
* Delete the branch when prompted.

### F) Finish in Jira

1. Move the Story **to In Review** while PR is open, then **to Done** after merge.
2. Add a short comment: *“Merged PR #42. Verified login works.”*

**Congrats — one complete issue cycle.**

---

## 4) Sprint routine (every week)

**Before sprint start**

* Create/confirm Sprint (1 week) in Jira Backlog.
* Drag planned Stories into the Sprint.

**During sprint**

* Short standup: What I did / Doing / Blocked.
* Move cards across **To Do → In Progress → In Review → Done**.
* Keep PRs small; request reviews early.

**End of sprint**

* Demo completed Stories.
* Retrospective: what went well / improve / action items.
* Merge `dev` → `main` if sprint is stable.

---

## 5) Branching model (our rulebook)

* `main` — **stable**, demo‑ready only.
* `dev` — integration branch for the active sprint.
* `feature/...` — one per Story/Task; always branch off `dev`.
* Never commit directly to `main`.

---

## 6) Resolving conflicts (quick guide)

1. If your PR shows conflicts, update your branch with latest `dev`:

```bash
git checkout dev
git pull origin dev
git checkout feature/NP-12-auth-login
git merge dev
```

2. Fix any conflicts in your editor (look for `<<<<<<<` markers).
3. Re‑test locally, then commit and push:

```bash
git add .
git commit -m "NP-12: resolve merge conflicts with dev"
git push
```

Tip: If you’re unsure, ask a teammate to pair on the conflict.

---

## 7) Using Codespaces (team standard)

* Open the repo → **Code → Codespaces → Create codespace**.
* Work normally (git commands work the same).
* When done, push your branch and open PR.
* **Local backup**: on your laptop run regularly:

```bash
git pull origin main
```

(Optional) Zip the folder for snapshots.

---

## 8) Jira tips (to stay tidy)

* Always **assign** yourself when you start work.
* Add **Labels** (e.g., `mvp`, `infra`, `qa`, `docs`).
* Keep **Acceptance Criteria** up to date.
* Use **Linked issues** to note blockers (e.g., *is blocked by NP-18*).

---

## 9) Secrets & Firebase notes

* Our repo is private; it’s okay to commit `google-services.json` / `GoogleService-Info.plist` so teammates can run the app.
  (If we switch to public later, we’ll rotate keys and consider storing configs securely.)
* Do **not** commit actual user credentials or private data.

---

## 10) Troubleshooting (common fixes)

* **PR not visible in Jira**: paste the PR URL into the Jira issue.
* **Can’t push**: `git pull --rebase` first, or you’re pushing to the wrong branch.
* **Build fails in Codespaces**: run `flutter pub get`, then `flutter clean`, then retry.
* **Wrong branch base**: if you accidentally branched from `main`, create a new branch from `dev` and `cherry-pick` your commits, or `git rebase dev`.

---

## 11) Glossary (quick definitions)

* **Issue**: a Jira item (Epic/Story/Task/Bug).
* **Epic**: a big feature area (container for Stories).
* **Story/Task**: a unit of work (\~1–2 days).
* **Branch**: an isolated line of code changes for one Story.
* **Commit**: a snapshot of code.
* **Pull Request (PR)**: propose merging your branch into `dev`.

---

## 12) Copy‑paste snippets

**Branch command (template)**

```bash
git checkout dev && git pull origin dev && git checkout -b feature/NP-###-short-name
```

**Commit command (template)**

```bash
git add . && git commit -m "NP-###: short message"
```

**PR checklist (paste into PR description)**

```
Jira: NP-###
Summary: <what changed>
Changes:
- ...
How to test:
1) ...
Screenshots:
[optional]
```

**Jira Acceptance Criteria (paste into Story)**

```
GIVEN I am a logged-in user
WHEN I <do action>
THEN I <see expected result>
```

---

## 13) After merge (don’t forget)

* Delete the feature branch (button in GitHub PR).
* In Jira: move Story to **Done** and comment the PR number.
* Sync locally: `git checkout dev && git pull`.
* If milestone done → merge `dev` → `main`.

---

### That’s it. Follow this for every Story and you’ll be golden. 💪
