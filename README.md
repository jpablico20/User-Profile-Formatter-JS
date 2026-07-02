# JS User Profile Formatter

Simple JavaScript utility that formats parts of a user profile into a structured summary.

Project page (Roadmap): https://roadmap.sh/projects/js-user-profile-formatter

## File

- `userProfileFormatter.js` — contains helper functions and example usage.

## Run

Since this is plain JavaScript (no build step required), you can run it with Node.js.

```bash
node userProfileFormatter.js
```

## What it does

Given a `user` object, it produces:

- `displayName` (first + last)
- `location` (city + country)
- `contact` (email + phone)
- `active` (based on `account.status === 'active'`)
- `plan` (from `account.plan`)

Then it logs the summary and a few individual helper outputs to the console.

