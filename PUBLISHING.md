# Publishing this project on GitHub

These steps are for the repository owner. They create a **public** repository
named `hinglish-hook-generator` under the GitHub account `jk532235-prog`.

## 1. Create the empty repository

1. Sign in to GitHub as `jk532235-prog`.
2. Open <https://github.com/new>.
3. Repository name: `hinglish-hook-generator`
4. Description: `Triple Hook script helper CLI for Hinglish Reels and Shorts`
5. Choose **Public**.
6. Do **not** add a README, `.gitignore`, or license on GitHub. This folder
   already contains those files, and starting empty avoids a merge conflict.
7. Click **Create repository**.

## 2. Push this folder

Open a terminal in this project folder, then run:

```bash
git init
git add .
git commit -m "Initial release: Hinglish Triple Hook Generator"
git branch -M main
git remote add origin https://github.com/jk532235-prog/hinglish-hook-generator.git
git push -u origin main
```

GitHub may ask you to sign in in the browser. Use GitHub's normal sign-in
flow. Never paste your GitHub password or a personal access token into chat,
an issue, or a commit.

If `git remote add origin` says the remote already exists, check it first:

```bash
git remote -v
```

Only change it if the URL is wrong:

```bash
git remote set-url origin https://github.com/jk532235-prog/hinglish-hook-generator.git
```

## 3. Check the public pages

After the push, open:

- Profile: <https://github.com/jk532235-prog>
- Repository: <https://github.com/jk532235-prog/hinglish-hook-generator>

Confirm both pages open in a private/incognito window. That proves they are
public.

## 4. Values for an application form

Only after the push succeeds:

- **Public profile URL:** `https://github.com/jk532235-prog`
- **Public repository URL:** `https://github.com/jk532235-prog/hinglish-hook-generator`

Be accurate about your role and the project's maturity. A brand-new personal
project does not by itself prove that you are a primary or core maintainer of
an established open-source project, and it does not guarantee acceptance into
any program. If a program is meant for established maintainers, keep improving
and maintaining the project, respond to issues, and apply honestly when you
meet its criteria.

## 5. Good first maintenance steps

1. Add a screenshot or short terminal recording to the README.
2. Create GitHub issues from the README roadmap.
3. Tag the first release as `v0.1.0`.
4. Share the tool with other Hinglish creators and ask what templates they need.
5. Fix bugs and merge useful pull requests promptly.
