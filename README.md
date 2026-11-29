# BranchChat

## Explore multiple directions in one AI conversation.

Traditional AI chats follow a single, linear path. But ideas don't always work that way. Imagine you suddenly have a small, related question; however, bringing it up might cause the AI to break the current "flow" of the conversation in order to answer that. Your subsequent questions may also be affected if the AI keeps bringing up that side question or its related ideas multiple times. That's quite inconvenient.

That is where BranchChat comes in.

Instead of keeping everything in one long chat, you can branch off from any message and explore different directions independently. Each branch keeps its own conversation history, while remaining visually connected to where it started.

BranchChat organizes conversations. It does not create, train, or improve AI models; replies come from the model you configure with your own API key.

## Screenshot / Demo

![BranchChat conversation with multiple connected branches](assets/basic.png)

## Features

- Stream replies from an AI model through OpenRouter.
- Start a side conversation from any completed node (question + answer).
- Add branches on either side and create branches from other branches.
- Keep each branch's conversation context separate.
- Choose between full history and an optional token-saving summary mode.
- Arrange conversation paths and their connecting lines automatically.
- Move across the canvas, scroll vertically, zoom, and return to the starting position.
- Save conversations locally and reopen, rename, continue, or delete them from History.

## How branching works

1. Chat normally in the main conversation.
2. Hover over a completed node and select the `+` on its left or right.
3. Ask a new question in the side conversation.
4. Continue either conversation without changing the other one.

Each side conversation receives the earlier messages that led to its starting point. Messages added later to the main conversation, and messages from unrelated branches, are left out.

When creating a conversation, you can choose how that earlier context is handled:

- **Full context:** sends the relevant earlier messages as written.
- **Summary mode (Beta):** uses a shorter AI-generated summary of earlier messages to reduce token usage. Drawbacks: some details may be lost during summarization.

The selected mode belongs to the whole conversation and cannot be changed halfway through it.

![BranchChat conversation mode selection](assets/modes.png)

## Getting started

### Requirements

- Node.js 20.9 or newer
- npm
- An OpenRouter account and API key
- Access to an OpenRouter model

### Install

After cloning the repository, open a terminal in the project directory and install the dependencies:

```bash
npm install
```

Create `.env.local` beside `package.json`:

```env
OPENROUTER_API_KEY=your_openrouter_api_key
OPENROUTER_MODEL=provider/model-name
```

Use the exact model ID shown by OpenRouter. Keep `.env.local` private and never commit it.

### Run

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Restart the server after changing `.env.local`. The toolbar shows the provider, model, and conversation mode currently in use.

## Local storage & privacy

BranchChat runs on your computer and does not require an account. Conversation history is stored in a local SQLite database:

```text
data/branchchat.db
```

Your API key stays in `.env.local`. It is read by the local server and is not stored in the conversation database or sent to the browser.

BranchChat is not fully offline: your prompts, the context needed for a reply, and generated summaries are sent to OpenRouter and the selected model provider. Their usage rules and charges still apply.

The database and `.env.local` are ignored by Git. To make a backup, stop BranchChat and copy the `data` directory. Deleting a conversation from History permanently removes that conversation from the local database.

## Current limitations

- OpenRouter is the only supported API service.
- API keys and models are configured through `.env.local`; there is no settings screen for them yet.
- BranchChat is designed for one local user. It has no accounts, cloud sync, or shared workspaces.
- Individual questions and branches cannot be deleted; complete conversations can be deleted.
- Summary mode is still beta and uses fixed limits to prevent conversation context from growing without bound.
- Docker setup is not included yet.
- Running BranchChat on a public server or local network is outside the current security model.

## Development

BranchChat uses Next.js, TypeScript, React, React Flow, and SQLite. Database migrations run automatically when the local server starts.

Run the project checks:

```bash
npm test
npm run lint
npm run typecheck
npm run build
```

Build and run the local production version:

```bash
npm run build
npm run start
```

Development and production servers bind to `127.0.0.1` by default. Open [http://localhost:3000](http://localhost:3000) after the server starts.

Changing the configured model affects future replies, including new replies in an older conversation. Existing answers are never regenerated automatically.

## License

This project is licensed under the [MIT License](LICENSE).