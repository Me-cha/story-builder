# Story Builder

A collaborative fiction-writing skill that helps you develop a rough idea into one coherent, finished story. It works with you through characters, worldbuilding, plot, scenes, writing and revision.

Use it for short stories, novel chapters, ongoing series, scripts, quiet or experimental fiction, and interactive or spoken adventures. Your creative decisions guide the work. The skill contributes ideas, explains their consequences and asks meaningful questions as you develop the story together.

**Skill name** · `story-builder`

**Codex invocation** · `$story-builder`

**Claude Code invocation** · `/story-builder`

**Environment** · An agent with access to your story project

## Installation

The repository is public and available under the [MIT license](LICENSE). Anyone can clone, install, use and adapt the skill. GitHub repository write access remains controlled by the owner. Changes can be proposed through pull requests from forks, as described in [contributing](CONTRIBUTING.md).

You need Codex or Claude Code with local skill support. The skill itself needs no API key, Python runtime or external service. Your normal agent account and usage requirements still apply.

### Quick install with the Skills CLI

With Node.js 22.20 or later and Git installed, choose your agent.

```sh
# Codex, available across projects
npx skills add Me-cha/story-builder --skill story-builder -a codex -g

# Claude Code, available across projects
npx skills add Me-cha/story-builder --skill story-builder -a claude-code -g
```

