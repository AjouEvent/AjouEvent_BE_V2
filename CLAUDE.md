## Project Overview

This is a Spring Boot project for "AjouEvent" (https://ajouevent.com).
It is a web application that provides customized push notifications for Ajou University announcements. Users can subscribe to specific categories (e.g., general, scholarship, department, dormitory) and keywords. Core features include subscription-based notification routing, event banners, weekly trending posts, bookmarking, and Google Calendar integration.

## Scope of changes

Change only what the user's request covers. Do not add refactors, new files, dependency changes or config changes the request did not ask for: mention them as suggestions instead. Reading code and running the build or tests to complete the requested work need no separate instruction.

## General Rules

- Before deleting files, always get developer approval.
- Run `git push` only when the user asks for it.
- Run `git commit` only when the user asks for it.
- **YAML**: Do **not** add quotes (`"` or `'`) around values. Write plain unquoted values (e.g., `url: jdbc:mysql://...` not `url: "jdbc:mysql://..."`). Spotless enforces `MINIMIZE_QUOTES: true` and `WRITE_DOC_START_MARKER: false`.
- **JSON**: Use 2-space indentation and keep keys sorted alphabetically. Spotless enforces this via `gson().indentWithSpaces(2).sortByKeys()`.
- **Java**: Remove unused imports, trim trailing whitespace, and end files with a newline. Spotless enforces this automatically.
- **Markdown / misc files** (`.properties`, `.xml`, `.sql`, `.sh`): Trim trailing whitespace and end with a newline.

## V1 Reference Code

- V1 코드는 `chore/ajou-event-v1` 브랜치의 `ajou-event-v1/` 디렉토리에 위치함
- V2 작업 시 V1 구현을 참고할 때 해당 브랜치를 확인할 것

## Agent skills

### Issue tracker

로컬 마크다운: 이슈와 스펙은 `.scratch/<feature>/` 아래 파일로 둔다. 원격 트래커(GitHub · GitLab · Jira)에는 만들지 않는다. See `docs/agents/issue-tracker.md`.

### Triage labels

기본 5개 역할(`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`)을 이슈 파일의 `Status:` 줄에 쓴다. See `docs/agents/triage-labels.md`.

### Domain docs

single-context: 루트 `GLOSSARY.md` + `docs/adr/`. See `docs/agents/domain.md`.
