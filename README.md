# GM Vocabulary

**GM Vocabulary is a personal vocabulary app: keep words with translations and descriptions, group them into collections and reuse what other users share.** It is not a learning management system, and spaced repetition is [planned](#next), not built.

Built with Angular 22, NestJS 12 and MongoDB in an Nx 23 monorepo.

## Run and stop

With Docker Compose and npm:

```sh
npm run docker:up
```

The first start installs dependencies inside the containers, so it takes a while. Open <http://localhost:4200> and sign up; there are no preset accounts. The API listens at `http://localhost:3000/api`.

```sh
npm run docker:down
```

### Without Docker for the apps

Needs Node.js 24, npm 11 and a reachable MongoDB. Install with `npm ci`, copy `.env.example` to `.env`, set `JWT_SECRET` to a long random value and point `MONGODB_URI` at your database (or remove the line to use the local default). Then run in separate terminals:

```sh
npm run start:server
```

```sh
npm start
```

## Implemented

### Collections

A collection lists its words with translations and descriptions. Words can be added, edited, deleted in bulk and previewed. **My Words** shows all personal words and filters them by collection and text.

<img src="https://github.com/user-attachments/assets/c95d7ec6-6efa-4325-b1eb-bcd460bfc106" alt="Travel collection: a table of words with Ukrainian translations and English descriptions" width="720">

### Preview for self-check

Select words and press **View** to go through them one by one. The checkboxes hide or reveal the word, translation and description, so you can recall the hidden part before showing it. The translation and description start hidden.

<img src="https://github.com/user-attachments/assets/025c6459-ba58-45e9-a973-a814e8c381bf" alt="Preview dialog: the word and description are shown, the translation is covered" width="720">

### Library

**Library** holds your own collections and those shared by other users. Shared collections are visible to signed-in users only. Words copied from one become your own independent records.

<img src="https://github.com/user-attachments/assets/d9893e87-486b-4640-865b-5876cd61ab8d" alt="Library: own collections, one marked as shared, and collections shared by other users" width="720">

### Sign-in

Sign-up and login with bcrypt password hashing and a time-limited JWT. Pages are guarded in the browser, and the API checks the token on its own.

<img src="https://github.com/user-attachments/assets/d6dd3f6c-f87e-43bb-9ae3-c10d68b09170" alt="Login form with email and password" width="360">

## Next

None of this is built yet.

### Practice with spaced repetition

The preview will become a practice session: the user answers "I know it" or "I don't", and the app decides when to show the word again.

### AI suggestions and pronunciation

For a word or phrase, the app will suggest a transcription, a translation, a short explanation and a few example sentences. The suggestion is a draft: the user edits or rejects it, and nothing is saved without confirmation. The model will be called from the API, so no provider key reaches the browser. A button will read the word aloud.

### MCP server for words due for review

An MCP server will let an AI assistant ask which words are due, for example to build a practice dialogue from them. It will be read-only and limited to the signed-in user's own words.

## Checks

| Command | Purpose |
| --- | --- |
| `npm run lint` | Lint all projects and enforce import boundaries |
| `npm run typecheck` | Check Angular templates, application and test types |
| `npm run test:boundaries` | Check allowed and forbidden folder imports |
| `npm run test:ci` | Run both unit suites without Nx cache |
| `npm run build` | Build both applications |
| `npm run test:api:e2e` | Run API integration tests against real MongoDB |
| `npm run e2e` | Run Playwright against local app and API servers |

API integration tests accept only a loopback database named `gm_structure_*`:

```sh
MONGODB_URI=mongodb://127.0.0.1:27028/gm_structure_local \
JWT_SECRET=local-test-secret npm run test:api:e2e
```

Use disposable data for browser tests as well.

## AI engineering harness

The repository carries instructions, skills and agents for AI-assisted development in Claude Code. For a non-trivial feature the flow is: specification → plan → implementation → verification → review, with the user approving the specification and the plan.

- [AGENTS.md](AGENTS.md): repository rules; each application adds its own `AGENTS.md` and an `INSIGHTS.md` log of findings.
- [Agents](.claude/agents/README.md): roles, their tool limits and the typical flow.
- [Skills](.claude/skills): architecture and domain conventions, pre-PR self-review, workflow retrospective.
- [Specs](specs/README.md): where feature specifications live.

## Project structure

```text
apps/gm-vocabulary/       Angular app: auth, words, collections, shared UI
apps/api/                 NestJS API: controller → service → Mongoose
apps/gm-vocabulary-e2e/   Playwright browser tests
tools/eslint/             folder boundary rule
docs/                     product, architecture, known issues
```

## Limitations

This is not a finished production security model. The access token is stored in `localStorage`, there is no refresh or revocation flow, and the API does not verify that a word's target collection belongs to the user. Deleting a collection leaves the handling of its words unresolved. See [known issues](docs/known-issues.md).

More: [project context](docs/README.md), [product scenarios](docs/product.md), [project structure](docs/architecture/project-structure.md).
