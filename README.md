# Lernoa MCP server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-h3bp6d-lernoa-mcp-44e7431d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-h3bp6d-lernoa-mcp-44e7431d)


Connect Claude, ChatGPT, Cursor, VS Code or any other MCP client to your [Lernoa](https://lernoa.com) account. The assistant can then build courses and flashcard decks for you, file them under subjects, upload documents and read your study activity, all inside your own account.

[Lernoa](https://lernoa.com) is an AI study app. It turns a PDF, a Word document or any topic into a full course with chapters, quizzes and a final exam, and it has free spaced-repetition flashcards.

| | |
|---|---|
| Server URL | `https://mcp.lernoa.com` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 (PKCE, dynamic client registration). You sign in with your Lernoa account and approve the connection. |
| Tools | 53 |
| Hosting | Remote. Nothing to install or run. |
| Maker | Corvidae Limited, Auckland, New Zealand |

This repository holds the public documentation and registry manifest for the server. The server itself is a hosted service; its source code is not in this repository.

## Connect

You need a Lernoa account. [Create one](https://app.lernoa.com) if you do not have one. Studying your own material is free.

### ChatGPT

Lernoa is in the ChatGPT plugin directory: [open the Lernoa plugin](https://chatgpt.com/plugins/plugin_asdk_app_6ac934fb51888191956d65c5f1fe95de) and connect your account. Step-by-step guide: [lernoa.com/help/chatgpt-plugin/](https://lernoa.com/help/chatgpt-plugin/).

### Claude (claude.ai and the desktop app)

Open Settings, then Connectors, choose to add a custom connector, and enter:

```
https://mcp.lernoa.com
```

Claude opens the Lernoa sign-in page. Sign in and approve.

### Claude Code

```bash
claude mcp add --transport http lernoa https://mcp.lernoa.com
```

Then run `/mcp` inside Claude Code and sign in.

### Cursor

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "lernoa": {
      "url": "https://mcp.lernoa.com"
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "lernoa": {
      "type": "http",
      "url": "https://mcp.lernoa.com"
    }
  }
}
```

### Any other client

Any client that supports remote MCP servers over Streamable HTTP with OAuth works with the URL above. For a client that only speaks stdio, use a bridge such as [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "lernoa": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.lernoa.com"]
    }
  }
}
```

## What you can ask for

- "Turn my notes on photosynthesis into a Lernoa flashcard deck."
- "Build a Lernoa course on Kubernetes basics with a quiz for each chapter."
- "Upload this PDF to Lernoa and make flashcards from chapter 2."
- "Show my Lernoa decks and today's review counts."
- "Add a chapter on indexing to my SQL course and fix the typo in chapter 3."

## Tools

Managing your own content is free. Four tools use Lernoa's own AI and spend credits from your Lernoa balance; they are marked below, and each one's description starts with "Spends AI credits".

### Find and read

| Tool | What it does |
|---|---|
| `search` | Search your library by title |
| `fetch` | Read one deck, course or document found by `search` |
| `list_subjects`, `list_decks`, `list_courses`, `list_materials` | List what is in your account |
| `get_deck`, `get_course`, `get_chapter`, `get_quiz`, `get_material` | Read one item in full |
| `get_study_stats` | Your study activity for a day |
| `get_credit_balance` | Your AI credit balance |

### Flashcards

| Tool | What it does |
|---|---|
| `create_deck`, `update_deck`, `delete_deck` | Manage decks |
| `add_cards`, `update_card`, `delete_card`, `reorder_cards` | Manage cards |
| `upload_card_image`, `list_card_images`, `delete_card_image` | Card pictures |
| `export_deck` | Export a deck as CSV |
| `generate_deck_ai` | Spends AI credits: a deck on a topic, written by Lernoa's AI |
| `generate_cards_from_material` | Spends AI credits: cards from one of your documents |

### Courses

| Tool | What it does |
|---|---|
| `create_course`, `update_course`, `delete_course` | Manage courses |
| `add_chapter`, `update_chapter`, `delete_chapter`, `reorder_chapters` | Manage chapters |
| `add_course_note`, `update_course_note`, `delete_course_note` | Course notes |
| `import_course_file`, `export_course` | Import or export a course as a Lernoa course file |
| `check_diagram` | Check that a D2 diagram compiles before saving it |
| `generate_course_ai` | Spends AI credits: a full course on a topic, with chapter quizzes and a final exam |
| `generate_course_from_material` | Spends AI credits: a full course from one of your documents |
| `get_course_build_status` | Follow a course build until it is ready |

### Documents and subjects

| Tool | What it does |
|---|---|
| `upload_material`, `update_material`, `delete_material` | Upload and manage PDF or Word documents |
| `create_subject`, `update_subject`, `delete_subject` | Folders for courses, decks and documents |

### Settings

| Tool | What it does |
|---|---|
| `get_study_settings`, `update_study_settings` | Study settings |
| `get_tts_voices`, `set_tts_voice` | Narration voice |
| `get_formatting_guide` | The text format Lernoa uses for cards, chapters and course files |

## What the connection cannot do

By design, an AI client connected through this server can never:

- make purchases or manage billing
- unlock a certification course or exam simulator
- change your password or email address, or delete your account
- sit a quiz or exam for you, or record study reviews
- reach any admin function

No tool for these exists, and the Lernoa API refuses them at the server even if a client tries.

## Privacy and control

- The connection works only with the content in your own Lernoa account.
- You can see and remove connected AI apps at any time in Lernoa under Settings, Connected AI apps. Removing a connection ends its access at once.
- Privacy policy: [lernoa.com/privacy/](https://lernoa.com/privacy/). Terms: [lernoa.com/terms/](https://lernoa.com/terms/).

## Links

- Website: [lernoa.com](https://lernoa.com)
- Web app: [app.lernoa.com](https://app.lernoa.com)
- Guide to building a course with an AI assistant: [lernoa.com/guide/chatgpt-course/](https://lernoa.com/guide/chatgpt-course/)
- Support: [lernoa.com/support/](https://lernoa.com/support/)
- For teams: [Lernoa Business](https://business.lernoa.com)

## Licence

The documentation in this repository is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). "Lernoa" and the Lernoa logo are trademarks of Corvidae Limited.
