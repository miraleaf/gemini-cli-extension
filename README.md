# Miraleaf for Gemini CLI

Connect Gemini CLI to [Miraleaf](https://miraleaf.lunemira.com), an open-source collaborative LaTeX editor. Read a manuscript, inspect its citations, and propose edits for the author to review on the page.

## Install

```sh
gemini extensions install https://github.com/miraleaf/gemini-cli-extension
```

Start Gemini CLI and enter `/mcp auth miraleaf` if it asks you to sign in. Sign in to Miraleaf, select a project, and approve agent access. Changes to the manuscript go through proposals that collaborators can review and accept in Miraleaf.

Try asking Gemini to read the methods section and propose one clarity edit. Open the proposal in Miraleaf to check the diff.

For a self-hosted instance, add its MCP URL directly.

```sh
gemini mcp add miraleaf https://your-miraleaf.example/api/sdk/mcp --transport http
```

[Miraleaf source](https://github.com/miraleaf/miraleaf) · [Connection guide](https://miraleaf.lunemira.com/help/agents) · [Report an issue](https://github.com/miraleaf/miraleaf/issues)
