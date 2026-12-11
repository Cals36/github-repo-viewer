# GitHub Repo Viewer

A small web app for looking up any GitHub user and browsing their public repositories.

**Live site:** https://cals36.github.io/github-repo-viewer/

## Features

- Search by GitHub username
- Profile card with avatar, bio, location, followers, following and repo count
- Repository list with language, stars, forks and last-updated date
- Filter repos by name or description
- Sort by recently updated, most stars or name
- Light and dark mode, and a layout that works on mobile
- Clear messages for unknown users, rate limits and network errors

## Built with

- HTML, CSS and vanilla JavaScript in a single file
- The [GitHub REST API](https://docs.github.com/en/rest) (no API key needed)

## Run it locally

1. Clone the repo:
   ```bash
   git clone https://github.com/Cals36/github-repo-viewer.git
   ```
2. Open `index.html` in your browser.

## Notes

Requests to the GitHub API are unauthenticated, so GitHub limits them to about 60 per hour per IP address. If you hit the limit, wait a few minutes and try again.

## Ideas for next steps

- Pagination for users with more than 100 repos
- A repo detail view with README, languages and recent commits
- Rebuild in React and TypeScript
