# Concept Spec (software, flow, mechanics)

Keep short: current decisions only, no history.

## Goal and constraints
- A small virtual escape room in a single HTML file. riti has very minor coding experience, so code stays simple, commented and easy to edit. Puzzle text and answers sit in one config section at the top.
- Build first as a browser artifact, copyable to her computer later.

## Build order
1. The escape room itself.
2. Loading page with Load Save and New Game.
3. Story mode on New Game, showing how she got locked in.
The final artifact includes all three in the one HTML file. Not built in the flow test.
Versions: the first flow test (dithered look) stays as it is. A separate new walkthrough in the storybook 3D style is built as its own artifact.

## Start page and saving
- Opens on a start page in the game's look: title (the Daisy Chains triple-daisy emblem), New Game, Load Save.
- New Game asks the player to enter their name for the new save (default: Riti), then plays the story mode (invitation, surprise, blindfold, blackout), then she wakes in the room. The name is used in the Daisy Chains message.
- Up to 3 save slots. Saves can be renamed; the automatic names are daisy1, daisy2 and daisy3, filled in when she enters a save name and does not rename it. Empty slots are shown as "Empty slot 1/2/3" (never as daisy1 etc.).
- Load Save lists the slots; it is greyed out when no save exists.
- Delete save: each slot on the Load Save list has a delete button (small icon) with a confirm ("Delete daisy1? This cannot be undone."). Deleted slots become free.
- The "?" panel lists Esc (save and back to the start page) and a short line on autosave: it saves automatically when a save is created, when she wakes in the room, picks up the notebook, solves a clue, every 30 seconds of walking, and when she presses Esc (menu) or closes the page.
- New Game picks a free slot (or asks which to overwrite, with a confirm, when all 3 are used).
- Progress saves automatically to its slot in the browser (local storage): solved clues, unlocked hints, notebook entries, where she stands and faces.
- Autosave points: (1) the moment a new save is created (after name entry); (2) when the story mode ends and she wakes in the room; (3) when she picks up the notebook; (4) every time a clue is solved or a notebook entry is added; (5) every 30 seconds while walking, only if her position changed; (6) when she opens the in-room menu, closes the tab or leaves the page. A small quill icon flashes briefly on each save. Loading resumes at the last saved position, mid-story-mode is not saved (it restarts).
- For now: pressing Esc in the room (with nothing else open) takes her back to the start page (menu). Add Esc to the "?" panel. A fuller in-room menu comes later.

Status: a throwaway flow test (placeholder art, no clues) was built and riti liked it. The real build waits until she adds skills and says go; Opus builds from these specs.

## Story mode (plays on New Game, before the room)
Two clickable 2D stills (not 3D). Player clicks to advance each line. Four text types: narration (storyteller, history), thought bubbles (her inner voice), phone text, dialogue bubbles.
1. Name entry first (Enter keeps the default, Riti).
2. Still 1: her desk at home, top-down view, phone and her hands resting on the desk (no notebook under the phone). Narration, then thought bubbles, then the phone buzzes and the texts show; her reply; a thought bubble.
3. Still 2: Harper Academy for Young Women at night (old brick building, arched entrance, lawn, sign board). She calls out, is blindfolded with a clear cloth-band animation and shocked dialogue, feels pressure (implied only, never shown clearly), fades to black.
4. Then the Opening sequence below. Exact text is in context.md. Daisies appear in both stills (phone, sign, building).

## Opening sequence (after the story mode, when she lands in the room)
1. Shakiness, then some silence, then full darkness.
2. Her eyes open: the screen is black, then an oval, eye-shaped opening grows in the middle and widens to reveal the room (a blink, repeated once or twice, a little blurry at first, then clearing). Her inner dialogue appears: "Huh? Where am I?" then "Huh?"
3. A moment to acclimatise. She sees her legs (knees down) and her hands. She is lying or sitting on the floor.
4. A prompt appears: press G to get up. Once she gets up, the knees-down legs are never shown again (view is hands only from then on).
5. She sees the notebook on the floor and a prompt: press Tab to pick it up.
6. First page of the notebook: the Daisy Chains message, addressed to the player's name (text in context.md). It ends with "...we'll come and rescue you... xx -- Daisy" and a small daisy.
7. She flips the page to the instructions page (Tab notebook, M map, X twice to give up, and a note that clues appear from the next page), then to clue 1.

