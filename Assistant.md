# Assistant

The **Assistant** is a chat inside BIMCraft with an AI model of your choice (**Claude**, **OpenAI's models** or **Gemini**), on **your
own API key**. It looks at the open project and changes it through the **same commands agents use**, so every change is checked and
can be undone.

**On this page:** [Set it up](#set-it-up) · [Use it](#use-it) · [Privacy](#privacy) · [For agents](#for-agents)

---

## Set it up

1. **File > Settings > Assistant.**
2. Pick the **provider** and **model** (a list of suggestions, or type any model id).
3. Provide the **key**: BIMCraft uses the provider's environment variable if it's set (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`,
   `GEMINI_API_KEY`), else you type it.
   - **Remember** keeps it in `settings.json`, **scrambled, not securely encrypted**: it stops it being read at a glance, not
     anyone who has BIMCraft. The page says so.
   - **Also protect it with a passphrase** encrypts it under a passphrase you type once a session, as strong as the passphrase is hard to guess.

## Use it

Open **Assistant** from **View > User Interface** or the shortcut **AI**. It appears as a tab beside the Project Browser. Ask in plain
words: *"Add a door to the south wall of the living room and tag it."*

- Everything it changes for one message is **one undo step**, named *Assistant: your message*.
- It **never reads or writes a file**, replaces the project or makes a picture. What it reads, and how long it goes on, are capped.

## Privacy

**Before your first message** the Assistant says that your messages, and what it reads of the project, go to the provider you
chose. **Nothing is sent before that.** The update check, the Assistant, and Co-Work (only while you host or join a session) are the
only parts of BIMCraft that use the network.

---

## For agents

The Assistant is a client of the engine, not a command. Its calls are the commands in [[All Commands]], limited to those that
don't touch files. Its tools mirror the MCP server's ([[Working with Agents]]). Details: `docs/areas/assistant.md` in the repository.
