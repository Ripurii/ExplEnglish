# Content To-Do List

Tracks which lessons/activities are done vs. still in progress. Each post in
`_posts/` has a `status:` front-matter field (`"finished"` or `"ongoing"`,
omitted entirely for anything not started yet). Only posts with
`status: "finished"` show up in site listings (Home, Library, Grammar,
Latest) — everything else is still reachable by direct link (useful for
testing while building it out), just hidden from browsing until it's ready.

To publish something once it's done: set `status: "finished"` in its front
matter, then update this file.

## Finished

- [x] Quick activities (A1, one page each, same format as Vocabulary Bingo):
  - [x] Correcting Mistakes — starter/exit: correct a sentence of common mistakes
  - [x] Vocabulary Scrabble — board crossword-style word-connection game for points
  - [x] Damaged Property — repair-shop guessing role-play (cross-curricular: Arts/Drama)
  - [x] Yesn't — speaking game: answer without saying "yes" or "no"
  - [x] Dictionary Race — warm-up race to look up ten words
  - [x] Martian — explain-a-word game (keep asking "what is that?")
  - [x] Adjective ABC — build a noun phrase with adjectives A-Z
  - [x] Replace — change-one-letter word-chain spelling game
  - [x] Simon Says — listening/commands game (prepositions + action verbs)
- [x] Phonetics — C1/C2 game: decode an IPA sentence back into normal English
- [x] Vocabulary Steps — A1/C1/C2 passive→active scale game, with a staircase
      illustration (new `stairs_example` front-matter block + `.stairs` CSS)
- [x] Tongue Twister Roulette — speaking/pronunciation spinning wheel (same as Would
      You Rather): `_data/tongue_twisters.yml` + `_includes/tongue-twister-wheel.html`
      + lesson page with the wheel
- [x] HP lessons — framed "card" around each video + its questions
      (`.lesson-video-block--framed`, scoped to the Harry Potter Project series)
