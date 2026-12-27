# Git Bhool-Bhulaiyaa

An old haveli, ten locked doors, and the only key is version control.

**Play it: https://shineyrbl-byte.github.io/git-bhool-bhulaiyaa/**

![Git Bhool-Bhulaiyaa](screenshot.png)

## How to play

Every commit is a room, every branch is a sign on a door. Type real Git commands, or tap the ready ones, until the sign “main” hangs in a room with the right things. Ten doors: commit, merge, cherry-pick, revert, reset, rebase and a bhoot.

## How it works

A small Git lives inside the page, with only the commands that you need here, and it touches no real files. Rooms have short names instead of long hashes. The tests check that every door can be opened with the promised number of commands.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.
