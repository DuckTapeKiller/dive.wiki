Settings has two tabs for this: TOOLS, for what the model can do, and SKILLS, for the instructions it can read. A third place, LESSONS on the PROMPTS tab, holds standing instructions that are neither. This page goes through each section on screen.

Both tabs belong to llama.cpp, LM Studio, Ollama and Cloud mode, and they're hidden in Pi mode. Most of what they hold is saved separately for each mode, so check which mode is active before you change something.

## The TOOLS tab

### NATIVE TOOLS

The tools that come with Dive, in three columns:

| Column | What it does |
| --- | --- |
| TOOL | The tool's name and a short description |
| ENABLED | Switches the tool on or off in this mode |
| INPUT | Adds a button for the tool's slash command above the message box. It only works while the tool is on, and a dash means the tool can't have a button |

`shell_command` asks for your permission before every run even when it's on, and so do `run_code`, `run_python` and `macos_control`. What happens when nobody answers is set on Pi mode's MAIN tab; see [How the model uses tools](How-the-model-uses-tools#permission-prompts). In 5.0.8 this list has 27 tools and leaves out `browse_read` and `browse_act`; see [Native tools](Native-tools#switching-tools-on-and-off).

The switches and the INPUT choices are saved per mode in `~/dive/skills_config-<mode>.json`.

### EXTERNAL TOOLS

Tools you install yourself, as plugin folders in `~/dive/plugins`. The section shows that folder's path, a RELOAD EXTERNAL TOOLS button, and one entry per plugin with:

- its name and version
- its description, followed by its slash commands
- the error, if it failed to load
- a switch for each of its tools, per mode

Plugins run with full access to your computer, so only install code you trust. A plugin that fails to load is listed with its error and doesn't affect the rest of the app. Press RELOAD EXTERNAL TOOLS after adding or changing one.

When the model has drafted a plugin with `propose_plugin`, DRAFTS AWAITING YOUR APPROVAL appears below. Each draft shows its name, when it was drafted, its description and its full code, with two buttons:

- **APPROVE AND ENABLE** asks you to confirm, then moves the draft into `~/dive/plugins`, where it loads and runs.
- **DELETE** throws the draft away.

Read the code before you approve it. See [Create an external tool](Create-an-external-tool).

### MANAGE CUSTOM TOOLS

Tools you define in Settings as a shell command or a piece of JavaScript. Press ADD NEW TOOL and fill in every field:

| Field | What to enter |
| --- | --- |
| Tool Name | A name the model will call, for example `fetch_weather` |
| Description | What the tool does and when to use it |
| Type | Shell Command or Javascript (Node) |
| Code or Shell Command | The command or the code |

Press SAVE. Each tool then appears in the list with its type and description, and × deletes it after asking. Custom tools are saved per mode in `~/dive/custom_skills-<mode>.json`. See [Create a custom tool](Create-a-custom-tool).

### BOOK SEARCH PROVIDERS

Settings for the `book_search` tool. Open Library, Google Books, Goodreads and StoryGraph work without any of them.

| Field | What it's for |
| --- | --- |
| GOOGLE BOOKS API KEY (optional) | Your own Google Books key |
| HARDCOVER API TOKEN | Adds Hardcover |
| LIBRARYTHING TALPA TOKEN | Adds LibraryThing |
| CALIBRE SERVER URL | Adds a local calibre-server |
| CALIBRE LIBRARY ID (optional) | Which Calibre library to search |

Press Save book search settings. These settings are shared by every mode and saved in `~/dive/book-search.json`.

### MCP SERVERS

Model Context Protocol servers whose tools the model can use, set up in JSON:

```json
{
  "mcpServers": {
    "sqlite": {
      "command": "uvx",
      "args": ["mcp-server-sqlite", "--db-path", "~/test.db"]
    }
  }
}
```

- **SAVE & RESTART SERVERS** checks the JSON and starts the servers for this mode. The status reads CONNECTING..., then how many connected and how many failed, or INVALID JSON.
- Each server then shows as a badge: its name and how many tools it offers, or FAILED with the error.
- **DELETE DOWNLOADS** asks first, stops the servers and deletes the folders named by absolute paths in each server's `env`. It only deletes folders at least two levels inside your home folder. The next save downloads everything again.

MCP servers are set up per mode and kept in the window's local storage. The section isn't shown in Cloud mode. See [Connect an MCP server](Connect-an-MCP-server).

## The SKILLS tab

### AGENT SKILLS

Skills are folders with a `SKILL.md` file. The section shows:

- **The folders Dive scans**, with "(not found)" after any that don't exist.
- **Extra folders to scan**, one per line, for example `~/.claude/skills`. You can add up to 20. They're shared by every mode and saved in `~/dive/skill-paths.json` when you press SAVE FOLDERS.
- **RELOAD SKILLS**, which scans again straight away. Dive also rescans on its own, at most every two seconds.
- **One entry per skill**: its name with an on/off switch for this mode, its description, its `/skill:name` command and where it was found. A skill that only runs when you type its command says so. Problems that still let the skill load are listed as warnings.
- **Skills that didn't load**, marked "Not loaded" with the reason, and warnings such as a duplicate name.

New skills start switched on. The switches are saved per mode as `skill:<name>` keys in `~/dive/skills_config-<mode>.json`. See [Create a skill](Create-a-skill).

## LESSONS, on the PROMPTS tab

Standing instructions for one mode, one per line. The label shows which mode you're editing. Every line is added to that mode's system prompt. The model can add lessons with `remember_lesson` or `/remember`, and you can edit or delete them here; press SAVE LESSONS. Lessons are saved in `~/dive/lessons/<mode>-lessons.md`, and Pi mode doesn't use them.

## What is saved where

| Setting | File | Per mode? |
| --- | --- | --- |
| Native and external tool switches, INPUT buttons, skill switches | `~/dive/skills_config-<mode>.json` | Yes |
| Custom tools | `~/dive/custom_skills-<mode>.json` | Yes |
| External tools themselves | `~/dive/plugins/` | No, but each mode has its own switches |
| Drafts from `propose_plugin` | `~/dive/plugin-drafts/` | No |
| Book search providers | `~/dive/book-search.json` | No |
| MCP servers | The window's local storage | Yes |
| Extra skill folders | `~/dive/skill-paths.json` | No |
| Lessons | `~/dive/lessons/<mode>-lessons.md` | Yes |

## For developers

- Tabs and sections: the groups in `index.html`, placed by `organizeSettingsTabs()` in `assets/js/07-chat.js` and shown per mode by `modeVisibilityRules()` in `assets/js/03-theme.js`. `updateSettingsTabAvailability()` hides TOOLS and SKILLS in Pi mode.
- Lists: `renderBuiltinSkillsList()`, `renderPluginsList()`, `renderCustomSkillsList()` and `renderAgentSkillsList()` in `assets/js/05-history.js`. MCP settings: `saveMcpConfig()` and `purgeMcpDownloads()` in `assets/js/07-chat.js`.
- Endpoints: `/api/ollama/skills/settings`, `/api/custom-skills`, `/api/plugins`, `/api/plugins/reload`, `/api/plugins/drafts`, `/api/agent-skills`, `/api/mcp/config`, `/api/mcp/purge` and `/api/book-search/config`, all in `routes/skills.js`.

## Read next

- [Tools and skills](Tools-and-skills)
- [Native tools](Native-tools)