- [x] Example placement — generic `example_list` front-matter block renders chains in
      the between-goals board slot (same spot as Sentence Builder's columns; used by Replace)
- [x] Lesson Series tag/section — new "Lesson Series" tag + nav page (A-Z by level, like
      Games/Themed Series), home taxonomy pill, sidebar link, amber tag colour. Applied
      to the actual sequential series: Harry Potter Project, Our Planet, Essay Writing.
      (101 Facts deliberately excluded — a pick-any resource library, not a series.)
- [x] Sentence Builder — A1/A2 word-order game (grammar/vocabulary/speaking/writing):
      columns on the board (Subject-Verb-Object-Place-Time), timer, build the longest or
      most unique sentences. Intro, example-columns board (new board_example front-matter
      block + reusable .board-columns styles), 4 phases + 3 differentiation options.
- [x] Vocabulary Bingo — A1 exit activity (vocabulary/listening game): students pick
      5 words, teacher reads definitions aloud in random order, first to 5 wins.
      Intro, 3 lesson phases + "to be" conjugation differentiation. Single post page,
      no printables/JS.
- [x] British Tapestry
- [x] Motivation Sheet
- [x] BBBB-method — A1 tool page: description, full-width poster, lesson goals +
      downloadable poster PDF with poster-sized printing instructions
- [x] Edgar Allan Poe Bingo
  - [x] 6 texts x 20 questions (5 stories + Annabel Lee) in `_data/poe_bingo.yml`
  - [x] 20-question Life of Poe set
  - [ ] Optional: add `bingo-cards.pdf` to `assets/lessons/edgar-allan-poe-bingo/`
        to activate the download button (page works without it; button 404s until then)
- [x] Guess Who — A2 speaking/grammar game: 5 lesson goals, A4 board printables
      (25 & 49 characters) + vocabulary lists (A1, A2, adjectives & adverbs)
- [x] Essay Writing — B1/B2 differentiated writing series (9 lessons + final test)
      on one hub page: goals + per-lesson phases from the PowerPoint, Materials block
      (PowerPoint + booklets B1/B2 + writing tests B1/B2). Proofread & regenerated:
      goals "my"→"their", AE→BE spellings fixed, and B1 aligned to a 4th essay
      (Geotagging) to match B2. By the teacher's choice, all marking/grading/
      self-assessment stays in Dutch (grading grid + self-reflection checklist);
      everything else English. The writing-guide intro + paragraph-structure table
      (booklet p2) are still Dutch — left as-is for now (teaching scaffolding).
- [x] Tool one-pagers (Oak-style single pages: intro, "How to use it in your lessons",
      "Good to know", a Visit button, and a bottom "Lessons using …" divider section with a
      "Lessons coming soon" placeholder, ready to wire to real lessons as they're built):
  - [x] Oak National Academy — tools / cross-curricular / lesson-series (B1)
  - [x] Actionbound — tools / digital-tools / cross-curricular (A2)
  - [x] Blooket — tools / digital-tools / vocabulary / games (A1)
  - [x] EDpuzzle — tools / digital-tools (B1)
  - [x] ELLLO — tools / digital-tools / listening (B1)
  - [x] The Fable Cottage — tools / digital-tools / reading / short-stories (A2)
  - [x] Wizer.me — tools / digital-tools (B1)
  - [x] The Noun Project — tools / digital-tools / vocabulary (A1)
  - [x] Layout: new bottom `lessons_using` block (faint grey section-divider) in post.html
  - [x] Dated all eight to their real publish date so they surface on the Latest page

## Ongoing

- [ ] Harry Potter Project — Launch + Chapters 1-5 built (teacher pages + lessons, through lesson 11 / Diagon Alley); Chapters 6-17 to go
  - [ ] Videos
    - [ ] Replace the test Google Drive embed (Ch 1 Lesson 1) with the real video
    - [ ] Add the Drive video embeds to Diagon Alley lessons 9-11 (pages built, video_url blank; lesson 11 compressed and ready to upload)
    - [ ] Add a video per lesson for Chapters 6-17
    - [ ] Share each Drive file as "anyone with the link" so the embed loads
  - [ ] Booklet
    - [ ] Extend the Reader booklet to Chapters 2-17 (Chapter 1 done)
  - [ ] PowerPoints
    - [ ] One slide deck per lesson for Chapters 2-17
  - [ ] Teacher pages + lessons
    - [x] Chapters 1-5 teacher pages + lessons (4-exercise structure; House Cup) — Diagon Alley = 3 lessons (9-11)
    - [ ] Build Chapters 6-17 (4-exercise lesson structure; House Cup / HousePoints)
- [ ] Our Planet
  - [x] Episode 1 — real exercises (Prior Knowledge, Video 1 matching + multiple choice)
  - [ ] Episodes 2-8 — real content (currently placeholder lesson phases/info)
  - [ ] Episode 1 — add a "Should Netflix intervene?" debate activity
- [ ] Would You Rather
  - [x] Teacher page, lesson page, spinning wheel
  - [ ] Keep growing the prompt list in `_data/would_you_rather.yml`
- [ ] 101 Facts — reading texts from an old facts book, by topic (hub spans B1-C2)
  - [x] Environment — The Skeleton Coast, The Life Cycle of a Frog, Killer Plants, Turtles & Tortoises, Saharan Dust, Soil, The Tropics, Spotted Lake, Bats, Bumblebees, Cat Thumbs, Chickens, Cocoa and Cacao, Dock Leaves, Extinction, Killer Whales, Penguins, Woodlice: booklet + answer key each
  - [x] Space — Weather Satellites, Constellations, The Sun, The Fermi Paradox, Space Station Waste, Mars's Rings, Space Weather, The Expanding Universe, Astronaut Training, Pulsars, Laser Pointers in Space, Mars and Moon Landings, The Moon Moving Away, Looking Back in Time, Spacesuits: booklet + answer key each
  - [x] Transport — Jetboards, VTOL Aircraft, The World's Largest Ship, Train Drivers, Hyperloop, Plane Windows, Airless Tyres, Road Sweepers, Race Suits, Aerodynamics, Car Air Conditioning, Torpedoes, Real-Time Traffic Data, Countersteering, The Super Yacht Sub, BMX Bikes, Eco-Friendly Aviation, The Boeing 377 Stratocruiser: booklet + answer key each
  - [x] Technology — GPS, Alexa, Antivirus Software, Binary Code, Data Roaming, Digital Pens, Drone Racing, Designed to Break, Loudspeakers, Multicopters, Noise-Cancelling Headphones, Time-Lapse Photography, Cyborg Plants, Metals in Your Phone, Rubbish Islands, Seabed Mining: booklet + answer key each
  - [x] Science — Barbecue Science, Synesthesia, Biofilm, The Five-Second Rule, Toast, Junk DNA, Radioactive Dating, Baking Bread, Boomerangs, Male and Female Brains, Hunger, Muscle Cramps, Hives, Food Preservation, Noise Headaches, Weather Forecasts: booklet + answer key each
  - [x] History — Roman Law, Tudor Beauty, Traditional Healers, The American GI, Typewriters, Greek Theatre, The Victorian Maid, The White Flag, The Mexican Revolution, The Blitz, The Origins of Pubs, Anderson Shelters, Early Drones, Language Loss, Democratic Elections, Early Firefighters, The Black Hawk: booklet + answer key each

- [ ] The Tell-Tale Heart — Edgar Allan Poe short-story unit, reworked into a 3-part
      "Trial of the Narrator" series (B1+/B2) ending in a mock-trial capstone. Concept +
      lesson/phase overview drafted; plan being edited with the teacher before building.
      Xe Sands public-domain audio (CC BY-NC-ND) chosen for the reading. Materials to be
      built in a dark, Poe-gothic style synced to the site (crows / gothic touches).
      Old single-lesson draft + its PDFs removed — rebuilding from the new plan.

## Not started (stub pages, "Content coming soon")

- [ ] Blind Drawing
- [ ] Conversation Cards
- [ ] Escape Rooms
- [ ] Exit Ticket
- [ ] Flipped Classroom
- [ ] Horoscope
- [ ] How It's Made
- [ ] Interview with a Monster
- [ ] National Geographic 101
- [ ] National Geographic Voices
- [ ] Paper Plane
- [ ] The FableCottage (short-story lessons that use the site — tool page itself is done)
- [ ] Sherlock Holmes Riddles
- [ ] Ted-Ed
- [ ] TikTokTut
