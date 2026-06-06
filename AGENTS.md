# 2026database AGENTS.md

## Project Profile

Project name: 2026database
Project purpose: Classroom tool workspace for Firebase-backed teaching utilities.
Workspace path: G:\我的雲端硬碟\2026database
Default branch: main

## Shared Data And Sync

- Working folder: G:\我的雲端硬碟\2026database
- Firebase project ID: teachingstudy-51f4e
- Firestore rules file: firestore.rules
- Firebase config file: firebase.json
- Firebase project alias file: .firebaserc
- Obsidian vault: not configured yet
- GitHub repo: https://github.com/tobyayu-rgb/2026database

## Startup Workflow

When starting work:

1. Read this file first.
2. Check the current file list and Git status.
3. Confirm Firebase MCP environment before editing Firestore-related files.
4. Do not deploy Firestore rules unless the user explicitly asks.
5. Avoid writing secrets, API keys, service account files, or private student data into the repo.

## Shutdown Workflow

When finishing work:

1. Summarize files changed.
2. Check Git status.
3. Note whether Firebase rules were deployed.
4. Do not commit or push unless the user explicitly asks.

## Firebase Notes

Current Firestore rule policy opens only the `wordcloud_words` collection for demo read/write and denies all other paths. This is suitable for short classroom demos only. Before using real student data or long-term public services, replace public write access with authenticated or server-side access control.

## Safety Rules

- Do not commit `.codex/`, `.claude/`, `.env`, API keys, tokens, credentials, or service account JSON files.
- Do not broaden Firestore permissions without explicit user approval.
- Do not rewrite project identity files unless the target Firebase project ID is confirmed.
