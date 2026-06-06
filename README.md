# 2026database

Classroom tool workspace connected to Firebase Cloud Firestore.

## Current Setup

- Firebase project: `teachingstudy-51f4e`
- Firestore rules: `firestore.rules`
- Firebase config: `firebase.json`
- Firebase alias config: `.firebaserc`
- Firebase MCP: configured in Codex and verified
- GitHub repo: https://github.com/tobyayu-rgb/2026database

## Firestore Rules

The current rule set allows public read/write access only to:

```text
wordcloud_words
```

All other Firestore document paths are denied.

This is intended for classroom demo use. Do not store private student data under public demo rules.

## Deploy Rules

```powershell
npx.cmd -y firebase-tools@latest deploy --only firestore:rules
```

## Project Workflow

Before changing Firebase settings, check:

```powershell
npx.cmd -y firebase-tools@latest projects:list
```

Before publishing or sharing, review:

- `firestore.rules`
- `.firebaserc`
- `.gitignore`
- Git status