Omit `-g` to install into the current project. Inspect the available skill before installing with `npx skills add Me-cha/story-builder --list`. These commands use the [Skills CLI](https://github.com/vercel-labs/skills). For a reproducible version, use `https://github.com/Me-cha/story-builder/tree/v1.0.0` in place of `Me-cha/story-builder`.

### Manual installation

The manual method below requires only Git and your agent. No GitHub login is needed for an HTTPS clone of this public repository.

The commands below use a macOS or Linux shell. Pick one installation scope. Avoid installing multiple copies with the same skill name.

### Install globally for Codex

Clone the repository into a permanent location.

```sh
mkdir -p "$HOME/Projects/Skills"
git clone https://github.com/Me-cha/story-builder.git "$HOME/Projects/Skills/story-builder"
```

If that folder already contains this checkout, skip cloning. If you use an SSH key registered with GitHub, you can clone without GitHub CLI.

```sh
git clone git@github.com:Me-cha/story-builder.git "$HOME/Projects/Skills/story-builder"
```

Expose the checkout as a global Codex skill.

```sh
mkdir -p "$HOME/.agents/skills"
ln -s "$HOME/Projects/Skills/story-builder" "$HOME/.agents/skills/story-builder"
```

The link follows the repository, so edits and pulled updates become available without copying files again. `ln -s` will refuse to replace an existing installation. Inspect that installation before choosing which copy to keep.

If you already have an installation in `~/.codex/skills/story-builder`, you can continue using it where supported. Creating another copy may show duplicate entries. For that existing setup, use the copy-update instructions below instead of creating the link.

Codex supports user skills in `~/.agents/skills`, project skills in `.agents/skills`, and symlinked skill folders. See the [official skill documentation](https://developers.openai.com/codex/skills/).

### Install for one Codex project

Run this from the project where you write your stories, after cloning the skill repository.

```sh
mkdir -p .agents/skills
ln -s "$HOME/Projects/Skills/story-builder" .agents/skills/story-builder
```

A link to your home directory works on your machine. To share the skill as part of a project checkout, copy the skill folder into the project's `.agents/skills` directory, omit its `.git` directory and retain the MIT license notice.

### Install manually for Claude Code

After cloning, copy the runtime files and license to Claude Code's personal skill directory. Use this for a fresh installation; preserve local customizations before updating an existing copy.

```sh
mkdir -p "$HOME/.claude/skills/story-builder"
cp "$HOME/Projects/Skills/story-builder/SKILL.md" "$HOME/.claude/skills/story-builder/"
cp "$HOME/Projects/Skills/story-builder/LICENSE" "$HOME/.claude/skills/story-builder/"
cp -R "$HOME/Projects/Skills/story-builder/references" "$HOME/.claude/skills/story-builder/"
```

For a project-only installation, use `.claude/skills/story-builder` inside that project instead. Start Claude Code there and invoke `/story-builder`. The example prompts below use Codex's `$story-builder`; replace that prefix with `/story-builder` in Claude Code. See [Claude Code skill documentation](https://code.claude.com/docs/en/skills).

### Verify installation

Open your story project in Codex. Select the skill through `/skills` or type `$story-builder` in your prompt. If it does not appear, restart the Codex session.

```text
$story-builder I have a rough idea about an old woman who grows storms
on her balcony. Help me develop it. Let's discuss the story before drafting.
```

Expect a creative suggestion and a useful question. The skill waits for your response and develops the idea with you.

## Working architecture

```mermaid
flowchart TD
    A[Your idea or existing material] --> B{What do you need?}
    B -->|Explore a rough idea| C[Creative discussion]
    C --> D[Explore possibilities and consequences]
    D --> E{Ready to draft?}
    E -->|Keep exploring| C
    E -->|Yes| F[Establish story and characters]
    B -->|Write an agreed direction| F
    B -->|Continue or revise| G[Read relevant text and established facts]
    G --> F
    B -->|Feedback only| Q[Diagnose and return feedback]
    F --> H[Build relevant world rules and continuity]
    H --> I[Develop plot and scenes at the right scale]
    I --> J[Write in one consistent voice]
    J --> K[Review as reader and editor]
    K --> L{Concrete problems remain?}
    L -->|Yes| M[Targeted revision within scope]
    M --> K
    L -->|No| N[Save one finished story and summarize in chat]
    N --> O{Continuity file requested?}
    O -->|Explicit yes| P[Save optional continuity file]
    O -->|No| R[Complete]
    P --> R
```

The workflow adapts to the starting material. A dialogue edit enters at revision. An approved premise can move straight to writing. An outline can be the complete deliverable when that is what you asked for. Live play gives the player the next moment and waits for their action.

You can interrupt, change your mind, revisit a decision or delegate creative choices at any point.

## What happens at each stage

| Stage | What the skill does |
| --- | --- |
| Creative discussion | Contributes a possibility, explains what it would change and asks one consequential question. It remembers which ideas you accepted, rejected or merely considered. |
| Story development | Finds character motivations, emotional stakes, meaningful choices and an ending direction appropriate to the story. Quiet fiction can develop through attention, relationships and recurring images. |
| Worldbuilding and continuity | Establishes the relevant rules, costs and limits. Tracks truth, beliefs, visible evidence, withheld secrets and unresolved questions. |
| Drafting | Uses the chosen viewpoint, language, tone and narrative voice. Shapes dialogue around individual intentions and gives important moments enough space. |
| Review and revision | Reads for the audience's experience, then checks logic, continuity, setup and payoff. Repairs concrete problems within the agreed scope and verifies hard constraints. |
| Delivery | Saves the finished work in your project and provides a short chat summary. Asks before creating a separate continuity file. |

One shared working record connects the stages. It stays in the conversation by default. It keeps a rumor distinct from a fact and an experimental idea distinct from a decision. Future sessions use the actual manuscript and any saved notes you provide.

## Using the skill

### Develop a rough idea together

```text
$story-builder I want a funny, slightly sad story about a woman who lives
on a train and visits her daughter every Sunday to do laundry.
Let's work out why she stays a little longer each week.
```

Give as much or as little detail as you have. Useful starting information includes the scene you imagine, what the reader should feel, the intended audience and anything you want to avoid. There is no required questionnaire.

### Direct the collaboration

| Say something like… | What it means |
| --- | --- |
| “What if the daughter is delaying the train?” | Explore a possibility without committing to it. |
| “Keep that, but no ominous secret.” | Establish the choice and preserve the boundary. |
| “Would this ending work?” | Discuss the ending's effect before making changes. |
| “Show me two short versions of that moment.” | Compare a specific creative decision. |
| “Write it now and decide the rest.” | Move to drafting and delegate remaining choices. |
| “Let me discover it as we write.” | Develop a short stretch of prose without fixing the whole plot. |

### Write the agreed story

```text
$story-builder Use the direction we agreed on. Write a 1,200-word story
in first person, with a tender but unresolved ending. Save it to
stories/sunday-service.md. No continuity file for this one.
```

### Continue an existing story

```text
$story-builder Read stories/chapter-01.md and its continuity notes.
The reader knows the signature is forged, but the narrator doesn't.
Draft the next chapter in her voice and save it to stories/chapter-02.md.
```

### Review or make a focused edit

```text
$story-builder Read this reunion scene. Explain where the character's
decision stops feeling believable. Give feedback only.
```

```text
$story-builder Revise only the dialogue in the selected passage.
Keep its events, viewpoint, ending and surrounding prose unchanged.
```

### Write or play an interactive adventure

```text
$story-builder Let's design an eight-minute fantasy adventure experienced
through a phone call. Use one speaking voice and let the caller respond
freely. Help me develop a final decision whose cost they can understand.
```

```text
$story-builder Write the complete adventure we agreed on. Include playable
passages, consequences and reachable endings in one manuscript.
Separate spoken text from facilitator notes.
```

```text
$story-builder Run the adventure for me. Give only the next playable moment,
keep future reveals hidden and wait for my response.
```

Interactive stories track what each path changes. At a shared scene, the skill checks the player's knowledge, resources and condition on every arrival. If an external game service controls outcomes, narration follows confirmed results.

## Output and continuity

A finished story, chapter or adventure produces one clean file in your project and a short summary with a link. Your specified path and format take priority. Otherwise the default is `stories/<title-slug>.md`, subject to project conventions.

A separate `<title-slug>.continuity.md` is optional and requires your agreement. It can record characters, chronology, resources, known facts, secrets, rules, unresolved threads and where the next chapter should begin. It contains spoilers and is intended for the author.

Discussion and trial ideas stay in the conversation unless you ask to save them. “Story only in chat,” “feedback only,” and “no files” override normal delivery. If file access is unavailable, the skill can return the text in chat. Story information stays in the story project, separate from this reusable skill.

## Design principles

- **Creative ownership.** Accepted decisions, rejected ideas and possibilities remain distinct.
- **Flexible storytelling.** Genre, length, tone and intended effect determine the amount and kind of planning.
- **Character knowledge.** People act on what they know or believe at that moment.
- **World consistency.** Established rules affect later options and consequences.
- **Emotional impact.** Scenes and endings are reviewed against the experience you wanted.
- **Meaningful interaction.** Choices carry consequences that remain visible later.
- **Controlled revision.** Fix significant problems within scope and stop when further changes are matters of taste.
- **Continuity across sessions.** Use saved story material when returning to a project.

## Repository structure

```text
story-builder/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── collaboration.md
│   ├── development.md
│   ├── continuity.md
│   ├── voice-and-revision.md
│   └── interactive.md
└── docs/
    └── building-and-testing.md
```

| File | Responsibility |
| --- | --- |
| [SKILL.md](SKILL.md) | Entry points, workflow, output and optional handoff |
| [collaboration.md](references/collaboration.md) | Creative discussion and decisions |
| [development.md](references/development.md) | Premise, people, plot, genre, scale and world |
| [continuity.md](references/continuity.md) | Facts, perspective, timelines and future chapters |
| [voice-and-revision.md](references/voice-and-revision.md) | Voice, dialogue, drafting and editorial passes |
| [interactive.md](references/interactive.md) | Branches, player agency and spoken delivery |

Codex reads the entrypoint and loads the relevant reference guides as needed. See [building and testing](docs/building-and-testing.md) for the design approach, customization and observed trial results.

## Updates and removal

For a Skills CLI installation, use `npx skills check` and `npx skills update story-builder`. For a linked installation, update the checkout.

```sh
git -C "$HOME/Projects/Skills/story-builder" pull --ff-only
```

If you installed a copy, synchronize the runtime files after pulling. This example updates the earlier `~/.codex/skills` installation. It replaces files with matching names, so preserve any local edits first.

```sh
story_skill_checkout="$HOME/Projects/Skills/story-builder"
story_skill_install="$HOME/.codex/skills/story-builder"
mkdir -p "$story_skill_install/agents" "$story_skill_install/references"
cp "$story_skill_checkout/SKILL.md" "$story_skill_install/SKILL.md"
cp "$story_skill_checkout/LICENSE" "$story_skill_install/LICENSE"
cp "$story_skill_checkout/agents/openai.yaml" "$story_skill_install/agents/openai.yaml"
cp "$story_skill_checkout/references/"*.md "$story_skill_install/references/"
```

To remove the global symlink installation, run the following. It removes only a symlink and leaves the checkout and your stories intact.

```sh
if [ -L "$HOME/.agents/skills/story-builder" ]; then
  unlink "$HOME/.agents/skills/story-builder"
fi
```

For a project link, use `.agents/skills/story-builder` from that project. Restart Codex if a change is not reflected in the skill picker.

## Troubleshooting and limits

- **Repository not found.** Check the spelling of `Me-cha/story-builder` and your connection. The HTTPS clone is public and requires no GitHub authentication.
- **Destination already exists.** Inspect the checkout or installation before changing it. Skip cloning an existing checkout and use `git pull --ff-only` to update it.
- **Skill missing or duplicated.** Confirm the link points to a directory containing `SKILL.md`, keep one active installation, and restart the session.
- **The story forgets a prior decision.** Provide the accepted passage or continuity file and identify the current version. The skill cannot guarantee recall across sessions without available source material.
- **Very long manuscripts.** Work in coherent units and save progress. A synopsis or excerpt does not constitute a completed novel.

The skill passed format validation and simulated trials covering collaboration, exact word count, branching consequences, live narration and optional continuity notes. These tests check observable behavior. Long-running novel projects and human reader satisfaction remain untested, and creative quality still requires your judgment.
