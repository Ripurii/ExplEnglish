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

- [x] British Tapestry
- [x] Motivation Sheet
- [x] BBBB-method — A1 tool page: description, full-width poster, lesson goals +
      downloadable poster PDF with poster-sized printing instructions
- [x] Edgar Allan Poe Bingo
  - [x] 7 texts x 20 questions (6 stories + Annabel Lee) in `_data/poe_bingo.yml`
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
  - [ ] Banners
    - [ ] Replace auto-generated with hand crops — 1600x500 (3.2:1), subject
          centred, no text; reuse `01-castle.jpg` ... `18-owl.jpg`
    - [ ] `02/03/04/08/09/18` are night-sky composites — give hand crops their own background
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
  - [ ] Known issue: a few booklet glossaries (word bank) have a mojibake character where "é"/"ï" should be in Dutch/loan words — e.g. "reli�f" (relief), "effici�nt" (efficiënt), "hygi�ne" (hygiëne). Encoding glitch baked into the source PDFs; cosmetic. Fix needs regenerating the PDFs (can't edit in place — pymupdf still blocked). Seen in Typewriters, Black Hawk, Origins of Pubs; worth a quick grep across the rest when regenerating.

## Not started (stub pages, "Content coming soon")

- [ ] Actionbound
- [ ] Blind Drawing
- [ ] Blooket
- [ ] Conversation Cards
- [ ] EDpuzzle
- [ ] ELLLO
- [ ] Escape Rooms
- [ ] Exit Ticket
- [ ] Flipped Classroom
- [ ] Horoscope
- [ ] How It's Made
- [ ] Interview with a Monster
- [ ] National Geographic 101
- [ ] National Geographic Voices
- [ ] Paper Plane
- [ ] The FableCottage (short stories)
- [ ] Sherlock Holmes Riddles
- [ ] Simon Says
- [ ] Ted-Ed
- [ ] The Noun Project
- [ ] TikTokTut
- [ ] Tongue Twisters