## Give up
- Pressing X twice gives up (listed in the "?" panel). The door opens and she hears it. She screams "OMG, I'm so scared! You can't be serious, right?" but is ignored. Blindfolded again, the shaking, then she ends up in her room (from before) and opens her phone when it buzzes: "Sorry, (name), you failed to get into Daisy Chain. Do you want to try again?" The reply box is clickable and she types her answer; the screen never shows a "yes or no" hint. Yes: back in the room at the autosave point from before she pressed X twice. Anything else: "And that's how I lost the chance of a lifetime, thanks to you." + ending screen.

## Ending (door opens with the key)
- One still: a corridor with a table with a cake on it. She hears woohoos and sees streamers. Then it blacks out to the line "And that's how I became a member of Daisy Chain, thanks to you.". The end.

## Controls
- Look around by scrolling or dragging (wrap-around panorama). Click objects to interact.
- Arrow keys or WASD: left and right turn, up and down step forward and back. She walks freely around the room, stopped by solid furniture and the walls; she can walk into the curtains and through the gap between the sofa and the fireplace. Turning and walking ease in and out, with a slight head bob. Touch screens get on-screen step buttons.
- A room layout map shows where she stands and which way she looks. Hidden by default; M toggles it.
- Tab or the notebook icon (icon only, no label) opens the notebook. A "?" button or key shows these controls (including X twice to give up). Pressing ? or Tab again closes its panel; Esc steps back (closes whatever is open first; with nothing open, Esc opens the menu). Tab must not move browser focus.
- Hands rest at the bottom and rise when she interacts. No ceiling view.
- Clickable things give the same hover and click feedback.

## Clue structure (every clue has two steps)
1. Find the place: a hint, direct or a riddle, says where in the room to go ("where the world moves" means the globe; a deeper hint like "peacock" can mean India on the globe).
2. Solve the question there: opening that place shows the clue card with a question she must research outside the game (real web pages, rabbit holes). She types the answer string.
- A correct answer releases the hint for the next clue. Loop: hint, go there, research, type the answer, next hint.
- Clues are a chain. A clue is locked until the previous one is solved; solved clues stay viewable.
- Notebook clue pages (all clues): each clue has its own page labelled "Clue #1", "Clue #2" and so on. The locator clue (riddle) sits at the top. The answer box is NOT in the notebook: it is on the clue card at the place (e.g. clicking the clock shows the note with the external clue and the answer box). Once she solves it, the external clue text is written into the notebook under its locator clue on the same page. The next clue starts on the next page.
- Clue 1 is on the notebook page after the instructions page and points her to the first place.
- The last step (the key) unlocks the door.

## Clue card (the same for every clue)
- One consistent card: the clue text, a text box for the answer, and a hint button. It looks the same however the clue was found (a chit, a poster detail, a scrawl).
- Every answer is a typed string.

