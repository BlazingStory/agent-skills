# Blazing Story Agent Skills

Agent skills for [Blazing Story](https://github.com/jsakamoto/BlazingStory), a Storybook-like UI workshop for Blazor, helping AI coding assistants implement stories and addons.

https://github.com/user-attachments/assets/aeea68f9-5ff0-4edf-aa57-6d6725ea88a9

## Available Skills

| Skill | Description |
|---|---|
| [`blazing-story-story`](skills/blazing-story-story/SKILL.md) | Create a `.stories.razor` file for a Blazor UI component |
| [`blazing-story-addon`](skills/blazing-story-addon/SKILL.md) | Create and register a custom addon (toolbar, panel, preview decorator, item label in the sidebar, settings tab) |

## Installation

Requires [GitHub CLI](https://cli.github.com/) v2.90.0 or later.

```bash
# Install a specific skill
gh skill install BlazingStory/agent-skills blazing-story-story
gh skill install BlazingStory/agent-skills blazing-story-addon

# Install both skills at once
gh skill install BlazingStory/agent-skills --all
```

By default, `gh skill install` puts the skills into the current repository. To name your AI coding assistant on the command line, or to install the skills for all your projects, use `--agent` and `--scope`.

```bash
gh skill install BlazingStory/agent-skills --all --agent claude-code --scope user
```

To get the latest version of the skills later, run the following command.

```bash
gh skill update --all
```

Each skill is written for the latest Blazing Story at the time of its release. When your project uses an older Blazing Story, the skills avoid the features that your version does not have.

## Usage

Once installed, invoke a skill by name in your AI coding assistant:

- *"Create a story for the Button component"* → triggers `blazing-story-story`
- *"Add a dark mode toggle addon"* → triggers `blazing-story-addon`

## License

[Unlicense](LICENSE)
