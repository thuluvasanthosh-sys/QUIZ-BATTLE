<<<<<<< HEAD
# Quiz Battle

An interactive quiz game where a player battles the Quiz System. Plain HTML, CSS and JavaScript, with no build step and no dependencies.

## Features
- Multiple categories (Science, Geography, Technology, History) with an icon for each
- Per-question countdown timer
- Automatic scoring with speed bonus and streak bonus
- 50/50 lifeline, avatars, sound effects and light/dark theme
- Leaderboard saved in `localStorage`
- Three characters: **User** (plays), **Admin** (manages questions) and **Quiz System** (runs the timer, scores answers, plays against you)
- Navbar with Home, Play, Leaderboard, System log and Admin

## Run locally
Open `index.html` in any modern browser.

## Deploy with GitHub Pages
1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## Admin panel
- Open the **Admin** link in the navbar, or go to `#control-room` in the URL.
- Default PIN: `admin123`. Change `PIN` near the top of the script in `index.html`.
- To remove the Admin link from the navbar, set `SHOW_ADMIN_LINK=false`.

> The PIN is stored in client-side code, so it is a light lock only, not real security. All data lives in each visitor's own browser (`localStorage`), so admin changes and leaderboard scores are not shared between devices.

## Upload to GitHub
```bash
cd quiz-battle
git init
git add .
git commit -m "Add Quiz Battle"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```
=======
# QUIZ-BATTLE
The main purpose of this project is to make learning more interesting through a fun, competitive and interactive gaming experience.
>>>>>>> 05eedb59c375d7379f09e3b315e65e417fea2265