## Notebook
- The only thing she carries, with a daisy chain embossed on the cover. She finds it on the floor and picks it up with Tab at the start; after that it is never shown in her hands, and the first pointer clue is inside. Each clue gets its own page (see Clue chain).
- It feels like turning pages: swipe or drag sideways (arrow keys too). Order: cover, the Daisy Chains message page, the instructions page (Tab, M, X twice), clue 1, then one labelled page per clue (Clue #1, Clue #2, ...), then a blank page.

## Interaction types (draft, three only)
1. Inspect: zoom in on an object and read it (posters, chalkboard, map, clock face, curtains).
2. Open or search: open a container and find a chit or item (drawers, books, mantle, sofa cushions, rug corner).
3. Use: manipulate something (spin the globe, set the clock hands, try the door lock).

## Interactable objects (draft)
- Front wall: grandfather clock (use or inspect), locked door (use, final answer).
- Left wall: four bookshelves (open: pull books), fireplace and mantle (search), sofa (search).
- Right wall: big chalkboard (inspect), desk drawers (open), globe (use), eight posters (inspect), handmade card strip (inspect).
- Back wall: window and curtains (inspect).
- Floor: rug (search under the corner).

## Working style
- Propose, get riti's input, then build. Plans she shares are not go-aheads.


## Clue chain (9 clues; current)
Rules for all clues
- Each clue has its own notebook page labelled "Clue #N": the locator riddle at the top; once the external clue is solved, its text is added under it with the typed answer in **bold** in the blank. The next clue starts on the next page.
- A locator riddle has no typing: she just clicks the place. The external clue (with the answer box) is on the clue card at the place, never in the notebook. Answers are case-insensitive.
- Pop-up "New clue added in notebook." only where nothing else announces the new page: after COCOA (clue 4) and after Mary (clue 7). Not elsewhere (clues 1, 2, 3, 5, 6 and 8 already have their own shake or message).
- Most clues add a short physical step after the answer: the object shakes, a pop-up shows for 5 seconds and the same line goes in the notebook. Wrong spots or wrong times do nothing. Success text is usually "[Thing] is pleased." (the next clue's riddle then appears as the gift, without saying "in your notebook").

1. Clock. Riddle (Clue #1): "Whether it's decades or centuries, every millennium needs me to know what came before and what comes after. The parents raising future Daisies note the stages of growing up: the first words, the first steps, the first time she walks into school. Come find me."
   Note: "A certain British pop sensation known for her soulful voice released a song about tumbling in the abyss. It was released as a single in ____ and became one of the biggest songs of the year." Answer: 2010 (Adele). Then the clock shakes: "The clock is stuck. It is waiting for the right time." Clicking it shows "Drag the hands to match." Hour and minute hands drag individually; 8:10 (2010 as 20:10) unlocks clue 2.
2. Globe. Riddle: "If he'd had an up-to-date version of me, a certain Italian gentleman would not have sailed to the wrong land, named it the wrong thing, and killed a good number of its people. The tomfoolery of "great" men, I fear. If only she had been a woman... I spin, by the way."
   Note: "I am a creature with a two-word name. My second word is Anchoveta. For my first word, solve this: Indian is to Delhi as ____ is to Lima. Which ocean am I most found in?" Answer: Pacific or Pacific Ocean (Peruvian anchoveta). Then the globe shakes: "The globe is stuck. It wants the ocean facing you." Clicking it shows "Turn the globe to match."; she drags the globe so the Pacific is mostly in view (generous margin). Success: "The Pacific Ocean is pleased." The globe must NOT turn by itself to face the Pacific after she solves it; it stays however she left it (to change in the build, riti will say when). The globe and the map poster show the real, accurate world.
3. Male anatomy poster. Riddle: "Their gaze is a menace, so we don't have them at our parties. They're not all pesky, and some of them we love. But there's nothing they can do that we can't. It's only our physiques that differ. Cerebrally? Not a chance." ("gaze" = the male gaze.) The female poster is look-only.
   Note: "If ABC is 1 2 3, then 8 3 12 is something too. Where is it found in this male?" Answer: stomach, the stomach, stomach acid (HCl). Then the poster shakes: "Help the male digest by clicking on his stomach." She clicks the stomach on the enlarged chart. Success: "The male feels much better."
   Posters: both anatomy posters are accurate, faceless, non-explicit classroom charts (skull, spine, ribcage, pelvis, arm and leg bones, brain, heart, lungs, liver, stomach, kidneys, intestines, bladder, small typewriter labels; female chart: wider pelvis, uterus, ovaries). Big MALE / FEMALE banners, different silhouettes and accent colors so they differ from far away. Every poster opens as a large, sharp close-up at real pixel size.
4. Rug. Riddle: "Did you know the youngest woman ever to show a collection at New York Fashion Week is a Daisy Chain alum? That is the kind of opportunity we put on the table for people like you, [name]. We made sure she saw her designs on the red ______." ([name] = the entered name.) The runner rug is clearly red.
   Clicking the rug opens a Wordle (no shaking): answer COCOA, hint at the top "Look around.", five letters, six tries, unlimited fresh boards, typical Wordle colors (green, yellow, grey) with small marks. Hint object: the hot cocoa mug on the mantelpiece is clickable from the start; when the Wordle is revealed its "cocoa" label turns italic and the mug grows visibly bigger. After COCOA: thought "A cup of cocoa... cold now, but I'm so thirsty. Maybe just a sip?" with Yes/No. Yes: she lifts the mug, soft glug, "Cold, but still good." No: moves on. Unlocks nothing. All text says "hot cocoa", never "hot chocolate".
5. Window. Riddle: "Werewolves howl and turn at the sight of me." (the moon, clearly centered in the window; she clicks the window.)
   Note: "In Avatar: The Last Airbender, the Moon Spirit is killed during the siege of the Northern Water Tribe. Which nation's admiral attacked it?" Answers: fire, fire nation, the fire nation. Then the view jerks erratically toward the fireplace and the fireplace shakes (the fire flares).
6. Fireplace. No riddle of its own ("fire" points here). Note: "Born of fire, this mythological female, with a male twin, had five husbands. Name her." Answers: Draupadi, Draupathi, Droupadi, Panchali, Yajnaseni. Clue 6 page has no riddle at the top. After the answer the fire flares like riti's flame reference (layered painted flames with inked hatching, extra flames and sparks spitting out; style only, no face), in burgundy, walnut and warm parchment-yellow shades, and the message "The fire is pleased." shows (also written in the notebook). The next riddle (clue 7) then appears.
7. Bookshelf (outermost shelf on the left wall nearest the front wall; one book sticks out with a daisy ribbon bookmark; she pulls it and finds the note). Riddle: "I hold the stories that never made it near the fire. Look to the last of my kind." After the answer (Mary) the bookshelf glows softly (a warm glow, no shake).
   Note: "They doubted her when she gave the world Frankenstein. They said it was Percy. Who is she?" Answers: Mary, Mary Shelley, Mary Wollstonecraft Shelley (not "Shelley" alone).
8. Periodic table (the hero poster; no riddle to click, no typing). Notebook page "Clue #8" (arrives after clue 7): "Every message hides a second one. If HELLO is 9 6 13 13 16, what is 20 16 5 10 22 14?" (a=2, b=3 ...; the answer is SODIUM, no hint). She must realise it is an element, go to the periodic table on her own, and click Na. The table opens as a large close-up and shakes (only Na counts; other squares do nothing). Message (also written into the notebook): "You found SODIUM. And we are SO-DIUM... so DAMN pleased with your progress. Just a little further. You know the drill: check your notebook." The poster must show real element symbols with Na in the right place.
9. Chalkboard (finale, no typing). Riddle (notebook page "Clue #9", the gift from clue 8): "Imagine an elementary school teacher trying to teach math. She must show the concepts to everyone in class in a way that is clearly visible. What does she use?" She clicks the chalkboard and it shakes. It is covered in sexist nonsense in chalk: "A woman's place is in the home." / "Girls cannot do mathematics." / "Too much thinking makes ladies faint." / "Women should be seen, not heard." / "Real scientists are men." Prompt: "Clean the nonsense." (never mentions the duster). The duster beside the board becomes clickable only now; clicking puts it in her hand and she wipes the writing by dragging. When clean, the board glows and the words "Check the top drawer of the desk." appear. The top drawer holds a key (antique skeleton key, daisy-shaped bow, in moss, burgundy and brown; see design.md) which comes into her hand. She clicks the door: the key turns with a click, the door unlocks and swings open, then the win screen.

## Notebook behavior (redo, riti: "make it nice")
- Opens as a calm, clean two-page open book in the middle of the screen (a worn burgundy leather cover edge around it, stitched spine down the middle, ruled aged paper with the red margin line). Left page: the Clue #N riddle and notes. Right page: the solved external clue with the answer in bold. Cover, letter and instructions pages follow the same two-page layout.
- Comfortable, readable typewriter text; generous margins; a daisy stamp and loose leaves as small decoration; no corner curl graphic and no coil.
- Opens on the last page she had open (saved with the game); after a new clue it opens on the page before and turns once to the new one.
- Page change: a simple, calm flat page turn: the page slides sideways with a soft shadow, about 0.25 to 0.3 seconds, ease-in-out, with a soft paper sound. No 3D bending, no curl, nothing harsh. Left and right arrow keys flip from anywhere on screen while it is open; < > buttons and dragging also work. Esc or Tab closes it.

## Length
- Nine clues, each a locator riddle plus an external clue (clue 6 has no riddle, clue 8 is a cipher and clue 9 is a physical finale). riti is having fun, so the length stays; trim later after playtesting with a friend.
