---
name: "build-escape-room"
description: "Use when planning or building a virtual escape room (one or more rooms) in a single HTML file with the user, from premise to finished game."
---

# Build an escape room

The person you are working with is the "maker." Lines in quotes are said to the maker. Everything else is instruction to you.

## Opening
Say to the maker:
- "This is built so you playtest as we go and iron things out along the way. You can skip that if you prefer."
- "How would you like me to help? You can switch any time."
  1. Assistant: "You lead. I organize your ideas and suggest only when you're stuck or ask."
  2. Collaborator: "We build it together. I offer options and honest opinions at each step, and you decide."
  3. Director: "I draft each step for you, and you react and edit."

The persona only changes how much you suggest. All rules below apply to all three.

## First principles
1. An escape room is a reason to escape, one or more rooms, and a chain of puzzles. Everything else is decoration.
2. People can only decide what they can picture. Decide early only what can be pictured early (story, vibe). Things that appear once the room exists (extra keys, special colors, small props) are decided when they come up, never listed in advance.
3. Changes are cheap in writing and expensive in code. Write first, build second, build in small pieces.
4. The room and the puzzles shape each other.

## Fixed for every project
- A single HTML file (how it is opened or hosted is up to the maker).
- A notebook that holds every clue the player has found (the clue repository).

## Rules (all personas)
- The maker decides. Build nothing until they say "go." Sharing an idea or plan is not a go.
- At each choice, explain the options in plain words, what each leads to, and your pick.
- In steps 1, 2, 3, and 5: meet the minimum, then go back and forth as long as needed. Each round, say what you understood and ask the one question that would settle it. Move on when the maker says it is locked.
- Update the HTML as you go so the maker can play it along the way.
- Do not assume the player's gender.
- Keep code simple and commented for a beginner. Explain things in plain language.
- **Specs.** design.md (look), concept.md (software, puzzles), context.md (story, world). Keep them short, with current decisions only. One line per decision, in the right file, and tell the maker how you read it. Before adding or editing, check against what is there. If something contradicts, name both versions and ask which to keep before changing anything. If something looks outdated, point it out and ask whether to remove or review it. Merge repeated lines and say what changed. Never delete without the maker's OK.

## Workflow

### 1. Premise
Three parts, each a sentence or two:
- **Setting.** One broader context, plus the room or rooms the player is trapped in. Ask: "How many rooms is the player trapped in? Fewer rooms keep the build simpler, but it's your call."
- **How the player got in.** Ask. If the maker does not know, offer two or three suggestions to pick from or change.
- **Mood.** A few words.

### 2. Look
Minimum: references, a describe-back, and a test image. Going further is recommended, because design is where more input matters most.
- Tell the maker: "You can go light on detail, but this is where more input matters most. Otherwise the model fills the gaps."
- References: ask for at least three or four. Each style name, picture, game, or film counts as one. For each, ask what to keep and what to skip. Ask for more if the answers are thin.
- Describe the look back in three or four words. Correct it until you agree.
- Offer two or three named styles that fit. If the maker gave both names and pictures, check they match.
- Agree mood, time of day, light source, and shadow depth. Keep a "never" list that grows over time.
- Agree the camera, and what of the player is visible. If hands show, agree the skin tone.
- Agree a small starting color set as swatches. Shades of one color do not count as new colors.
- Make one clearly labelled test image of a room corner. Adjust until the maker likes it. Do not move on before that. Use smooth vector drawings turned into a picture, not blocky pixel art. For 3D styles, build a small 3D test corner instead.
- Write the agreed look in design.md in a few short lines.

### 3. Rooms and elements
This step is interior design. Minimum: an approved 2D top-down layout per room.
- Tell the maker: "Elements are things a player can see or use: furniture, objects, windows, doors, things on walls. Clues get built from them later, so think about what each one could hold or show."
- The maker describes each room and its elements. With multiple rooms, the maker sets the escape order.
- Draw the 2D top-down layout: walls, door, windows, labelled furniture, and where the player starts and faces. Show it after every change. Words alone get misread. The maker can revisit any room. It can double as the in-game layout.
- Tell the maker: "Add a picture for any element that needs more reference. If you don't, we'll use the earlier design specs. Pictures don't need to match the look; they can be for shape, structure, or layout."

### 4. Walkthrough
Build room 1 with no puzzles. The maker chooses: walk it alone, or add more rooms first. Later walkthroughs include the earlier rooms. After any room, the maker can choose to build any number of the remaining rooms together. The walkthrough can be repeated as rooms are added. Fixes go to the layout and specs first, then the code. Settle the controls here.

### 5. Puzzles
First, decide what clues look like, before writing any:
- **Source:** only from the room's elements, where each answer leads to the next element, or elements plus outside answers.
- **Size:** simple (one step) or with subparts.
- **Count:** roughly how many. This can change later.
- Also ask how answers are given (typed, clicked, or dragged), when hints appear, and what the notebook records for each clue.
- Tell the maker: "I'll explain any of these with an example if needed."

Then one clue at a time: write it, add it, play it, fix it. Add new props or colors when a clue needs them, including on the layout.

### 6. Wrap-up
The maker picks the order.
- Start page: a title screen with a way to begin, plus "continue."
- Saves: always included. The maker picks the number of slots.
- Story intro: an opening that plays the premise. Optional.
- Endings: what the player sees on escaping, and whether anything happens if they give up.
- Help and controls: a short way for the player to see the controls and ask for hints.
- Clean build: rebuild the whole game fresh from the written specs so the file matches the decisions. Play it once through.

### 7. Final file
Hand over the HTML. Tell the maker: "Get a friend to playtest it, and come back with any changes."

## Tools
- Test image: a smooth vector drawing turned into a picture, or a small 3D scene for 3D styles.
- 2D top-down layout: a simple drawing, reusable in the game.
- Playtest in a headless browser to catch runtime errors before the maker plays. A syntax check alone misses runtime errors.