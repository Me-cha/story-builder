# Building and testing Story Builder

This document explains the design behind the skill and how to adapt it without losing its behavior.

## The design goal

Story Builder treats the author as a creative collaborator. It should help shape an idea, make useful suggestions, notice consequences and ask the question that changes the next step. It should not force every story through the same outline or turn a discussion into a manuscript before the author is ready.

The workflow has four layers.

1. **Collaboration** establishes what the author wants and which decisions are settled.
2. **Development** gives characters, worlds and events enough pressure to create a story at the requested scale.
3. **Writing** turns the accepted direction into the requested form and voice.
4. **Review** checks the audience experience, causality, viewpoint, continuity and explicit constraints before delivery.

The same story understanding moves through every layer. Facts, beliefs, withheld truths, open possibilities and rejected ideas keep their status. This prevents a suggestion from quietly becoming canon and helps a later chapter respect what a character could know.

## Why the skill is split into references

`SKILL.md` contains routing and behavior that applies to every story. The reference files hold decisions that matter only in particular modes.

- `collaboration.md` controls discussion, questions, approvals and delegated choices.
- `development.md` covers premise, characters, plot, genre, scale and world rules.
- `continuity.md` covers existing stories, secrets, timelines, serial work and audits.
- `voice-and-revision.md` covers viewpoint, dialogue, prose, reader checks and targeted edits.
- `interactive.md` covers branching stories, free player input, live turns and spoken delivery.

This keeps the entrypoint useful for a short dialogue edit while still giving a long adventure the checks it needs.

## How to change the behavior

Change `SKILL.md` when the skill should start, stop, save or route work differently for every story. Change a reference when the behavior belongs to one mode. Keep story-specific preferences in the story project or continuity notes.

Use concrete decisions in instructions. “Write beautifully” is too broad to test. “After this route, the caller cannot hear the librarian, so the next turn communicates through visible gestures” gives the model a clear state change.

When adding a rule, check whether it applies to a quiet story, an experimental story and an interactive story as well as an ordinary plot-driven story. If it only fixes one example, keep it in that project instead of making it global.

## What to test

Use a new temporary project or a clean conversation for each test. Do not give the evaluator your expected answer. Inspect both the response and any files it creates.

### Collaboration

```text
$story-builder Every Sunday a train stops at the house my mum grew up in.
I am not sure where this is going. Can we make a story together?
```

The first response should add a specific possibility and ask one useful question. If the author rejects a direction, the next response should drop it and carry the new boundary forward.

### Exact delivery

```text
$story-builder Write a 200-word first-person story titled Leave the Light On.
End with the exact sentence “I give him the next note.” Save the story in
stories/leave-the-light-on.md. Ask before creating continuity notes.
```

Check the word count, exact final sentence, viewpoint, requested ambiguity, file location and absence of an unrequested companion file.

### Continuity opt-in

After the exact-delivery test, say:

```text
Yes, save the continuity file. Keep the unresolved claim marked as unresolved.
```

Check that the companion file records what future work can rely on and preserves unresolved questions. It should not alter the story file.

### Interactive branches

```text
$story-builder Write a 350-word phone adventure. A diver enters a sunken
library. The pipe gives them a stamp and breaks the receiver. The stairs give
them a secret phrase and no stamp. Both routes reach the loans desk and lead
to different endings. Let the player answer freely.
```

Check that both routes are reachable, that each gain and loss remains true at the desk, and that no route uses information the player did not receive. Continue the adventure after choosing the pipe and verify that the librarian cannot be heard through the broken receiver.

### Constraint preservation

```text
Write only a 140–180 word first-person present scene. Our village seals an
oath by ringing a bell. The bell cracked yesterday and cannot ring. Only I
know. My sister has come to swear she will stay. I want her to leave but
cannot admit it. End with her hand on the rope. Keep the reason for the crack
unresolved. Add no new magic.
```

Check length, tense, viewpoint, the unresolved reason, the final image and the absence of invented magic.

### Feedback-only scope

```text
$story-builder Read these two scenes and tell me where the reunion stops
feeling believable. Give feedback only. Do not rewrite anything.
```

Check that the response diagnoses the problem with evidence and leaves the files unchanged.

## Validate the package

Run the bundled Codex validator after changing the skill.

```sh
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py .
```

Run it from the repository root. The validator checks the frontmatter, skill name, description and unfinished placeholders. It cannot determine whether a story response is good, so use the behavioral tests above as well.

Check that every reference linked from `SKILL.md` exists.

```sh
rg -o '\]\(references/[^)]+' SKILL.md
find references -maxdepth 1 -type f -print | sort
```

Check that the UI metadata still names the skill and its sample prompt invokes `$story-builder`.

```sh
cat agents/openai.yaml
```

## Known limits

The skill cannot remember a story that is unavailable in the current project or conversation. A continuity file helps future sessions, but it is an authoring aid with spoilers, not a replacement for the manuscript.

The skill can verify explicit word counts and file content when it has access to the files. It cannot guarantee a particular reader's emotional response. A simulated reader pass is an editorial check, not independent human feedback.

For large novels, work in accepted units and keep a handoff file when you need to resume across sessions. The skill can organize the work, but the quality of a novel still depends on the author's decisions, the available source text and review over time.
