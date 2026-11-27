# Shotlist skills

Agent skills that turn [Shotlist](https://shotlist.design), the library of
real iOS, macOS and web app screens, into a working method for coding
agents: study how shipping apps solved a screen, then build a native one
that holds up next to them.

| Skill | What it does | Needs the MCP? |
|---|---|---|
| [`shotlist-research`](skills/shotlist-research/SKILL.md) | How to use the Shotlist MCP well: short searches that actually match, how to see reference images, design tokens and flows, and the playbooks for building a screen, improving one, and researching a flow. Ends in a compare loop against the references. | Yes |
| [`shotlist-native-design`](skills/shotlist-native-design/SKILL.md) | The build bar for SwiftUI on iOS and macOS: text styles and Dynamic Type, semantic colours, native controls, a source for every decoration, App Review–safe paywalls, real Mac windows with menus and shortcuts, and a screenshot check before "done". | No |

The two are a pair: **research** decides what to build from, **native
design** decides how to build it.

## Install

### Claude Code (plugin: skills + MCP in one step)

```bash
claude plugin marketplace add getshotlist-app/shotlist-skills
```

```bash
claude plugin install shotlist@shotlist
```

Then open `/mcp`, select **shotlist** and sign in with your Shotlist account.

### Any agent (skills.sh)

```bash
npx skills@latest add getshotlist-app/shotlist-skills
```

Only the SwiftUI skill:

```bash
npx skills@latest add getshotlist-app/shotlist-skills --skill shotlist-native-design
```

Then connect the MCP as described under [Connect your agent](https://shotlist.design/connect).

### Manual

Copy `skills/*` into `~/.claude/skills/` (or your agent's skills folder).

## The MCP

Endpoint: `https://shotlist.design/mcp` (OAuth, no API key). Free accounts
get 100 catalog lookups and 5 live analyses a month; Plus and Pro lookups
are unlimited. Setup for Claude, Cursor, Codex, Gemini CLI, VS Code and
Lovable: [shotlist.design/connect](https://shotlist.design/connect).

## Try it

> Build the paywall for my meditation app. Study real meditation and sleep
> paywalls on Shotlist first, and compare your screen with them before you
> call it done.

> How do fitness apps structure onboarding, and where does the paywall sit?
> Then build mine in SwiftUI.

> My SettingsView looks amateurish. Make it feel like a native iOS app.

> Build the main window of my Mac notes app so it feels native, with menus
> and keyboard shortcuts.

## License

[MIT](LICENSE). The Shotlist name and logo are not covered by the license.
