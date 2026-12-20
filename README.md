# The Polymath Codex

An interactive educational website exploring polymathy: what it means to master multiple disciplines, how rare it may be, and how historical barriers have affected who is recognized.

**The Polymath Codex** presents the subject through an academic, editorial-style interface and includes:

- An explanation of polymathy and how it differs from being a generalist or multipotentialite
- A discussion of the cognitive, personality, and environmental factors associated with cross-disciplinary mastery
- An interactive odds simulator for exploring hypothetical combinations of aptitude, disposition, and sustained effort
- Historical context about structural barriers faced by women and other underrepresented people
- A filterable gallery of notable female polymaths
- A short self-reflection quiz for identifying generalist, emerging-polymath, and applied-polymath tendencies

The page is written as a single HTML file and uses embedded CSS and JavaScript. No build step or package installation is required.

## Viewing the Site

Open `Polymath Odds.html` directly in a modern browser, or serve the repository with Python:

```powershell
python -m http.server 4173 --bind 127.0.0.1
```

Then visit `http://127.0.0.1:4173/Polymath%20Odds.html`.

The page loads Google Fonts from the internet. It remains usable with fallback fonts if those external requests are unavailable.

## Deploying with GitHub Pages

1. Push this repository to GitHub.
2. Open **Settings** > **Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the repository's default branch and the `/ (root)` folder.
5. Save the settings.

If the page is named `Polymath Odds.html`, GitHub Pages will serve it at a URL similar to:

```text
https://Nate-Mina.github.io/Polymath-Odds/Polymath%20Odds.html
```

## Scientific Context

The odds shown on the site are conceptual estimates rather than an officially measured prevalence or scientific diagnosis. There is no universal definition or registry for polymathy, so the interactive models are intended to illustrate probability, contribution, and the difficulty of combining rare traits—not to assign a person's identity or ability.
