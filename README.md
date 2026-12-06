# A macOS workflow with Grok Build

I adapted the open-source [Grok Desktop](https://github.com/wolfqing/GrokDesktop) client for a workflow I use on my Mac. I can ask Grok Build to read a page in Chrome, save the useful details in a local text document, and pick up the same task after closing and reopening the app.

## What I worked on

- Connected the official Grok Build CLI to Chrome and native macOS text editing from the desktop client.
- Added a dedicated save path for TextEdit so overlapping save requests run one at a time.
- Fixed desktop session replay so restarting the app restores the previous conversation without displaying its messages twice.

The [upstream client](https://github.com/wolfqing/GrokDesktop) provides the SwiftUI app and the original Agent Client Protocol integration. The [implementation excerpts](docs/implementation.md) show the TextEdit save guard and the session restoration changes. The sample page below uses fictional data.

## What worked in my local run

1. I asked Grok Build to read the open Chrome page and save a short note with the result.
2. Grok created the document and reopened it to read back the saved text.
3. I quit and reopened the desktop app, resumed the same conversation, and asked Grok to add a detail to “that file.” It found the same document, appended the detail, and reopened it.

## Try the workflow

Open [the sample page](demo/sample.html) in Chrome. Use a desktop agent with browser reading and local text editing enabled in a folder you choose. Ask it to save the status and reference from the page to a new text note. Restart the client, resume the conversation, and ask it to append “Follow-up confirmed” to the same note. Open the note to check that it still contains `Ready` and `DEMO-014`, with the follow-up on its own line.

## What I want to build next

I want to make session recovery easier to verify across real browser-and-document tasks. My next steps are to check that a resumed session keeps the right document, avoids repeating completed writes, and explains permission or quota errors in terms a user can act on. I can share small, reproducible cases with the Grok Build team as I encounter them.
