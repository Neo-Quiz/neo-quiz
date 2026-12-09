# Changelog

All notable changes to the Neo Quiz desktop app are listed here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the version numbers follow [Semantic Versioning](https://semver.org/):
a **major** version breaks something you rely on (quiz format, review log,
settings location), a **minor** version adds or changes something you can
see, a **patch** version only fixes what a previous version already promised.

`git ship` reads the `[Unreleased]` section to pick the next number, and
refuses to ship when it is empty. Each GitHub release carries its section as
release notes.

## [Unreleased]

## [1.21.35] - 2026-12-09

### Fixed
- A small Moodle file already downloaded no longer shows as missing or failed

## [1.21.34] - 2026-12-09

### Fixed
- A JSON file of a Moodle course now downloads instead of failing every time

## [1.21.33] - 2026-12-05

### Added
- The list of assignments to hand in is also written to `moodle-devoirs.json` in the app's data folder, for local tools

## [1.21.32] - 2026-10-28

### Fixed
- The open AI work no longer blinks while the model reasons

## [1.21.31] - 2026-10-28

### Added
- A running AI turn shows how many tokens it has produced, so a long silent reasoning visibly moves

### Fixed
- The pointer is an arrow again over scrollbars, including the AI composer's

## [1.21.30] - 2026-10-27

### Changed
- A Learn now fits about one hour: a map of the course first, one notion per step, numbers before symbols, the lab's code explained line by line, and what the class will add at the end

## [1.21.29] - 2026-10-27

### Changed
- Show the synced folder under its own name, and rename it on the phone when the computers renamed theirs

## [1.21.28] - 2026-10-27

### Fixed
- Refuse to start sync on a pinned folder that was renamed or moved, instead of recreating it empty and sharing it

## [1.21.27] - 2026-10-26

### Added

- Python blocks run in a real Python on your PC: fast, with every course library (such as PyTorch), downloaded the first time you need it.
- A warning appears before each run, showing the code, with "Don't show again for this quiz".
- On the phone, Python blocks run on your PC; the first time, your PC asks you to allow that phone, and only that phone can then ask.
- Settings list the devices allowed or refused to run Python on your PC, each one removable.
- A running Python block can be stopped.
- Settings list the Python libraries you use with their size and let you uninstall them.

### Changed

- "Run online" is gone for Python blocks.

## [1.21.26] - 2026-10-21

### Fixed

- Formulas can be selected along with the text around them, highlighted as one block, and copying them gives their LaTeX (`$…$`).
- Generated code blocks carry their own imports, so running one no longer fails on a name defined elsewhere.
- Opening or resuming a long quiz is faster (about a third less waiting).
- "Run online" says the code is copied and where to paste it in the notebook.

## [1.21.25] - 2026-10-21

### Changed

- The questions asked before a generation end with a review of your answers: nothing starts until you submit them, and a click on an answer changes it.

## [1.21.24] - 2026-10-21

### Changed

- On the phone, every button, card, row, tab, menu item and answer reacts the instant it is touched and settles back smoothly; folding sections and menus open and close with motion, and the bottom bar ripple no longer sparkles.
- Phone settings rows share one look: an icon, the label with its value under it, and a chevron; the wallpaper sliders get their own rows, the language rows line up with the others, and Languages no longer sits under a double gap.
- On the phone, a folder's three progress counts sit side by side, and a long quiz title wraps to two lines before it is cut, on the quiz page, on Home and on folder cards.
- On a tablet or a narrow window, folders show two per row instead of one, and a long folder name wraps to two lines.
- The Set up your test window starts with a flat button, like every other window, and so does the unanswered questions window shown when handing in a Test, with the same plain dimmed backdrop.
- Test results put « Restart » before « Delete these results », and every button uses the app font instead of Arial.

### Fixed

- Classify newly created empty folders by their real modification date in Recent folders.
- Fix folder progress, course rows, planning and home bars ignoring unfinished quiz sessions.
- A fill-in blank written inside inline code shows as a blank instead of two boxes and its number.
- The bin of a document row shows on touch screens instead of staying invisible yet tappable.
- On a narrow phone, a quiz card's counts wrap between items instead of breaking inside each one.
- Four editor and usage labels left in English in the French interface are translated, and the French interface now says « tu » everywhere instead of mixing it with « vous ».
- Android Back closes an open action menu or picker before leaving the folder, closing the window beneath it or exiting the app.
- On the phone, a code block in a reading stays inside its card instead of running past its left edge.
- On a touch screen, the hint under a reading's flip cards says to tap a card instead of clicking or pressing Enter.
- On the phone, folder cards and question cards size to their content instead of leaving an empty band, and Home quick actions show two lines of description.
- A question mark, colon or closing quote never wraps alone onto its own line.
- On the phone, a formula with limits or a fraction is no longer clipped or nudged up and down by a finger, and the last line of a question card no longer fades out.

## [1.21.23] - 2026-10-21

### Fixed

- Dropdowns get back their field look (background, border, font, rounded corners), lost in 1.21.22.

## [1.21.22] - 2026-10-20

### Fixed

- The Explain panel shows the Antigravity model in its composer, without a stray effort button, and the usage line under it keeps to that model from the first opening.

## [1.21.21] - 2026-10-20

### Changed

- A Learn never asks a question before its lesson: a generated Learn has none, and in an older one such a question comes after the reading again.

## [1.21.20] - 2026-10-20

### Changed

- "Report a bug" opens an issue with nothing to fill in: you just describe the problem, and the app and Windows versions are added at the bottom.
- Interactive pages sit on their own background, with their title at the top left and their ⋯ menu inside the frame, so you see what each page is for.
- The Copy button of a page's source is the same icon button as every other code block.
- Generated interactive pages are smaller and laid out across the width, and the AI picks the best form for each notion among all of them (one control and its effect, two cases compared, steps, sorting, reveal, predict then see, timeline, diagram...).
- Quotes written as a quote callout (`> [!quote]`) show centred in italics with their author under them, and generated Learns may end a reading with a real quote that sums it up.
- A quiz card's menu is shorter: Questions, Subject, Rename and Duplicate now sit under Edit.
- In a Learn, a question asked before a step's reading now opens the step's page instead of sitting under the reading that answers it.

### Fixed

- An explanation that names wrong options by their letter now uses the letters shown on screen, which are shuffled; in a multiple choice, which shows no letters, it names the options by their words.
- A right answer you did not tick in a multiple choice shows an empty dashed box, no longer one that looks ticked.
- A long line of code in an interactive page wraps instead of pushing the page sideways on a phone.
- After rating a flashcard, the verdict you gave stays bright and only the other one fades.

## [1.21.19] - 2026-10-19

### Fixed

- An update no longer stays stuck downloading, or goes unnoticed, after the connection drops or the PC wakes from sleep: a silent download stops after a minute and starts again two minutes later. Update steps are now kept in `updater.log` in the app's logs folder.

## [1.21.18] - 2026-10-19

### Fixed

- An interactive diagram sized by its window no longer makes its frame grow on its own, which drifted the Explain panel's scrollbar.
- Interactive diagrams in an Explain answer sit on a solid background, readable over the wallpaper.

## [1.21.17] - 2026-10-19

### Added

- A flashcard has an optional "Your answer" field under it: write your answer before turning the card (Enter turns it), and the turned card shows it above the ratings. The card still turns without it, and the verdict stays yours.

### Fixed

- The "Thinking…" line of the Explain panel fades in and carries a moving sheen while the answer is being prepared.

## [1.21.16] - 2026-10-19

### Fixed

- A generated quiz is never named after its file ("cours1", "cours1_linear_fit"): when the model gives no real title, it is asked for the title alone, and the last-resort name reads underscores as spaces.

## [1.21.15] - 2026-10-18

### Added

- The composer accepts .html and .htm pages (course sites): the page is turned into plain text, keeping headings, lists, code blocks, tables and picture descriptions, without ever running it. Other unsupported types are still refused with the same message.
- "Report a bug" in the application menu opens a new GitHub issue prefilled with the app and Windows versions and the headings What happened, Steps to reproduce and Expected.
- A toast at the bottom right announces a new version once it is downloaded (or waits for a click on a metered connection), with a Restart and update (or Download) button and a close button that hides it for that version until the next launch.

### Changed

- A folder's subject can be changed in Edit folder, and a quiz's subject in its menu, each with a searchable list. Automatic keeps the deduced subject. The quiz's choice wins over its folder's, which wins over the folder name and the title; cards, the subject filter and the gallery all follow that order.

- Generated quiz cards get a full cover in the subject's own colour, with a giant ghost emblem and a crisp tile. Only languages and tools keep a logo; every field shows a clean icon instead of a company logo or an emoji. The date in a card footer is never cut.

- Picking a model, an effort level or an agent mode in the Generate or Explain composer now returns the focus to the text field, ready to type.
- Neutral, professional placeholders in the Explain composer, the clarification answer field and the written answer fields; the Explain icon keeps its colour logo and the window drops its title.
- The Explain window composer now takes the focus on a single click anywhere on its card, shows the same hover and active contour as the Generate page, and the field is focused as the window opens.
- On narrow windows the Generate composer row and the bottom bar now fit 360 to 430 px: the agent mode chip shows its icon only and the model labels ellipsize, and the five tabs share the width.
- When the AI creates a new folder for a generated quiz it also picks the folder's icon from the app's list (an existing folder keeps its own icon).
- The Generate composer no longer shows a subject chip or picker: the AI now picks the quiz's subject itself, in the short call that already decides Learn or Test and the folder.
- Generated quizzes gallery: each card shows the subject's colour logo large on a tinted gradient with a dotted pattern, General has its own illustration, every quiz shows a subject (General by default) and a new quiz stores the AI-picked subject in its note.
- Folding and unfolding a model group in the usage popover now animates: smooth height, fading content, turning chevron, and the bars fill from zero.
- The usage popover folds the model groups you are not using (click a title to unfold), the line under the composer shows the group title on its own line, and both follow a model change at once.
- The AI chat follows claude.ai: a pulsing dot before the first token, a rotating phrase while the model thinks and a grey one-line summary once done, a queued message with "Send now", the new message scrolled to the top, "Retry", and a compact result card (one row, the whole card opens the quiz) with the same subject tile as the gallery covers.

### Fixed

- Answering "one quiz" to the "how many quizzes?" question now makes one quiz over all the attached documents, even when the AI forgot to mark the question: the answer is read by its words ("Un seul Learn", "1 quiz", "Auto").
- A quiz made from attached documents is named after the title the AI wrote for it, not after the attachment's file name ("Cours 1 - Regression lineaire et descente de gradient", not "cours1"). The file name stays the quiz's source.
- The work of an Antigravity CLI run now shows what the model writes (the quiz progress and "Wrote N lines"), as for Claude Code and Codex.
- A request that says how many questions it wants ("5 questions", "cinq QCM", "une seule question", "20 questions max") now gets exactly that many, in a Learn too, and the AI no longer asks "how many questions?" with an Auto default that overrode it.
- A generation stopped with Stop keeps its work: the request still shows what the AI had done (tools, reasoning, the text written so far), marked as stopped, instead of only "Stopped". Every AI run (Antigravity CLI, Claude Code, Ollama models run in Claude Code, Codex) now keeps its raw output on the PC with the same size limit as live sessions.
- Reloading the window during a generation no longer starts the calls that had already ended over again: the reloaded window gets their results at once and reattaches to the call still running.
- A Claude Code answer that had to be corrected, or asked once more, no longer reuses the name of a call that already ended.
- A folder's Moodle course links now appear even when the Moodle window was never opened: the course is looked up on demand and every declared folder is refreshed at start, so the note reaches the phone.
- Sync no longer stays stopped after Syncthing exits twice: it is relaunched with growing delays (2 s, 5 s, 15 s, 1 min, then every 5 min) for as long as sync is on, and meanwhile the Sync page keeps your devices listed as not connected instead of showing sync as off. On Android a launch that fails is retried the same way, a network change or opening the app retries at once, the pinned listen port is checked before Syncthing starts (it was tested after, so the app's own listener made every restart fall back to a random port), and Syncthing's output is kept in a bounded private log shown by the Sync page's log dialog when Syncthing is not answering.
- The running header of an AI answer no longer blinks and can be clicked or hovered while it updates: a repaint of the conversation kept replacing its nodes, which dropped the hover and press and restarted its shine.

## [1.21.14] - 2026-10-17

### Changed

- AI providers launched from this PC run exactly as in a terminal: your own settings, hooks, skills and MCP servers load, and only the agent mode you pick applies; no trust question any more. Requests from another device stay without tools.
- Every AI provider shows its usage under the composer and in the Accounts settings: Antigravity CLI per model group, Ollama its monthly credits.
- The agent mode chip shows for Antigravity CLI and Ollama too.
- Antigravity CLI and Ollama run as agents in a trusted folder, with the same four modes as Claude Code and Codex; Ollama models run inside Claude Code.
- The work of Antigravity CLI (files read and written, commands) shows like that of Claude Code and Codex.
- Antigravity CLI usage shows in the Accounts settings like Claude Code and Codex, per model group, without opening a terminal.
- The AI page answers a greeting or a question in plain conversation and offers your folders; the AI picks Learn or Test itself.
- No more Generated folder: the AI files each quiz in the right course folder, or offers new folder names to pick from; the composer's folder picker is gone.

## [1.21.13] - 2026-10-17

### Changed

- New Moodle lectures no longer get a Learn automatically, for now; its settings left the Moodle page.

## [1.21.12] - 2026-10-17

### Changed

- Folder cards show their subject under the name, in place of the teaching unit.

## [1.21.11] - 2026-10-17

### Changed

- Gallery and folder cards show their subject at the bottom right; gallery illustrations sit on the card at a smaller size.

## [1.21.10] - 2026-10-17

### Changed

- The gallery of generated quizzes has tabs (All, Learn, Test) and a search field, and each card shows a small illustration of its subject (code, maths, networks, security...).

## [1.21.9] - 2026-10-17

### Changed

- "Generated quizzes" in the AI page opens a gallery of the generated quizzes right there, like claude.ai's Artifacts: one card per quiz, newest first, with its kind, what it holds and when it changed.

### Changed

- The Folders page no longer has a "Generated quizzes" button on a computer: the AI page opens that folder from its side column.

### Changed

- "Stop syncing" in a Moodle module says what it does beside it.

## [1.21.8] - 2026-10-17

### Fixed

- A link of a Moodle course opens its own address directly, without asking to sign in to Moodle first.

## [1.21.7] - 2026-10-17

### Changed

- A Moodle link shows its whole address, https:// included.

## [1.21.6] - 2026-10-17

### Changed

- Dates written in figures (a Moodle file's date, a session's time) follow the regional format of Windows, not the language of the app.

### Changed

- A PDF in a Moodle module sits in the same tinted square as the other icons.

## [1.21.5] - 2026-10-17

### Changed

- In a Moodle module, the whole row is the button: a downloaded file opens, a missing one downloads, a forum or a link opens in the browser; no more "Open" button, and every row reacts the same on hover.

## [1.21.4] - 2026-10-17

### Changed

- Each kind of Moodle activity has its own colour, and the links and pages that open read as live rows.
- "Stop following" a Moodle module is now "Stop syncing" (and "Sync again").

## [1.21.3] - 2026-10-17

### Fixed

- The output folder menu no longer opens by itself behind the Moodle window, and it really shows only 6 folders until you search.

## [1.21.2] - 2026-10-17

### Changed

- A Moodle module page lists every session of the timetable behind its hours (day, time, length, kind, exams marked, long gaps named), so a wrong total or a hole in the school timetable shows.
- The output folder menu lists the 6 most recently changed folders (a PDF added counts); search finds the others.
- A hidden download button no longer leaves an empty pill in the Moodle window.

## [1.21.1] - 2026-10-17

### Changed

- The Explain chat shows the agent mode chip (Full access...) like the AI page, and an open quiz reloads by itself, where you are, when the AI edits its note.
- Folder cards and the "Move to" menu no longer show a vault logo.

### Changed

- The output folder menu of the AI page has a search field and scrolls, shows each folder's school year instead of the root's name, and no longer lists the sub-folders of a course.

## [1.21.0] - 2026-10-17

### Changed

- A folder card shows when the folder was last modified instead of its path.
- The Moodle window shows its "Download" button only when there is something to download, and each module icon lines up with its code.
- The links of a Moodle course show their address in the Moodle window, and land in the Links tab of the matching folder (in a "Liens Moodle.md" note the AI working in the folder can read).

## [1.20.123] - 2026-10-17

### Changed

- The Moodle window opens at once when its modules were checked less than 3 hours ago, and its header says how often they are checked.

## [1.20.122] - 2026-10-17

### Changed

- Neo Quiz asks the school's Moodle far less often: what it said about a module is reused for 3 hours, even after a restart, and the automatic sync no longer runs at a start that follows another one by less than an hour. Refresh (F5) still asks right away.
- A Moodle module shows when it was last checked instead of "up to date".
- An exam of a Moodle module is a small pill at the end of its line; its date shows when you hover it.

## [1.20.121] - 2026-10-17

### Changed

- The hours of a Moodle module no longer count its exam sessions: their dates show apart ("exam on Thursday, December 10"), with the date the module runs until.

## [1.20.120] - 2026-10-17

### Changed

- A module you star in the Moodle window becomes a folder of the Folders page at once (created if Moodle has not made it yet).
- Folders whose module is over (its last session is past, says your timetable) move to an "Ended" section at the bottom of the Folders page.
- Explain pages draw what each element holds at the first step, and explain a technical English term where it first appears.

## [1.20.119] - 2026-10-17

### Changed

- Explain pages are now built in numbered steps you go through (Previous, Next), then end with one question, instead of asking you to choose before anything is shown.
- A finished Moodle module shows the date of its last session ("Ended Wednesday, October 14").
- The chats of the AI page and the Moodle window no longer show a system tooltip on hover.

## [1.20.118] - 2026-10-17

### Added

- Link your school timetable (an ICS calendar link) in Settings, Moodle: each module of the Moodle window then shows its hours and sessions under its name. Sessions already past stay counted, even when the timetable stops listing them.

### Changed

- A download in progress fills its row in the app menu like a progress bar instead of looking like a button.
- The Moodle window no longer has a "Course link" button.
- A Moodle module shows its short code and name as its title, and its forums, links and pages open on Moodle in your browser with one click.
- "Exclude" in a Moodle module is now "Stop following".
- The Moodle window checks three modules at a time and skips the modules whose last session is over (marked Ended); a favourite is always checked.
- Refresh in the Moodle window is now a button beside the year filter, and F5 refreshes too.
- The Moodle window opens at its full size with a spinner while the courses load.
- A PDF shows the same red PDF icon everywhere in the app.

## [1.20.117] - 2026-10-17

### Fixed

- Moodle favourites, hidden and added courses and ignored assignments are now the same on every computer that syncs your Neo Quiz folder: the latest change wins.

## [1.20.116] - 2026-10-16

### Changed

- A downloaded update no longer installs itself when you close Neo Quiz: it waits until you click Install.

## [1.20.115] - 2026-10-16

### Added

- A Learn is generated for each new Moodle lecture, within the usage limits you set (Settings › Moodle › New lectures).

### Fixed

- Edit folder keeps the label of Manage exams on a phone, instead of showing only its icon.
- Move to offers every folder of the list, empty ones included, whatever the page the card menu was opened from.

### Changed

- Generated Learns teach the lecture from zero at its own depth (its length comes from the folder's class sessions), define each term where it first appears, explain why each wrong answer is wrong, and open with what you need to know first when the lecture assumes it.

## [1.20.114] - 2026-10-16

### Added

- A folder can be hidden from the list (⋯ menu > Hide from list): it moves to a Hidden section at the bottom of My quizzes, leaves Home, and its reviews are paused while it is hidden. Show in list brings it back on every synced device. Hiding replaces archiving: folders archived before are hidden once, on each device.
- A folder's ⋯ menu > Move to also offers the folders of its own place (and the place itself, for a folder inside another one). Settings > Moodle > Sync has an Organise by school year button: it moves each course folder into its year folder (B1, B2…) in one go, with its review history, stats, exams and settings, and updates the links of Dashboard.md.
- Every quiz shows its estimated time (for example "≈ 35 min") on its card and at the top of its page, and each Learn / Test section of a folder shows the total.
- Edit folder has a Class sessions part: the number of sessions, the length of one and how many per week. The folder page shows them under its title, for example "6 sessions of 5 h · 1 per week · 30 h", synced to every device.

### Changed

- Moodle now has a button in the sidebar above Settings (it can be hidden in Settings > Moodle), and the Moodle button of My quizzes is gone.
- Settings > Moodle is reorganised into Account, Sync and Display, with a Sync now button.
- Moodle finds a course inside a year folder (B2 2026-2027…), and creates a new course in its year folder.

### Fixed

- Editing a folder (name, colour, icon, class sessions) no longer writes its course unit: a unit set on another device is no longer reset by a later edit here.

## [1.20.113] - 2026-10-14

### Added

- Typing / in the AI page lists commands: /clear starts a new conversation, /model picks the model, /resume finds a past conversation.
- With Claude Code, the / menu also lists its commands and skills; one sent from the AI page runs as is in the conversation.

### Fixed

- An Explain answer no longer says which model worked twice.

## [1.20.112] - 2026-10-14

### Changed

- The Generate page is now called AI.
- Explain now runs Claude Code and Codex as agents in the quiz's folder, like generation, and shows their reasoning and tools above the answer.
- Explain conversations are saved: closing and reopening a quiz keeps them.
- Explain keeps one conversation per quiz and always knows which slide you are on.
- Explain conversations are listed in the AI page, where they can be continued.
- Readings in a Learn read as flowing paragraphs, without a numbered list.
- Each reading of a Learn opens with its step number, the same as its bead.
- A reading may now go past its usual length when its notion needs it; several notions in one step become separate parts.
- New Learns and Explain answers teach each notion from a runnable example and what it prints, then what changes without it, and never through a notion not yet seen.

### Fixed

- The Explain window no longer pulls you back down while you scroll up during an answer, and earlier answers no longer jump.
- The number of missed questions on a Learn step bead sits in its corner again, instead of over the step number.
- Answering "how many quizzes" before a generation over several documents is no longer ignored: "Auto" made one quiz per document and the answer was refused.

## [1.20.111] - 2026-10-14

### Changed

- New interactive pages colour their buttons like code and keep pairing colours only to link two places on screen.

## [1.20.110] - 2026-10-14

### Changed

- Interactive pages no longer sit in a bordered box: they blend into the reading.

## [1.20.109] - 2026-10-14

### Changed

- Code between backticks is coloured everywhere in a quiz, whatever its language.
- An interactive page sits right under the step of the reading that holds its code, and new pages no longer repeat that code.

## [1.20.108] - 2026-10-14

### Changed

- A Learn reading uses the whole width of its card instead of a narrow column.

## [1.20.107] - 2026-10-14

### Changed

- The folded objectives of a Learn look like a callout: tinted fill, thin outline, coloured bar and bold coloured title with its icon.

## [1.20.106] - 2026-10-14

### Changed

- The quiz player shows its source files as one pill next to the title, listing them on hover with their file-type icons, which leaves more room for the quiz.
- A Learn's objectives open folded on its first page.

### Changed

- Interactive pages colour every piece of code they hold, in any language, and new Learns lay them out without an outer frame, one list element per line.

## [1.20.105] - 2026-10-14

### Fixed

- A generation on the "Opus" model no longer reports a false safeguard fallback when Claude Code answers with Opus 5.5.

### Changed

- Interactive Learn pages colour their code like the course's code blocks, colour-code what belongs together, and show a list one element per line.

## [1.20.104] - 2026-10-14

### Fixed

- Requests already sent no longer repeat your answers to the AI's questions under them either: the question card is the only place they show.

## [1.20.103] - 2026-10-14

### Changed

- The AI's question card takes the same quiet tint as your request bubbles, without a border.

## [1.20.102] - 2026-10-14

### Changed

- Your requests on the Generate page show as compact bubbles on the right, without a border, in a tint close to the background.

## [1.20.101] - 2026-10-14

### Fixed

- A generation still running shows its work line with a moving shine, so it no longer looks finished.
- The model logo of the work line sits level with its text.
- Your answers to the AI's questions no longer show twice: once under your request and once in the question card.

## [1.20.100] - 2026-10-14

### Fixed

- A generation no longer runs a personal Claude Code skill of yours (such as a course-notes skill) on top of its own instructions.

## [1.20.99] - 2026-10-14

### Changed

- In the AI work view, a command and its output show in one terminal block.

## [1.20.98] - 2026-10-14

### Changed

- Hovering the AI work line highlights only its text, not the whole row.

## [1.20.97] - 2026-10-14

### Fixed

- While the AI prepares its questions, the attached PDFs keep their thumbnails instead of a bare "PDF" tag.

## [1.20.96] - 2026-10-14

### Changed

- With several documents, the AI simply asks how many quizzes to make (Auto, 1, 2, 3 or a number you type); two quizzes or more share the material of all the documents by theme instead of one quiz per document.

## [1.20.95] - 2026-10-14

### Changed

- The "One quiz" button under attached documents is gone: with several documents, the AI asks whether to make one quiz per document or a single one.
- The AI's question card has a cleaner look: numbers in small discs, a discreet "Recommended" tag and a real text field.

### Fixed

- Typing an answer of your own in the AI's question card no longer closes it as if Enter had been pressed.

## [1.20.94] - 2026-10-14

### Changed

- The current bead is now larger instead of ringed.

## [1.20.93] - 2026-10-14

### Fixed

- The current bead carries a ring, so the step you are on stands out even when every bead is green.

## [1.20.92] - 2026-10-14

### Changed

- Most Learn readings now come with an interactive page to act on the course, and step pages no longer change colour.

### Fixed

- Key-point cards of a reading keep the same height in a row, without a square frame around them.

## [1.20.91] - 2026-10-14

### Added

- Learn readings open on a hook (an analogy, a story, a picture or a memory trick), and their key points are cards to recall before flipping.
- Each Learn step has its own colour, and a Learn's objectives open it and close its summary.
- A Learn's summary ends on a mind map of its steps, whose key points stay hidden until you recall them.
- After 25 minutes of a Learn, a short pause is suggested.

## [1.20.90] - 2026-10-13

### Changed

- Every generated question gets a short title naming the notion it tests.

### Fixed

- A Learn shows its review questions as multiple choice again, never as "Show the answer" cards.

## [1.20.89] - 2026-10-12

### Added

- Generate asks how many questions you want (and how many quizzes for several documents), with Auto recommended.
- When Claude's safeguards cut an answer, the request is retried on its own with the fallback model (Opus 4.8 for a cyber topic), shown in orange with the safeguard details.

### Changed

- The AI decides between a Learn and a Test from your request, and only asks when it is unclear.
- The subject is chosen by clicking the detected-subject badge; the composer options button is gone.
- The AI work line reads "Opus 5.5 worked for 0:50" with the provider logo, stays folded until clicked, and shows the tool rows and a faded preview of long output.
- Folder suggestions follow the detected subject and only appear when no folder is chosen yet.
- Question beads show the result by their color alone, without tick or cross marks.

### Fixed

- A quiz containing a code example in one of its texts no longer spills out of its block in the AI work.
- The AI work line no longer flickers and can be clicked while a quiz is being written.

## [1.20.88] - 2026-10-12

### Fixed

- A generated quiz whose array was missing its opening bracket is now read instead of failing.

## [1.20.87] - 2026-10-12

### Added

- The link neo-quiz://moodle opens the app on its Moodle page.

## [1.20.86] - 2026-10-12

### Added

- Neo Quiz starts with Windows and keeps syncing from the notification area; the close button hides it, Quit is in the icon's menu.

### Changed

- Updates install silently while the window is hidden.

### Fixed

- The configuration folder of a note-taking app opened on the synced folder now stays on each device.

## [1.20.85] - 2026-10-11

### Changed

- The phone's model picker keeps its provider rail on the left and gains a "Search models" field above the list.

### Fixed

- The phone's model picker no longer closes right after the first tap on the pill.
- The phone lists each PC once in "Choose a device", even when test copies of the app published it under new ids.

## [1.20.84] - 2026-10-11

### Added

- Claude Code and Codex now run as live sessions: write while they work, approve their actions, and see everything they do, kept on this PC.
- The phone composer shows the model as a pill with the provider logo; tapping it opens a provider and model picker, like MonoCode.

### Fixed

- The "Trust this folder?" question no longer draws a double outline around Trust.
- The "scroll to the latest message" button no longer turns see-through on hover.

## [1.20.83] - 2026-10-10

### Fixed

- A request run on this PC just says "Stopped", "Done" or "Failed", without "on DESKTOP-… (this device)".
- Once a chat has a message, its folder can no longer be changed from the composer: the AI keeps working in it, and another folder is a new chat.
- Trusting a folder for the AI is asked in the app's own dark window instead of a light Windows box with its system sound.
- A document attached to a sent message opens its preview when clicked.
- The trust question comes as soon as a message is sent, not after the clarifying question, and the account buttons of the usage window show at once.

### Changed

- The @ picker starts from the quiz's folder, ranks files by how well their name matches, opens folders in place and hides the app's own folders.
- Every subject in the subject menu now shows the colour logo of a reference tool of its field (Cisco, Linux, GeoGebra, PostgreSQL…) instead of a plain icon.
- The @ picker shows VS Code's file icons and cuts long names in the middle, so the file type always shows.

## [1.20.82] - 2026-10-10

### Changed

- A follow-up to Claude Code or Codex no longer sends the earlier documents again: the AI opens them itself in the folder, which saves usage. Ollama and Antigravity still get them.

## [1.20.81] - 2026-10-10

### Fixed

- The "Trust this folder?" window now says what trusting allows: Claude Code and Codex can edit files and run commands there. Folders trusted under the old read-only wording are asked again.

## [1.20.80] - 2026-10-10

### Added

- Claude Code and Codex now work for real in the quiz folder you trusted, as in a terminal opened there: a new chip next to the model picks Supervised (read only), Auto-accept edits, Auto or Full access (the default).

### Changed

- Everything the AI did is shown open under its message and summed up like "Explored the project · Ran 6 tools" or "Ran a command · Edited notes.md", for Codex as well as Claude Code.

## [1.20.79] - 2026-10-10

### Fixed

- A follow-up such as "redo this quiz" in a chat reopened after a restart attaches the earlier documents again, instead of leaving without them.

## [1.20.78] - 2026-10-10

### Fixed

- A generated Learn no longer turns one lecture into dozens of steps: it holds at most 10 steps, with two questions and one flashcard each.
- The readings of a generated Learn take the style that fits each notion again (explorable page, structured course, annotated diagram) instead of all coming out as the same list of steps.

## [1.20.77] - 2026-10-10

### Changed

- The Explain panel can be widened until the quiz is 360 px wide, with a clearer handle, the Windows resize cursor, double-click to reset and keyboard arrows.

## [1.20.76] - 2026-10-10

### Added

- Explain panel: paste a screenshot with Ctrl+V, attach files with the + button, name a file with @.

### Fixed

- The Explain panel shows its send arrow again, and its stop button while an answer is written.
- Leaving a quiz closes its Explain panel.
- Explain answers and interactive pages draw symbols instead of typing them, and no longer put a token on a class diagram.

## [1.20.75] - 2026-10-10

### Fixed

- The "Updating Neo Quiz" window can be minimised again: a click on its Minimise button dragged the window instead.

## [1.20.74] - 2026-10-10

### Changed

- Claude Code and Codex update silently: the logo menu only shows them when an update needs a click (metered connection or a failure).

## [1.20.73] - 2026-10-10

### Changed

- Claude Code and Codex now update themselves in the background when a new version is out, even during a generation; the logo menu shows the update while it runs, and asks for a click on a metered connection or after a failure.

## [1.20.72] - 2026-10-10

### Fixed

- An update that restarts the app on its previous version now says so in the logo menu ("Update did not finish, try again") instead of looping silently.
- The Moodle window opens right away: the module list no longer waits for every module's assignments, which now fill the banner a moment later.
- Opening the Moodle window from Settings keeps Settings open underneath; Escape closes only the window on top.

### Changed

- An update removes the previous version before installing the new one again, so a version can no longer be left half replaced.
- Folders and the Moodle window share one default colour per kind of module code (XTI, XCS, XMUT…), in the palette of the former Moodle plugin; a colour you chose still wins.
- In the Moodle window, each module gets the icon its name suggests, and no icon when nothing matches.

## [1.20.71] - 2026-10-10

### Changed

- Updates now live in the menu of the Neo Quiz logo: it shows the download, then installs the new version; a dot on the logo says one is on the way. The update button at the bottom of the sidebar is gone.

## [1.20.70] - 2026-10-10

### Fixed

- An update no longer stalls near 80 % and restarts the app on the previous version: the update window's progress bar kept a file of the app open, so it could not be replaced.

## [1.20.69] - 2026-10-10

### Added

- The plan usage popover can sign out of Claude Code or Codex, switch account, and sign in again through the browser.

### Changed

- Long Claude Code generations no longer stop at 32,000 output tokens, and an answer that is not a quiz now says why or shows how it starts.
- A quiz page no longer shows the Learn / Test switch; each quiz opens from its own card.
- The plan usage block and its popover can no longer be selected like text.
- Each quiz of a course has its own card in Folder and My quizzes, with a single Delete action; the card date shows the year, in full or short on a phone.
- Interface text (labels, buttons, chips, placeholders) is no longer selectable; a detected programming language shows its own logo.

## [1.20.68] - 2026-10-09

### Added

- Claude Code can now read and search the files of a quiz's folder itself, with read-only tools, once you trust that folder: Neo Quiz asks the first time, every file it reads or search it runs shows in a folded "AI work" block (refused steps included), and Settings › AI lists the trusted folders with Remove.

### Changed

- Backspace and Delete no longer remove the attachments of the composer; only their × button does.
- A request you sent and ran on this device no longer shows a "this device" origin line.
- An image from the web in a generated quiz now shows as a plain link and is never loaded; images from your folder still show.
- When Claude Code looks at attached pictures, it can read those pictures and nothing else.

### Fixed

- Quiz HTML could keep an event handler or a javascript: link nested inside a tag the sanitizer removes; such content is now cleaned too.

## [1.20.67] - 2026-10-09

### Changed

- The plan usage bars use claude.ai's colours: blue, amber from 75 % and red from 90 %, with a track tinted to match.

## [1.20.66] - 2026-10-09

### Fixed

- Opening and closing the AI chat now slides the quiz card smoothly instead of jumping to its new size.

## [1.20.65] - 2026-10-09

### Added

- The AI chat beside a quiz uses the Generate page's composer and usage line, and its popover no longer moves while its content loads. The AI button closes the chat when it is already open, on the desktop rail and on the phone icon.
- Rename and Duplicate a quiz from the "⋯" menu of its card. A rename keeps the type suffix of the note, refuses a name already taken in the folder, and keeps the review history, progress and saved session; a duplicate is a fresh copy named "(copy)", without any progress. Links to the quiz from other notes are not updated.
- A right click on a quiz card or a folder card opens its "⋯" menu.
- Interactive pages (readings and "Explain" answers) have a "⋯" menu at their top right: "View the code" shows the page source in a window with a Copy button, "Copy as image" copies the page as it is on screen, and "Download as HTML" saves its source. On Android, the page is shared as an .html file and "Copy as image" is not offered. The "View the code" link under the page is gone.
- The Codex usage popover lists your banked resets (title, description and time left, as Codex states them) and spends one after an explicit confirmation, then reads the limits again.
- A generation that hits the usage limit of Claude Code or Codex now pauses instead of failing: the line shows when it resumes by itself (the reset time plus 30 seconds, also after a restart), the other requests on the same provider wait, and you can resume now or cancel the resume.

### Changed

- The assistant opens as a split view beside the quiz: a logo button at the top right of the quiz card opens a card on the right of it, with the same glass and border, aligned on its top and bottom edges, sliding in on the quiz's own curve, the question under its header and the composer pinned to its bottom. The chat takes 38 % of the width (between 360 and 640 px) and its handle on the left edge resizes it; closing it gives the quiz the full width back. Fading edges show where a long question scrolls on. On a phone, the same logo icon opens the full-screen sheet.
- On a folder page, a quiz card shows its date next to its type pill, at the bottom; the line above keeps only the counts.
- Generated Learn readings favour interactive pages: explorable diagrams where you change a value and see what it means, symbol tables with each symbol drawn, and annotated diagrams, mixed when that helps.
- A finished quiz saves its results automatically, once per attempt (a "Retry saving" button appears only if the save fails). The results screen offers "Delete these results" instead, after a confirmation: the file goes to the trash and the attempt leaves the progress history. Deleting an attempt from a folder's progress also moves its results file to the trash.
- The plan usage block now shows a plain empty track at 0 %, sinks and rebounds on press, its popover bars fill in on opening, and the popover shows the account email of Claude Code and Codex under its title (never the plan), read at most every 10 minutes and only once the popover is opened.
- Spending a banked Codex reset now also asks in a native Windows dialog, which shows the reset's title and description, with Cancel as the default; at most one reset can be spent every 10 minutes.

### Fixed

- Interactive HTML pages (readings and "Explain" answers) now run on Android: the page is served from the app under its own restrictive policy instead of inheriting the app's, so clicks work and the frame height follows the content.
- Each request in a Generate chat now says who sent it and where it ran ("Sent from Xiaomi 13T Pro · Run on DESKTOP-1U89520 (this device)", with a phone, laptop or monitor icon) and its state there (waiting, running, done, stopped, failed with the reason); the chat list shows the sender device icon. A phone now sends its name with each request.
- A chime and a native notification when a quiz or an Explain answer is ready while the window is not in front, with a "Silent mode" switch in Settings (desktop).
- The installer no longer stops on "The installation could not continue": it names the cause (no Internet, a VPN, proxy or firewall blocking GitHub, with the VPN named when one is active, intercepted HTTPS, an altered download, a version still being published, GitHub down, a full disk, an antivirus blocking the installer, Windows refusing the setup, Neo Quiz still open), says what to do in one or two steps, and shows the technical details with a Copy button and the log file path. "Try again" resumes where it failed: a verified download is checked again but not fetched again, a network block is tested first and reported at once if still there, and a stalled connection now fails after 30 seconds instead of hanging.
- The assistant chat of a question can now improve the question itself when you ask (or when it finds a real error): rephrase the statement, fix an option or the right answer, improve the explanation or the hint. It shows a before/after, says plainly when the right answer changes, and writes nothing until you click "Apply to the question"; "Undo" restores the note exactly. When the right answer changes, your answer to that question is judged again and the question is marked to review.

## [1.20.64] - 2026-10-09

### Changed

- The plan usage under the composer (Generate and Explain) now stacks one bar per window with an "Updated ..." line, and opens a popover on click with each limit's share used, share remaining and time to reset. Reads are spaced at least 30 s apart for every block, back off after a rate-limit answer, and can be refreshed by hand from the popover.

## [1.20.63] - 2026-10-09

### Changed

- Explain is now a resizable side panel like claude.ai: the quiz stays visible and usable beside it, and on a phone it is a full-screen sheet that no longer overflows the screen.

## [1.20.62] - 2026-10-09

### Added

- Interactive pages: a Learn reading can carry a full HTML page (diagrams, symbol tables, sequence diagrams, mini quizzes, simulators) and the Explain chat can answer with one, shown in a sandboxed frame with no access to the app, the network or your files. The Explain window now looks like a modern chat: your messages in bubbles, full-width answers, a rounded composer.

## [1.20.61] - 2026-10-09

### Added

- PDF sources under a Learn's title: one chip per document its cards cite, which opens the PDF in a built-in viewer (lazy pages, zoom, page counter, selectable text); a reading's source line opens the PDF at its page. Works on PC and Android.

### Changed

- The Explain window answers like a tutor: it spots the likely reasoning error behind a wrong answer, explains step by step, says why each wrong option is wrong, cites the course with its page, shows the course picture it refers to (click to enlarge), and ends with a short check question. It knows how often you missed the question, and its answers are no longer cut at 1500 characters. The plan usage line replaces the gauge button under its composer, as on the Generate page.
- Readings no longer start with a giant drop cap letter.
- A generated Learn keeps every piece of the course in its readings, rephrased to be easier to understand rather than copied, and may add related knowledge when it helps.

### Fixed

- A quiz in progress is no longer overwritten by another device: snapshots are merged question by question after the last restart, so a Learn at 100 % no longer drops back when a phone reopens an old snapshot.
- Explain no longer keeps an empty course: a folder that lists nothing, or documents that give no text, is read again at the next message, and any unreadable file is logged with its path.
- The installer no longer gives up on a first run when the download hits a transient problem (connection reset, a release still being uploaded, a file Defender still holds): it re-reads the release information and retries a few times, never relaxing the integrity check, and its error messages now say to try again in a minute.

## [1.20.60] - 2026-10-09

### Added

- Reading cards of a Learn now have an "Explain" button. The chat can rewrite the card on request ("make it simpler", "add an example"): it shows a preview, and the card changes only when you click "Apply to the card", with an "Undo" to put the previous version back. Readings may also be about 50 % longer (up to 1800 characters).

## [1.20.59] - 2026-10-09

### Changed

- A quiz you already started now shows "Resume" instead of "Start the quiz" on its page, with a thin progress bar along the bottom of the button.
- The Generate page now shows your Claude Code or Codex plan usage right under the composer (5h and 7d windows with a coloured bar, the percentage and the time before reset), with no click needed.
- « Explain » is now a button on every answered question: the chat opens empty, already knows the question, your answer, the whole quiz and the course of its folder (notes, PDFs and pictures), and the old bar above the arrows is gone.

### Fixed

- An update no longer stalls near 80 % and restarts the app on the old version: the update window kept a file of the app open, so it could not be replaced.

## [1.20.58] - 2026-10-09

### Fixed

- In the picture viewer, « Real size » works on a picture shown larger than its own pixels, and the bar stays readable over a zoomed white picture.

## [1.20.57] - 2026-10-09

### Changed

- The picture viewer takes the look of a lightbox: blurred backdrop, rounded framed picture, close button on its corner, its name under it, and arrows (or ← →) to the other pictures of the same card; zoom stays one wheel or pinch away.

## [1.20.56] - 2026-10-09

### Changed

- A quiz picture opens in a full-window viewer: it grows out of its thumbnail, zooms with the wheel, a pinch or a double click, drags with momentum, and has a bar with the zoom level, fit, real size and close; Windows' own cursors.

- A wrong answer in a Learn no longer shows « Keep going »: the answer marked wrong and the explanation say it.

## [1.20.55] - 2026-10-09

### Added

- Several chats can generate at the same time; requests inside one chat still run one after the other.

### Fixed

- Updates install for real: the new version is written over the old one instead of uninstalling it first, the step that failed with « Failed to uninstall old application files ».

## [1.20.54] - 2026-10-09

### Added

- A quiz that cannot be read shows a card with the file's name and a button to open it, instead of disappearing.

### Changed

- The delete confirmations name the quiz or folder and say where it goes and how to get it back.

### Fixed

- An update no longer fails with « Failed to uninstall old application files »: the new version installs over the old one.
- On a phone, the device bubble no longer covers the text box, and the ⋯ button of an empty folder stays on the right.
- On a tablet in portrait, Settings keeps a margin on the right.
- A phone can ask a PC to switch to Claude Code at most twice an hour.

## [1.20.53] - 2026-10-09

### Fixed

- When several devices had a quiz in progress before syncing it, the most recent progress is kept, whichever device updated first.

## [1.20.52] - 2026-10-09

### Added

- Your progress in a quiz follows you between your devices: start a quiz on your phone, resume it on your PC where you stopped.

### Fixed

- On a phone, a picture opened full size fills the whole screen, with flat zoom buttons.

## [1.20.51] - 2026-10-08

### Added

- Tap a picture of a quiz to open it full size, then pinch, scroll or double-tap to zoom in and out.

### Changed

- In a Learn, a reading's picture sits inside the reading, under its title, instead of in a separate card above it.

## [1.20.50] - 2026-10-08

### Added

- A Learn generated from PDFs can show, on a reading, the diagram of the course page it explains, cut out of the page.

### Changed

- A generation no longer stops after 15 minutes: it runs until the model is done, and Stop ends it whenever you want.
- While Claude works, the working line changes its words every few seconds and shows how much it read and how long it has reasoned, on the PC and on a phone or tablet that sent the request.
- While a quiz is being written, its progress line estimates the time left.

### Fixed

- The effort chosen for Claude Code is now really applied to the generation.

## [1.20.49] - 2026-10-08

### Fixed

- In a Learn, the questions you got wrong come back only at the end, never in the middle of the quiz.
- A quiz card's ring shows the progress of a quiz you have started, not 0 % until you finish it.

## [1.20.48] - 2026-10-08

### Changed

- On tablets, Neo Quiz uses the desktop layout in landscape and portrait.

### Fixed

- The update window no longer stays above every other window, and says so when an update does not finish.
- "Delete folder" replaces "Delete module quizzes" in a folder's menu: the folder goes to the trash and its card no longer stays behind, empty.

## [1.20.47] - 2026-10-08

### Added

- From the phone, set your PC to Claude Code when it is on another provider.
- On the phone, pick the Claude Code model for requests sent to your PC; the PC icon shows a laptop or a desktop.
- A round "scroll to the latest message" button in the Generate conversation: it appears once you scroll up, shows typing dots while a generation runs and an arrow on hover.
- Switching conversation restores the provider and model last used in it.

### Changed

- On the phone, the clock follows the phone's 12/24-hour setting; the Time format option is gone.
- Folder pages list Learn quizzes, then Tests, each card showing its creation date.
- On the phone, the Generate page follows the Claude app layout, with the PC's status next to +.
- On the phone, the question editor is marked "Soon" and explains instead of opening.
- On a folder page, Learn and Test are separate cards; each shows its progress ring (not a play arrow) and a blue type chip.

### Fixed

- A new empty folder shows at once, even before the first quiz exists.

## [1.20.46] - 2026-10-08

### Added

- Your PC runs generations requested from your phone, and tells you when one starts.
- Phone requests run on the PC only with Claude or Ollama; with another provider the request fails with a clear message.

### Changed

- From the phone, send a generation request to your PC; the PC runs it and the phone notifies you when the quiz is ready.
- On the phone, generate through Claude, ChatGPT or another AI app: Neo Quiz shares the request, you paste the answer back and the quiz is created.

### Fixed

- On the phone, "Quiz deleted" no longer suggests Ctrl+Z.
- Undo after deleting both quizzes of a course no longer brings back earlier deletions.
- Deleting both quizzes of a course now removes its card at once.

## [1.20.45] - 2026-10-08

### Added
- Chats are now kept in the synced folder, so every device lists the chats of the others.
- A generation running on your PC shows its progress in the chat, on every device.

### Changed
- On the phone, Generate shows your chats and follows a generation running on the PC, and opens the quizzes it made.

### Fixed
- On Android, a quiz you delete (or create, rename, import) leaves or joins the list at once, instead of after leaving and reopening the app.
- A quiz you delete or move, and the question count after you edit a quiz, now update in the list at once on every device, even where the app has no file watcher.
- Deleting a quiz, moving it, taking a folder out of the app, opening a folder and saving a folder's name or colour now say so when they fail, instead of doing nothing.
- On Android, a shared folder opened with Neo Quiz from another app keeps its name, colour, icon and unit, like one imported from the Import button.
- Importing a single quiz now says "1 quiz ajouté" in French, not "1 quiz ajoutés".
- On Android, a folder's menu no longer offers "Open folder", which could never work on a phone.

## [1.20.44] - 2026-10-08

### Changed
- On a phone, a played quiz no longer shows the previous and next arrows: its question takes their room, and the swipe and the beads do the moving.
- On a phone, a played quiz starts its question closer to the status bar, the beads and the card, so more of each question shows at once.
- On a phone, a code block shrinks to fit its width (down to 11 px); a two-finger pinch sets the code size for every block, and the choice is remembered.

## [1.20.43] - 2026-10-07

### Changed
- On Android, a zip or a note opened or shared from another app (a file manager, Discord, mail) now offers Neo Quiz and imports it like the Import button does; the share sheet uses a dedicated, narrower file provider.
- The folder an import is written to first (`.import-*`) is no longer synchronized between devices, so another device never receives a half-imported folder.
- A shared archive now carries a description file (folder name, colour, icon, unit, and a checksum for every file): a folder you import takes the look of the original, and a file changed after sharing is refused with a message.
- Importing never overwrites: an identical quiz is skipped, a different one with the same name becomes "Name (2)", and a summary lists what was added, skipped and renamed. A file made by a newer version is imported as far as possible, with a note to update the app.
- Sharing a quiz now sends its whole note (the file as it is, not only the quiz block), with every image cited anywhere in it.
- Share several quizzes at once: Ctrl+click or long-press to select, or pick them from the folder's Share menu.
- Every sharing and import message is now translated and says what happened, with no silent failure.
- In a Learn step, each question now has a single title line ("Question 1: Title"), and the small "Reading" label above a reading is gone.
- Every scrollable area on Android now stretches at its ends, in both directions.
- The Android tab bar has a new active-tab pill animation.

### Fixed
- On Android, the Resume button's light sweep and the current question bead's sweep no longer run forever: a still Home page kept the app at 10 to 40 % of a core, and now sits idle.
- The Android app no longer keeps the CPU busy while idle (the tab bar was being refreshed every frame).
- Opening a folder, or coming back from a quiz page, on a phone no longer shows an empty screen then cards appearing one by one.
- Swiping between the main pages on a phone no longer leaves an empty screen while the next page is built.
- Importing a shared archive keeps its sub-folders (images in an `img/` folder keep working), file extensions as written and notes byte for byte, and a failed import leaves nothing behind.
- Sharing one quiz now also carries the images cited in the body of its note.
- Imported notes show up at once, without waiting for the folder watcher.
- When the Windows share panel cannot open, a "Save the file…" window lets you save the .zip or .md and send it yourself.
- Opening a quiz page no longer freezes while its question cards are measured one by one.
- Pages that animate many cards in no longer freeze for 50 to 100 ms each time a card finishes.
- Sharing no longer gets stuck on "A share is already in progress": clicking Share again after closing the panel without choosing an app starts a new share.
- Importing a shared archive now lists every file it leaves out and why, reads archives made by older tools (accents, zip64), and no longer imports macOS system files as notes.
- The output folder chosen in Generate stays selected after a reload.
- Learn generations no longer warn about missing pre-questions, which are optional.
- The Android tab bar moves its active pill as soon as you tap or swipe, and tapping Generate says it runs from your PC for now.
- A PC with an empty computer name now appears as "Windows PC" on your other devices.
- The AI provider button in Generate has a translated accessible name.
- Handing in a Test goes straight to the results, without flashing the unanswered-questions screen.
- Code questions have an answer box again (self-rated for now).
- Question cards on a quiz page show their whole content without an inner scrollbar.
- A folder's exams show up again after the folder moved to another location.
- An archive that holds two files with the same path, or a description file listing thousands of files, is now refused or checked instead of being half-verified or slowing the import down.
- On Android, a file opened from another app can no longer be disguised as one of Neo Quiz's own files.
- Sharing refuses file names Windows reserves (CON, NUL, COM1...), and an import whose files would end up at a path too long for Windows says which file is the problem.
- Importing an archive named `__proto__`, `constructor` or `prototype` no longer loses the folder's settings; such names are imported as "Import".
- Invisible text-direction and zero-width characters are removed from shared file names, so a name cannot display as another extension.
- Importing a shared archive leaves out a file named like an image whose content is something else, and says so.
- Choosing quizzes to share now says that the whole note, with its images, is sent.
- On Android, files received from other apps and unfinished imports no longer linger in storage, and an app that never hands its file over no longer blocks the next one.
- The Share menu's "Share" button in the quiz picker is clearly disabled while no quiz is ticked, and enabled as soon as one is.
- Menus and tips open on a phone (a quiz page's ⋮ menu, for one) now close when the page changes, including with the Android Back key; they no longer stay on screen over the folder.
- On a phone, an open folder's Content | Progress | Review plan tabs start 16 px under the status bar, like the other pages.

## [1.20.42] - 2026-10-07

### Changed
- On a metered connection, updates and Moodle files wait for your click instead of downloading on their own.
- The update window can be minimised, and shows the same download and install steps as the installer.

## [1.20.41] - 2026-10-07

### Changed
- The Android app updates itself: it checks for a new version and installs it after you tap Install.
- On the phone, a played quiz shows only the Learn or Test icon before its title, leaving the room to the title.

## [1.20.40] - 2026-10-07

### Changed
- Moodle opens in a window like the one you know: open files, star modules, search courses and hand in assignments from there.

## [1.20.39] - 2026-10-07

### Changed
- The @ picker only suggests notes, PDFs and images, and matches the words of a name instead of letters scattered along its path.
- Icon-only buttons (provider in Generate, colour and icon in the folder window) have names for screen readers.
- The math keyboard no longer hides the next and previous arrows of a question.
- Arrow keys move through a quiz as soon as it opens, without a click first, and no longer act on the page behind it.
- A folder reopens on the tab you left it on.
- Home shows the next exam again after another device added it, instead of "No upcoming exam".
- While Settings is open, the rail highlights Settings instead of the page behind.
- Back from Generated quizzes (opened from Generate) returns to Generate.
- In a handed-in test, unanswered questions show the wrong mark on their bead.
- Wallpaper names follow the interface language.

## [1.20.38] - 2026-10-07

### Changed
- On Linux, a Moodle file name can no longer place a file outside its course folder.

## [1.20.37] - 2026-10-07

### Changed
- Files downloaded from Moodle are marked as coming from the Internet, and Moodle never reaches local or private network addresses.

## [1.20.36] - 2026-10-07

### Changed
- Open an existing folder works again for folders outside your Neo Quiz folder (they stay on this PC), and such a folder can be removed from Neo Quiz.
- A folder's colour, icon, name and teaching unit now follow you on every device.
- On the phone, swiping follows your finger and snaps to the next page like a native app, with a short vibration.
- Sign in to Moodle once: new course files download into your Neo Quiz folder by themselves, and a Moodle page lets you search courses, star them, open their folder and hand in assignments.
- Generate makes a Learn by default, or a Test when you ask to practise, and asks a few quick questions when your request is vague.
- Generate asks which folder to use when you arrive, and suggests the matching folder as you type, most recent first.
- Scanning the PC's pairing QR code no longer asks for a second confirmation on the PC.
- On the phone, a device ID typed in Add a device is added without a second confirmation, and a pairing link opens Neo Quiz.
- On the phone, the sync notification shows live progress and connected devices, with a Quit action.
- On the phone, folder pages and settings fit the screen: tabs, titles and buttons no longer overflow.
- Learn no longer shows a row of capsules: the step numbers at the top are enough.

## [1.20.35] - 2026-10-07

### Changed
- On the phone, the bottom bar uses the same icons and press effect as the PC.
- The glowing line at the top of the main panel is gone.
- On the phone, swipe left or right to move between Home, Folders and Settings.
- Learn shows each answer in green or red with a short note, one capsule per question, and a summary at the end.
- Flashcards flip in 3D, with the rating buttons always in view.
- A Learn plays one step per page: read, then answer with a tap; nothing to type. A missed question comes back at the end of its step.
- Swipe left or right to change page in a quiz.
- Generated Learn quizzes use exam-style multiple-choice questions and flashcards by default.
- On the phone, pages start below the status bar.

## [1.20.34] - 2026-10-07

### Changed
- Python downloads as a language pack, like C and C++, and can be deleted.
- Python code blocks can import numpy, pandas and other packages; they download once, checked.
- Settings → Languages shows Python and C/C++ with their download source, a switch to turn each off, and a bin to delete them.
- Python code that needs more than the app's sandbox can be opened in Google Colab.
- Create a folder can open an existing folder again, anywhere on the PC, such as your course folder.
- Texts no longer name another app when they talk about your notes folders.
- The Sync page shows each device scanning, syncing with its speed, or up to date, and a click on a device shows its connection details.

## [1.20.33] - 2026-10-07

### Changed
- In a folder, the view tabs are centred, at a fixed width.
- Import takes the translucent look of a secondary button.
- A failed CLI update says why, gives the command to copy with a button to open a terminal, and checks again on its own once you come back.
- New quiz lists its options in the order and colours of Create a folder.

## [1.20.32] - 2026-10-05

### Changed
- Import is a violet button beside New folder; a quiz is imported from New quiz in its folder.
- In a folder, the Content, Progress and Review plan tabs sit beside the back arrow, wider.

## [1.20.31] - 2026-10-05

### Changed
- Import, framed in violet with the format it takes, sits beside New folder and beside New quiz in a folder.

## [1.20.30] - 2026-10-05

### Changed
- "Create a folder" drops "Open an existing folder" and brings back "Create with AI".
- Import has its own button beside New folder.
- On phones, the active tab of the bottom bar is bright white, without a pill.

## [1.20.29] - 2026-10-05

### Changed
- My devices: an icon per device in the colour of its status, a plain list without border.
- Add a device, Recent changes and Pause sync sit in one row under the list.
- "Disable synchronization" becomes "Pause sync" and "Resume sync".
- Each device says "Up to date" or "Syncing, N %"; the status line on top only shows when something needs a look.
- On phones, the Folders page keeps one row of filters, with Generated quizzes and New folder as floating buttons.
- On phones, the active tab of the bottom bar is bright white on a soft pill, and the bar takes the cards' colour.

## [1.20.28] - 2026-10-05

### Changed
- Share sends a link that opens Neo Quiz on the other device, with "Add a device" filled in.
- The "Show my ID" dialog drops the ID box: Share and Copy link send the same link.

## [1.20.27] - 2026-10-05

### Changed
- The CLI update panel shows the Claude and ChatGPT logos, without the line under it.
- Adding a device by its ID no longer asks for a second confirmation.
- Copy and Share of your device ID carry its name: pasted on the other device, the name shows at once.
- The Sync dialogs share one look: title icon, roomier field, soft focus ring.

## [1.20.26] - 2026-10-05

### Changed
- The pairing QR code no longer changes every 2 seconds: it shows this PC's ID and name.
- A paired device has its own Rename and Remove buttons.
- Removing a device removes you from it too, and an expired request can be sent again.
- The Sync page has a Log and a switch to turn sync off and on.
- The sync page footer reads "Powered by Syncthing".

### Fixed
- A pairing request you ignored no longer comes back at the next connection attempt.
- A pairing request left unanswered for one minute goes away on its own.
- A deleted folder no longer leaves an empty card behind on the Folders page.
- The Learn and the Test of a course are always shown together; the setting to separate them is gone.
- In the app menu, "Display" no longer stays highlighted while the pointer rests on the menu's empty edges.

## [1.20.25] - 2026-10-04

### Changed
- The pairing QR code carries this PC's name, so a phone that scans it says which device it pairs.

### Fixed
- The wallpaper is no longer blurred for an instant when the app opens.
- "Show my ID" shows at once on the Sync page instead of after the sync engine has started.

## [1.20.24] - 2026-10-03

### Changed
- When Claude Code or Codex has a newer version, Generate and Settings > AI show it with an Update button, so new models appear without manual steps.
- Sync is near real time: a quiz or a review saved in the app leaves at once, a file changed outside the app is seen within a second, and what arrives from another device shows without waiting.
- A device asking to sync now shows as an amber notification on the Sync page, with Accept and Ignore inside it. Accepting it no longer asks a second time, on Windows as on Android.
- Share now opens the Windows Share panel (Discord, WhatsApp, Outlook, Teams, Nearby Share and more), for the sync ID as for a quiz or a folder; the old Discord / Save dialog is gone.
- The wallpaper is no longer blurred by default: only the central panel blurs what is behind it.
- "Add a device" now sits in the "My devices" section (formerly "Your devices"), under the list, as a smaller button, and opens a dialog to paste or scan the other device’s ID.
- The Sync page is simpler: one big "Show my ID" button opens a dialog with the full ID, Copy, Share and its QR code, and a footer names Syncthing with a "Learn more" link.
- “Recent changes”, a full-width button on the Sync page, lists today’s changes as plain sentences (“DESKTOP just modified Neo Quiz.md”) that update as time passes; older ones are one click away.
- “Show my ID” opens “Device ID - <your PC>”: the ID on one line in a code block with a copy icon, its QR code in the middle (it changes every 2 seconds, a bar fills up until the next one), and a blue Share button; a phone that scans the code is still confirmed by a dialog.

## [1.20.23] - 2026-10-02

### Changed
- "Check for updates" in the application menu now shows its progress and a short outcome in the button itself instead of a notice, "Change wallpaper" opens the picker, and the Display row lost its empty margin.

## [1.20.22] - 2026-10-02

### Added
- Chats on the Generate page now work like claude.ai's: click one in the sidebar and it becomes the conversation on screen, with its documents, its quiz cards and its answers, and you can carry on from it, an earlier session's chat included. "New" opens an empty chat while the previous one keeps generating in the background, marked in the sidebar. A request that made several quizzes now shows once, as one message with all its quizzes.

### Fixed
- The "Generated" folder no longer shows as a folder card on the home page.

## [1.20.21] - 2026-10-02

### Added
- While a quiz is being written, the live transcript shows which question the model is at ("Question 12 / 20", or "Quiz 2 / 3" too for a one-pass series; no total when the count is Auto).

### Fixed
- The Thinking and Writing lines of the live transcript can be clicked while a generation runs: they were rebuilt at every streamed chunk, so the click never completed.

## [1.20.20] - 2026-10-02

### Changed
- Generated tests now default to a written MCQ exam format (short titles, 3 or 4 options, some multi-answer questions, linked series, short explanations), and the Type option accepts several question types, including numeric, fill in the blanks, ordering, matching and code output.

### Fixed
- The arrow keys keep working after you answer a single-choice question in Learn: the card repainted twice in a row and the second repaint dropped the keyboard focus.
- A reading no longer counts as a question in a Test (hand-in list, score, question counts), and the home Resume card no longer offers a Test that was already handed in.

## [1.20.19] - 2026-10-01

### Fixed
- A follow-up message on the Generate page ("make it multiple choice") now carries the earlier requests, the attached documents and the quizzes already produced, instead of reaching the model alone.
- A number of questions written in the request ("20 questions") is now honoured when no count is picked in the options.
- Sharing a folder or a quiz now carries the images its quizzes embed (they used to arrive as broken links); what does not fit in the 16 MB limit is left out and counted in a message, and a quiz with images is shared as a .zip.
- Importing a shared folder now reads archives zipped by Windows Explorer, 7-Zip or macOS (they used to import as "empty"), restores the images, never overwrites a different image already in the folder, and says so when an archive is too large or unreadable.
- Importing the same shared folder twice no longer gives two cards with the same name: the second is called "Name (2)".
- Shared archives carry a valid date instead of month 0, day 0.
- Android: importing a shared .zip or .md now opens the system file picker, and sharing a folder or quiz opens the system share sheet.

## [1.20.18] - 2026-10-01

### Fixed
- Creating a folder no longer fails every time when no quiz exists yet (it is now created in your default folder), the error says why, and repeated identical notifications no longer stack.

## [1.20.17] - 2026-10-01

### Fixed
- Importing a shared folder (.zip) works again: its notes show up at once instead of an empty card until the next restart.

## [1.20.16] - 2026-10-01

### Fixed
- The downloadable installer opens its window again (it stayed on its splash screen since 1.20.0).

## [1.20.15] - 2026-10-01

### Changed

- A simpler Sync page: add a device from one side and accept it on the other.

## [1.20.14] - 2026-10-01

### Changed

- Built-in sync no longer triggers the Windows firewall prompt (the PC connects out to your other devices).

### Fixed

- The main panel blurs the wallpaper again.

## [1.20.13] - 2026-10-01

### Changed
- Generating one quiz per document now reads all the documents first, in a single generation.

## [1.20.12] - 2026-10-01

### Changed
- While an update downloads, hovering its progress shows the downloaded and total size.

## [1.20.11] - 2026-10-01

### Added
- Sync your quiz folder between your devices, built in: a Sync page in the settings shows this device's code (with a QR) and takes the code of another device; the folder then stays identical on both, directly between them.

### Changed
- Review history is written per device so two synced devices never conflict.
- Exams and attempts move from the app settings into each folder's `.neo-quiz/` (one file per device, merged on read), so another device syncing the folder sees them. Existing exams and attempts are copied over once at the first start; the old settings are left untouched.

### Fixed
- Moving a folder keeps its exams, attempts and saved sessions.

### Removed
- The Obsidian plugin: quizzes are played, reviewed and edited in the app; the quiz-blocks note format is unchanged.

## [1.20.10] - 2026-10-01

### Added
- An exam can now be described by its sessions: a continuous assessment lists every session date in the review plan instead of one day, and never drives the review schedule.
- The app opens maximized.
- The Explain chat can now use Antigravity and Ollama, and the provider menus name the real tool (Claude Code, Codex, Antigravity, Ollama) instead of "On your machine".

### Changed
- A folder's review plan lists all its exams under a plain "Exams" title, past ones included and dimmed, so the weights add up; a past exam can still be edited.
- The "Generated quizzes" folder leaves the Folders grid for a button in the top bar, with its quiz count; it can no longer be renamed, archived, moved or deleted.

### Removed
- The automatic installation of Claude Code, Codex, Antigravity and Ollama: the install window shows the official command to copy, a button to open a terminal, and help when it fails.

### Fixed
- Folder and quiz cards can be focused and opened with Enter or Space, and the question grid gives readings their own label so no two buttons share one.
- The keyboard keeps working after an action removes the focused button (such as rating a written answer), the Explain settings no longer name only Claude Code and Codex, and a question card in the editor list no longer shows raw code fences.
- The documents list of a folder no longer crushes its rows when it has more than eight files.
- A folder with no quiz yet keeps the exams you add to its review plan, and shows the ones it already had.
- Opening a document from a folder now shows it: the row presses in on click, swaps its icon for a spinner, reads "Opening…" and sweeps a soft light while the default app starts.
- The current question stands out in the bead row: answered questions fade (their bead is no longer blue), the ones left to answer stay bright.
- Hovering a glossary term keeps the text cursor instead of a question mark.
- Reloading the window during a generation no longer loses it: the queue comes back as it was, and the quiz being written keeps going with the same Claude Code or Codex run instead of being lost (or started again).
- A bead answered with a hint keeps its verdict mark (the bulb now sits at the opposite corner), every numbered bead has a name for screen readers ("Question 3, right, with hint"), and a file still loading when you start a folder preset no longer lands in the new composer.

## [1.20.9] - 2026-09-30

### Fixed
- A generated quiz asks exactly as many questions as its source has examinable points, no more, no less: one question per fact, rule, method or classic trap, never two on the same point, and a Learn no longer adds a warm-up and an "explain" question to every notion. With /exam, the AI lists the examinable points of the whole program when it plans (course facts such as who created Python included) and each quiz asks one question per point of its own list: the same six documents now give about 210 questions in Learn instead of 537.
- A quiz whose answer comes back unreadable is asked again once, silently, before showing an error.
- A line of code written between fences on three lines in an ordering item or an option (```python, the code, ```) shows as code, no longer with its backticks raw.

## [1.20.8] - 2026-09-30

### Changed
- /exam plans the preparation itself: the AI first reads every joined document at once, then chooses the quizzes that cover everything that can come up (their number, their order, what each covers), of the type chosen in Learn | Test. The conversation keeps one message and one answer, the plan, with the quiz being made under it; the plan shows in the sidebar, the current quiz animated, a finished one opening at a click, and each quiz is named after its step.

## [1.20.7] - 2026-09-30

### Fixed
- A generation no longer fails with "a claude generation is already running": Claude Code and Codex runs no longer wait for one another (an Explain answer, a stopped run slow to end or a reloaded window used to block the next quiz), and reloading or closing the window stops the runs it had started instead of leaving them going unseen.
- The line of a running generation shows the provider's logo turning and "Opus 5.5 working for 0:12", as MonoCode does, instead of a sparkle and "Waiting for the model's first words"; the mode and model are no longer repeated under each request.
- The quizzes of an /exam preparation are named after the exam and their step ("Contrôle continu — Test 2", "… — Learn CM2"), instead of the name the model picked.
- With /exam, Learn | Test chooses which quizzes are made: Learn makes one Learn per document, Test makes the three Tests of rising difficulty.
- An /exam preparation shows its request once in the queue, then one line per step ("Step 3 of 10 · Learn · CM3.pdf", "Step 9 of 10 · Test 2 of 3"), instead of the same request repeated for every document.
- With /exam, the Prompt tile opens the row of the joined documents, on the same line, and the One quiz switch no longer shows, a preparation making one Learn per document anyway.

## [1.20.6] - 2026-09-30

### Fixed
- /exam finds the exam's course folder even when none of its quizzes is left in it (looked for by name in the vault), lists its documents, and sends the preparation's quizzes to that folder instead of Generated; giving up the exam gives the destination back.
- The composer's glow on Generate is no longer cut in a straight line along the sidebar, and the new lists (chats, search, the exam's documents) use the app's own scrollbar.

## [1.20.5] - 2026-09-30

### Changed
- Picking an exam after /exam writes the request for you, as a Prompt tile above the field like the Explain window's (its pencil opens its new section in Settings › AI, where it can be changed); what you type is added under it. A window then lists the documents of the exam's course folder: each click joins one, as @ would, and nothing is sent until at least one is joined. The preparation makes one Learn per joined document, then three Tests of rising difficulty over them all.
- On Generate, the greeting and the composer sit lower and centred on the whole panel, no longer pushed to the right by the sidebar.
- The prompt tiles (Explain, /exam) show a round cross in their corner on hover, like claude.ai's pasted text; removing the Explain prompt asks first, since the AI then no longer knows which question you mean.
- The last bead of a quiz shows where you are: a green flag ("Finish") while you do the quiz, then a gold trophy ("Results") once it is handed in and you read the corrections.

## [1.20.4] - 2026-09-30

### Added
- /exam in the Generate composer opens a menu of your upcoming exams, like @ for files. Sent, it prepares the exam as a whole: a Learn over everything that can come up, then three Tests of rising difficulty, the last at the exam's level, from the same documents.
- Each reading of a generated Learn names its source under it: the document and the pages it comes from (the pages of an attached PDF are now numbered for the model).

### Changed
- The halo of the Generate page spreads under the sidebar too, instead of stopping at its edge.

## [1.20.3] - 2026-09-30

### Changed
- Generate always makes a quiz again: Enter and the arrow generate the Learn or Test you chose, and the chat is gone. A request that explicitly asks for no quiz ("no quiz, just explain") gets an answer in prose instead.
- In the transcript of a generation, the text being written folds by itself past 15 lines; its heading keeps counting the lines, and a click unfolds it.
- The Generate sidebar lists every chat under its day (Today, Yesterday, then the date), like claude.ai's, in a list that scrolls on its own; the chat on screen is saved as it goes and shown highlighted, chats older than thirty days wait in a folded Older section, and a click reads a chat back. The Archived chats entry is gone.
- Search at the top of the Generate sidebar opens a window like claude.ai's, with All, Quizzes and Sessions: the recent items first, then whatever matches what you type (accents and case ignored); the arrows pick, Enter opens.

### Fixed
- In the Explain window, a first message that fails or is stopped brings the prompt tile back, so that it can be sent again instead of leaving follow-ups without the question.
- After visiting Generate, the Folders page (and every other page) no longer splits into two columns with its toolbar stranded on the left.

## [1.20.2] - 2026-09-30

### Changed
- The Generate page always shows its conversation across the full width, so everything Claude Code or Codex does stays visible; the Generation layout setting is gone.
- In Generate, the composer is always a conversation with Claude Code or Codex: Enter and the arrow send a message, and Learn | Test now choose the type of quiz that the new Generate quiz button builds from what you wrote and attached.
- In a Learn, a single-choice question is checked as soon as you click an answer, and its Check button is gone; multiple choice, written answers, blanks, ordering and matching keep it.
- Under a question you have checked (or a Test you have handed in), an Explain button opens a window that you can close and open again without losing anything: a chat like claude.ai's, with the history above and a composer below that starts with the Explain prompt as a tile (its pencil opens the Settings on the prompt), the provider (Claude Code or Codex CLI, Claude Code by default when installed, else Codex CLI), the model, the effort, the usage gauge and the send arrow. Sent, the prompt joins the history and you go on with follow-up questions. It is not there before the correction, nor in an exam.
- The row of numbered beads under a question shows every question at the same size, always readable, and goes on to a second line when they do not fit; the small dots and the magnifier are gone.
- Generate has a sidebar on the left, like claude.ai's: New (a new chat, the current one is archived first), Generated quizzes (the folder where they are written) and Archived chats (kept on this computer, readable and deletable), instead of the New chat button at the top right.
- Maths written between dollar signs, inline or in display form, are now typeset in the chat of Generate and in the Explain window.
- The Explain button and the send arrow of its window take the colours of the provider's logo (a gradient), and the window opens with its composer in the middle, dropping to the bottom with the first message.
- The A, B, C and D letters of single-choice answers are a little smaller.
- Explain and Chat now explain the way learning research recommends: the answer first, then the why step by step, what each wrong choice gets wrong, an everyday analogy with its limit, a worked example and a short check question.

## [1.20.1] - 2026-09-29

### Added
- Chat with Claude Code or Codex in Generate: a third choice, Chat, next to Learn and Test, sends a message answered in prose as it is written (lists, code, bold), with the model and how long it worked above it and a Copy button under it; each message remembers the conversation, and New chat starts a fresh one.
- An Explain button on every question of a Learn or a Test (hidden in exam mode) asks Claude Code or Codex to explain that question — its choices, the right answer, yours and the quiz's explanation go with it — and opens the answer in a window where you can ask follow-up questions. The button shows the logo of the AI tool chosen in Settings; the explanation assumes you know nothing of the subject and stays under a length you set (Settings › AI › Longest explanation, 1,500 characters by default); the message it sends can be changed in Settings › AI › Explain prompt.

### Changed
- The live transcript of a generation shows the writing as it comes and folds the model's activity (reasoning, tools) into summary lines that unfold on a click; it follows the text smoothly, and a round arrow brings you back to the latest message when you scrolled up. New request is now New chat.
- Claude Code and Codex address you as « tu » in French, in chats, explanations and generated quizzes.

## [1.20.0] - 2026-09-29

### Added
- An empty folder shows the three ways to add a quiz right on its page (generate, create, import) instead of "No quiz found", and takes a shared quiz (.md or .zip) dropped on them; its New quiz button appears once it holds a quiz.
- A play button at the top right of a course card, as on StudySmarter, starts it at once: its only mode, or a choice between Learn, Test and Exam when the card gathers several.
- Timed exams: a test can be an Exam, with a start screen giving its duration and number of questions, a clock at the top that turns orange then red and shows hours from 60 minutes on, no hints, and an automatic hand-in at zero with the answers given so far.
- A timed test can be left and resumed: its clock pauses while you are away and restarts from the time it had left, its hints setting comes back with it, and the setup is not asked again. Leaving a test never asks for confirmation any more, and a test with a time limit is no longer lost when you close it.
- Set up your test: starting a Test opens a centred window with Exam mode (no hints and a time limit), Hints, and Time limit, whose total duration is a stepper on its own row (minus and plus by 5 minutes, or type any length from 1 to 300). It opens on what you chose last time for that quiz, and Escape or the cross starts nothing. Switching Exam mode on locks Hints and Time limit in place (no hints, timed) while the duration stays editable; a Try again asks again, and an attempt played in Exam mode is marked "Exam" in the folder's Progress tab.
- Generate offers Learn and Test: how a test is played is chosen when it starts (the Set up your test window), so the Test button has no Practice or Exam menu and the quiz options have no Duration row. The quiz editor has no Practice or Exam switch either: Keep exam mode in a quiz's ⋯ menu makes a note an Exam. The Learn | Test selector takes the composer's own colours instead of a blue-grey.
- A "One quiz" toggle under the documents attached in Generate, shown with two or more documents and no image: it chooses between one quiz per document (the default) and a single quiz covering all of them. A single quiz over several documents is named after its destination folder ("Networks — Practice") and, in a Test, follows no Learn.
- A question answered with the help of its hint shows a bulb on its dot instead of the check, circling arrow or cross, in Learn and in a handed-in test; the dot's colour still gives the result. Once a question shows its correction, its Hint button is gone.
- Course terms: the key terms of a quiz are underlined in its readings, explanations and hints; hover, focus or tap one to read its definition in a bubble. Generated quizzes come with their glossary, and the quiz editor has a Vocabulary window to change it.
- Generate detects the subject of a quiz among some seventy, from programming (Python, C, C++, Java, SQL, networking, cybersecurity, AI…) to sciences, humanities, the driving test and thirty languages, from the attached files' names, the destination folder and your request, and shows it next to the output folder ("Python detected"). The prompt is then adapted to the subject: for Python, fenced runnable examples, questions on what `print` displays, and each idiom shown in its compact form, its result and its loop equivalent; for a language, the right script with a romanization. The subject can be changed in the quiz options (Automatic by default), in a searchable list where the languages, each with its flag, open from a Languages row.
- Generate opens on a short greeting for the time of day, over a soft glow, and shows the output folder at the top of the composer; a click on it picks another folder.
- The Folders page has an All subjects filter next to the grouping, listing the subjects of your folders with their icon.
- Generated quizzes give every Learn question a hint, with key words in bold, a concrete example and, for a hard question, two or three levels; explanations put their two or three key words in bold; a reading explains every compact line in full; a step that introduces terms has at least one flashcard; ordering items are single lines of inline code.
- Hints with several levels: a hard question can give a light clue first, then "Next hint" reveals a more precise one, up to the last; the levels already seen stay on screen. The editor adds or removes levels under Hint. Written answers now have their hint too, and the key words of a hint or an explanation are shown in blue.
- Learn courses come in several reading styles chosen by the AI for the content: a reading page, numbered steps or a comparison table, with key points as flip cards or a checked recap; the style can be changed in the editor.
- Wallpaper brightness and blur sliders in Settings, under the wallpaper, applied live as you drag.
- A ⋯ button at the top right of a folder opens the same menu as its card (edit, open the folder, copy its path, archive, move, delete).
- Share a folder or a quiz: a Share entry in the ⋯ menu of a folder and of every card. Discord puts the file (a .zip for a folder, a .md for a quiz) in the clipboard and brings Discord to the front, ready to paste; Save file asks where to save it and shows it in the explorer.
- The back and forward buttons of a mouse move through the pages you visited, like in a browser: home, Folders, a folder, a quiz page. On a quiz being played, the back button returns to the list.
- Attaching several documents now makes one quiz per document instead of one long quiz: CM1, CM2 and CM3 give three quizzes, each with its own line in the generation queue, generated one after the other and saved as soon as it is ready. A document that fails shows its error on its line and the others go on; with a website, the site reopens for the next document once the previous answer is received.
- A Time format setting: times are shown in 24-hour format by default, whatever the interface language, and can be switched to 12-hour (AM/PM) in Settings.
- Flashcards: a Learn recall can be a card that you flip, then rate "Review again" or "I knew it" (Space or Enter flips, 1 and 2 rate); your rating counts in spaced review. The editor has a Flashcard type, and a course page shows a cards icon for a quiz made only of flashcards.
- Resume where you left off: a quiz you close in the middle — even by closing the app — reopens on the same question with your answers, from its folder's button (Resume · quiz · Q7/23), its card or its course page. Try again starts over; timed exams are not resumed.
- Every time you reach a quiz's score is kept as an attempt: the Progress tab of a folder shows each course's best score, and lists its attempts (date, score) with a button to delete one — the best score is recalculated, and Undo puts it back. Scores from before this version appear as one "before history" attempt. Spaced review is never affected.
- A Review plan tab in every folder: upcoming exams (several per folder, each with a name, a date and an optional weight, a coefficient or a percentage, added, edited and deleted there), the folder's ring and the next step button. Questions only become due once the folder has an upcoming exam; the nearest one sets the review pace. To review today and the exam date left the Progress tab, and Edit folder links to the exams.
- Learn quizzes show how many readings they hold next to the number of questions.
- A quiz can be moved to another folder from its card menu (Move to), keeping its review history. Move to opens its list of folders as a submenu on hover, with an arrow on the right: every folder of the Folders page is offered, empty ones included, with its own icon and color and grouped under its course unit; a folder moved to another vault shows the Obsidian logo next to each vault. It moves both files of a course shown as one card (Learn and Practice).
- A Run button on every Python code block shown in a quiz (readings, explanations, hints, and a question's own code once the quiz is corrected, never before, since running it would give the answer away): runs the code in the Python sandbox and shows its output, or its error, in a panel built into the same block, right below the code, like an editor's output panel — a sandbox issue (unavailable, timed out) is shown as a discreet notice instead.
- A hard question may let you run its own program once its last hint is revealed, when the quiz was generated that way; never on a question asking what a program prints.
- The quiz editor has a "Running the code is the last hint" switch under Hint, available once the question holds a Python, C or C++ block and has two hint levels; generated quizzes set it on hard questions where running the program helps.
- Zoom goes from 75 % to 150 %, on the same steps as a browser; a zoom saved below 75 % opens at 75 %. Zooming (Ctrl + wheel or Display > Interface scale) shows the new percentage at the top of the window, with − and + buttons and Reset to go back to 100 %; it goes away on its own after a few seconds. The title bar and its menu keep their size whatever the zoom, like a browser's.
- C and C++ code blocks run in a quiz like Python ones: the compiler (Clang, in WebAssembly, isolated from your files and the network) is downloaded the first time you run C or C++, and can be removed in Settings › Languages.
- Code blocks shown in a quiz carry the icon of their language at the top left, the one VS Code shows by default (about sixty languages recognized, from Python and C to SQL, YAML or Dockerfile), with its full name on hover, and are coloured for each of them.
- Learn quizzes check each question on its card: a Check button (the next arrow checks first too) shows the correction and the explanation at once. A missed question comes back later, after two other questions or at the end of its step, with its answer cleared and its options reshuffled, up to three times; its bead is green when right the first time, orange when right after a miss and red while not right yet, each with a small mark. Flashcards and written answers are judged on their card, "In your own words" answers included (they were always marked wrong). The results say how many were right the first time, right after a retry and still to review; the score and the review history keep the first attempt only.
- Home opens on a band of light above its first card: a line of light that slowly breathes, with a highlight running along it (still when the system asks for reduced motion).
- Each blank of a fill-in-the-blanks can have its own character limit (`blankMaxLengths`), chosen by the AI when it generates the quiz: a bit more than the answer, never its exact length. Without it, the blanks of a question keep one common limit.
- Live transcript of a generation, as in MonoCode: with Claude Code or Codex, the Generate page shows what the model writes as it writes it (its reasoning when it shares it, the tools it calls, the answer), under the request; a finished request keeps it behind "Show the transcript". Requests now take the full width of the page by default; Settings › AI › Generation layout brings back the chat layout, requests on the right.

### Changed
- Home starts with its folder cards and calendar: Quick actions now creates or imports folders below the calendar, and Resume moves below the folder cards.
- The home page's Resume card has the app's raised blue Resume button with a play icon, and its muted line names the folder with its own icon and colour, then the quiz's type (Learn, Test or Exam), then the progress.
- Deleting from a course card that gathers a Learn and a Test asks which one: a submenu offers each quiz by its type, or both, each with its confirmation.
- The question editor shows the same number badge as the list (the book for a reading) and no longer prints "Question 14 of 20", which counted readings; the Role menu moved into More for a Learn and is gone for a Test.
- A folder's upcoming exams show their Edit and Delete buttons directly instead of a ⋮ menu.
- An exam's date is picked in the app's own calendar instead of the grey system one, and shown written out in full ("Wednesday, September 30, 2026"). An exam now needs a name and takes an optional weight, entered as a coefficient or as a percentage ("20%" flips the Coef. | % toggle by itself) and shown as "coef. 2" or "20 %" in its row; an invalid weight shows a short hint under the field. The "Related tasks" section of a folder's Review plan is gone.
- A Practice now reads "Test" on cards, quiz pages and progress, with a written-sheet icon; a Test kept as an Exam reads "Exam".
- Keep exam mode is a checkable item in the ⋯ menu of a Test, on its course card and on its page (it writes the note's mode and duration, and nothing else of it), no longer a box in the Set up your test window; a note that keeps it opens that window on Exam mode.
- The back arrow of a quiz's page sits exactly where a folder's does: going back from a quiz to its folder, then to Folders, is two clicks without moving the mouse.
- Generated Practice questions get a hint only when one helps, instead of one on every question.
- Generated fill-in-the-blanks no longer frame a blank with the chevrons, brackets or quotes of its answer (#include <▢>): those go inside the blank, which no longer hints at the answer.
- The blanks of a fill-in-the-blanks are sober fields: a thin outline all round, no dashed line, no pop; blue while typing, green or red once checked. In code they take the code's font and sit inside the line. A blank now takes a limited number of characters, the same for every blank of the question, so its length never gives the answer away.
- Every code block shows its language's logo, runnable or not, on the quiz's page and in the editor too.
- A fill-in-the-blanks on code shows its program in a real code block, with its language's logo and colours, in the quiz, in the editor and on the quiz's page, where its card now shows the text with empty blanks. Generated quizzes always put code in such a block.
- The version in the application menu reads "v1.19.0".
- The application menu is simpler: one top row with the version, "Check for updates" and a GitHub logo, then Display. The "Neo Quiz" submenu and its Settings line are gone (Ctrl+, and the rail's Settings button remain), and so is the Edit submenu: undo (Ctrl+Z), redo (Ctrl+Y or Ctrl+Shift+Z), cut, copy, paste and select all work from the keyboard in every field.
- A new Neo Quiz logo at the top of the rail: a stack of cards with a mortarboard.
- The application menu (Neo Quiz, Edit, Display) opens from the Neo Quiz logo at the top of the rail; the chevron button of the title bar is gone. The logo no longer opens GitHub directly: the menu has that link.
- An "In your own words" question no longer shows a "Your own answer" label above its field: the field's hint already says it.
- The "Program output…" hint of a program-output field is a soft grey instead of blue.
- A reading's card, on the quiz's page and in the editor's list, shows a purple book in place of a number; the editor numbers the questions as the quiz does, without the readings.
- A single choice names its options A, B, C in the quiz and in the editor, the letters of the quiz's page: a bare letter in JetBrains Mono where the radio button was.
- A quiz's page keeps the same header in the editor: the title, the course selector, the search, "Start the quiz" and "⋮" stay in place and only "Edit" becomes "Done". The search also filters the editor's question list, and "Vocabulary" moved into the "⋮" menu.
- Opening a folder from the Folders page: the folder rises as a sheet over the grid, which stays behind it, slightly narrowed, as a strip above the folder; its title and content fade in. The back arrow slides the folder down and brings the grid forward again.
- Opening a quiz from a folder or from Home: its page rises the same way over the page it came from, which stays behind as a strip (a folder over the grid, a quiz over its folder, one strip per level); its back arrow slides it down again.
- The quiz cards of an open folder take StudySmarter's card proportions (up to 367 px wide, larger title and counts, roomier footer and pills), a border faintly tinted with the folder's colour, a glow from their top-left corner that brightens on hover, and the 3D edge of the app's buttons in the folder's colour: the card sinks onto it when pressed.
- Home and Folders now appear at once when opened from the side rail, without their entry animation; switching the grouping of the Folders page still plays its cascade.
- Quiz cards, course pages and the Progress tab know the Exam: a course gathers its Learn, Practice and Exam on one card with a pill each (a timer for the exam), and its page switches between the three. In French, the modes are now called Apprendre, Entraînement and Examen.
- The quiz format no longer reads `mode: "lesson"`, `examMode`, `learnMode`, `examAutoSubmit` or `examShowTimer`: a Learn writes `mode: "learn"`, and a timed exam `mode: "exam"` with `examDurationMinutes`, now up to 300 minutes (a missing duration gives 1 min 30 per question, rounded to 5 minutes).
- A Learn no longer ends with a "Take the exam" button, even when it carries a duration: an exam is now a quiz of its own.
- A Practice or an exam is handed in from its last question with "Hand in the test", instead of going through an end screen: when questions are left unanswered, a window lists them (click one to go back to it) and asks whether to hand in anyway. An exam no longer shows hints, even when the quiz has some.
- A handed-in Practice or exam says how many right answers used a hint ("12/15, 2 with a hint"), and so does its attempt in the Progress tab; the score itself does not change. For spaced review, a question answered right with a hint, wrong or left blank counts as missed, and the review log is written only when the test is handed in.
- The home page's Resume card no longer shows a percentage: it simply reopens the quiz on the question where you stopped.
- The blue glow at the top of the home page and its "Add an exam" link are gone.
- The side rail has new effects: entries are dimmed at rest, a soft surface appears on hover, they shrink slightly when pressed, and the current page is a frosted-glass card with a filled icon. The logo at the top is now a line icon that opens the GitHub repository, where you can leave a star.
- A folder's header no longer has a Share button, which left the folder name cut off: Share is in its ⋯ menu. In New quiz, "Create an empty quiz" is now "Create a quiz manually".
- The My quizzes page is now called Folders, with a folders icon in the side rail: it opens on your folders.
- The home page now shows what to work on today: one card per folder with its tasks (review the questions due, then the Learns, then the tests), sorted by the nearest exam, and on the right the week with the days done or missed, the tasks left today and the next exam. The global counters and the grid of quizzes are gone.
- The played quiz shows its mode as a Learn or Practice pill before its title, instead of a "Learn:" prefix; the note's path no longer appears on hover.
- Hovering an answer no longer turns its circle blue; the blue ring stays for keyboard focus only.
- On a quiz page, the Learn or Practice mode is no longer shown in blue, nor the active side of the Learn | Practice switch: blue is kept for buttons.
- In a quiz being played, the close cross, the title and the row of question beads stay at the top and the previous and next arrows at the bottom, at the same place whatever the length of the question: only the question scrolls between them, and the mouse wheel scrolls it anywhere in the panel.
- Launching a quiz: its content stays still while the panel rises.
- The document above a comprehension question shows in full, the page scrolling instead of a scrollbar inside the document.
- The labels of flashcards, ordering, matching and the screen before the score are no longer in capitals.
- The current question bead keeps the full colour of its rating (green, amber) instead of turning almost black.
- The button that opens a file from a quiz (a Packet Tracer activity, a PDF) is a raised purple button with a paperclip icon, placed after the content of its card instead of above it, and shows the file name on hover.
- Question beads: the current bead has a moving shine, an answered bead is a clear blue (green, amber or red once rated or corrected), and hovering a reading bead shows the reading title above it.
- Numeric answers show their unit at the right of the field, and the equation field matches the other answer fields.
- Ordering and matching: empty slots are hollow with a numbered pill, the items are raised pieces with a grip that sink when pressed and turn blue when picked up, a placed item sits raised in its slot, and the instructions are shorter.
- Terminal questions open in a terminal window with a title bar (Command Prompt, Windows PowerShell, bash).
- Text answer fields are flat like the answer choices, without a blue border or glow, and start at the height of the expected answer instead of ten lines; an explanation in your own words starts at four lines.
- Image answers are laid out in a grid of equal columns, and the "Select one or more answers" line is a small note instead of a banner.
- Flashcards are a real card that turns over in 3D: the question on the front (click it or press Space), the answer on the back, then two raised buttons to rate yourself, coloured once chosen.
- Answer choices are raised buttons like the arrows, sinking when pressed and springing back when released; hovering lightens the face and tints the circle blue without sliding or glowing; a chosen answer turns blue, with a white radio dot (a white box with a check for multiple choice) instead of a flat blue block with a folded corner.
- The screen before the score is redesigned: an icon, what is left to do in a sentence, a progress bar ("1 / 16 answered") and the questions to go back to as numbered beads like the navigation above, instead of a red warning and a row of "Q1" tags in a bordered box.
- The Hint button has the same grey as the question beads.
- The program output field reads "Program output…" in italics and clears when you click it; the text cursor is blue.
- The path at the bottom of a folder card is cut in the middle, like a file name: its start and the folder's own name stay visible, instead of the whole path scrolling in a loop.
- Question and folder cards react like StudySmarter: a slightly lighter background and soft shadow on hover, a smooth press on click; folders no longer lift, and a folder's page fades in. The question list of the editor reacts the same way, its blue outline only marking the current question.
- Starting a quiz slides it up over the page, which steps back behind it, like StudySmarter, without darkening it; leaving reverses it. The page now stays in place behind the quiz for as long as you play, as a stacked sheet hidden behind it, and comes back to front — with its score and progress refreshed — instead of being rebuilt. Only the wallpaper shows through the quiz's glass, never the page behind it, during the slide as while you play.
- A question asking what a program prints is answered right in the output area of its code block, on one line with "Program output" as placeholder, instead of in a separate, oversized field.
- Hovering a question card, a button or an icon no longer shows a plain browser tooltip repeating its label; the tooltips left carry what the screen does not show (a full file name or path, why a button is disabled, the exact model of a generated quiz).
- A quiz being played has a one-line header like StudySmarter: a close cross and "Learn: title" (or Practice); the question count is gone and the note's path only shows, just above the title, when you hover the title.
- The questions of a quiz being played are a row of numbered beads on a thread that fills up to the current question, which is larger: green or red once corrected, a violet bead with a book for a reading, a bead with a flag for the results. Every question stays visible and clickable on a single line: when there are too many for full-size beads, they become small dots with a number every five, and the beads under the pointer grow like the macOS Dock.
- A Learn reading no longer shows "About N minutes of reading".
- In a folder, the Documents, Links and Notes lists scroll within their frame beyond eight rows, instead of making the page endless.
- The app now sits in a centered panel, with your wallpaper fully visible around it; cards inside are plain surfaces instead of glass tiles. A soft blue glow lights the top of the window; entering a folder briefly flashes the folder's color, then the glow fades away inside the folder and comes back when you leave.
- Generating a quiz now reads like a conversation on claude.ai: each request appears as your message, with a live "working" reply underneath that turns into the finished quiz, and the composer stays at the bottom; a running generation is stopped from the composer button only.
- A PDF attached in Generate shows up at once, with its name and a small loading wheel; its first page and its text follow, and sending waits until the text is read. A PDF that cannot be read says so on its card.
- Attaching a file in the Generate composer now animates like claude.ai: the tile rises in at once with a soft shimmer while it loads, then the page preview fades in from blur.
- The + button of the Generate composer opens a claude.ai-style menu: add files or images (now Ctrl+U), or mention a note or document with @.
- In a folder, "New quiz" sits in the header between the view tabs and the menu, instead of the full-width "Add content" bar above the quizzes.
- The quiz editor shows each question as it looks once answered and corrected, and you edit it right there: click a text to change it, click an answer's letter to mark it right, hover to add or remove an answer, click to reorder or re-pair; rarely used fields are under More.
- In the editor, the correct answer, options, orderings and matchings are changed directly in the question's corrected render.
- Quizzes are written in markdown everywhere, like Discord and Obsidian: generation no longer produces HTML, and quizzes that contained HTML open in the editor as markdown.
- A quiz page is laid out like StudySmarter: the back arrow above the title, the folder under it, then a line with the mode, the number of questions and where the quiz comes from, ending with Edit, Start the quiz and a ⋮ menu, then a search box that filters questions by their text and options, accents ignored, above every question shown in full as a card in a grid, each card scrolling on its own. Answers are still never shown there.
- The colored choices of Add content and of Create a folder carry a soft glow of their color rising from the bottom, which brightens on hover.
- The quiz editor was redrawn: the same header as the quiz page (title, folder, Done and Start as raised buttons), question cards like the grid's, forms in named sections with calmer fields, an icon toolbar for formatting, answers marked right by a green switch instead of full red and green boxes, and the blue arrows of the quiz to move between questions.
- Hint and I don't know are now one help button that goes up a step: Hint first, whose text then stays under the question instead of opening a window, then I don't know where it applies. The button is a neutral pill you press down, with an amber bulb or a question mark.
- Start the quiz, on a course page, and the next step button of a folder (Resume, Review, Learn or Practice) are blue buttons raised above their edge that sink when clicked, with a light that sweeps across them every few seconds.
- The previous and next arrows of a question, its main buttons (Check, Flip, Show score, Try again) and the question tabs (Q1, Q2… Results) are buttons you press down: a darker edge under them, and they sink when clicked. The quiz now uses one blue and one green everywhere, both dark enough for white text to read clearly: the selected answer, the arrows, the main buttons and the current tab share the same blue (the selected answer was a lighter sky blue), and correct answers and Results the same emerald; the current question is the only solid blue tab, answered ones are tinted blue, right and wrong ones green and red, and Results is a deep emerald.
- In a Learn, moving on from a question asked before the lesson without answering it counts as "I don't know" instead of stopping you with a message.
- The Learn and the Practice of a same course show as one card on Folders and on the home page. Every quiz card now shows its title and total number of questions, a progress ring with its percentage (blue in progress, green mastered), and one pill per mode that starts that mode; hovering a pill gives its number of questions. The status badge and the buttons inside the card are gone. A setting keeps Learn and Practice apart, and cards inside a folder no longer repeat the folder name nor show the ring, whose details are in the folder's Progress tab.
- Inside a folder, the title keeps the folder color but loses its dark shadow, its icon glows softly; the back arrow, redrawn, sits above the title, the quiz and mastered counters leave the header. A Content | Progress switch sits next to the title: Content opens on two buttons side by side, Add content and a button for the next step, which resumes a quiz you left unfinished first, then reviews the questions due today in the folder, then the next unfinished Learn, then Practice, then the quizzes and the resources, over the full width; Add content replaces the New quiz button and gathers everything a folder can receive: drop or upload files, add a link, generate a quiz with AI, create a blank quiz, import a shared quiz, create a note; Progress shows the folder's ring and three tiles (mastered, in progress, not started) instead of the side panel, then what is due for review today in this folder with a Review button, the exam date (added or changed from there), and every course with its Learn and Practice progress.
- Inside a folder, Documents, Links and Notes share one dashed tile with a tab for each, instead of three stacked frames, with the tab's button (Upload files, Add a link, Create a note) at the top right; the folder remembers the last tab opened.
- The Folders page can be grouped by Recent (the default) or by Folder, which puts each folder under the folder that contains it; grouping by course unit moves to a Custom section of the menu, since it depends on your own course.
- A folder without a chosen icon gets one that fits its name instead of a book everywhere: a bug for Ethical Hacking, blocks for software architecture, a terminal for scripting, a router for networks, a radar for technology watch. The icon picker offers about a hundred icons grouped by theme.
- Generated quizzes put code, commands, identifiers and paths between backticks, so they show in a code font and Python names such as __init__ keep their underscores.
- A timed quiz opens on a screen that announces the timer (duration, number of questions, one Start button) instead of asking to choose between learning and exam mode.
- Question cards show a single plain label (the question type, or In your own words) instead of type and role badges.
- The button that opens a quiz in the editor now reads "Edit".
- Easier reading in a quiz: the question text is larger than before and its title smaller, and the note's location under the quiz title uses the interface font instead of a code font.
- Code blocks in quizzes use a Tokyo Night theme with an embedded JetBrains Mono font and syntax highlighting, and generated quizzes always name the code language.
- Math in quiz text is set in the typeface of mathematics, Computer Modern, as in LaTeX, exam papers and Obsidian: digits, signs and variables alike, slightly larger than the sentence around it.
- A generated Learn note now stays short: at most 20 questions unless the course truly needs more, and a Practice bank holds 10 to 20. Every question asked before the reading comes with a hint, and a note that lacks one says so.
- The quiz no longer shows "Slice N of M" above a Learn question: only its role remains, and "In your own words" is now named as such instead of "Check".
- A numeric question written with math now opens the equation editor and its math keyboard. The answer can be typed as a number, a fraction, a power or a product (3 × 255, 3/4 as a fraction, 2 to the power 10) and is still compared by value, within the question's tolerance.
- Learn and Practice now show as a badge on quiz cards and on the quiz page, instead of in the title. A Practice bank also finds the Learn note of the same source when the request had no attachment.
- On quiz cards, the question type is now an icon before the question count, named on hover, instead of a second badge.
- Labels, badges and section titles are no longer forced to all caps.
- The quiz page opens on a sheet: on the left the folder, the title, the goal and the question count on one line (hovering them explains the mode and names the question type), the model that generated the quiz with the date below it, the progress once started, a large Start button and the editor; on the right every question, readable at a glance and without the answers, along a numbered path with its type icon and, in a Learn note, its role; short choices sit side by side, long ones in a column, and only the list scrolls. Clicking a question makes the Start button shine instead of opening it, the same shine that plays on arrival and every few seconds, and leaving the editor returns to the sheet. The stat tiles under the title are now one line of text, and models show their readable name (Sonnet 5 rather than claude-sonnet-5).
- The Practice hint now says the bank prepares you for your exam, rather than promising your exam's format.
- The quiz mode picker in the editor offers Learn and Practice, and no longer shows the Quiz, Lesson and Exam modes or their timer settings.
- Edit is a neutral raised button next to Start the quiz, the question grid shows at most three columns, and every card has the same height, its extra content scrolling inside it.
- The editor's text fields show their text as the quiz will: code as a code pill, bold, italic and formulas rendered. The markdown signs (backticks, stars, dollars) only reappear around the cursor, like in Obsidian.
- Generating a quiz no longer opens a blocking window: each request appears as a sent message under the composer, you can keep sending more while one is running, and they run one after another in a queue you can cancel. If a generated quiz cannot be saved, it stays on its line: save it again or open it without saving, without generating it twice.
- In Learn quizzes a reading is no longer counted as a question: it has no number, and its tab is a book. Every reading is its own screen, after the "before the reading" questions, shown in full without a scrolling box, and is never repeated above a question. Only short steps, or steps marked as a method to apply, are shown open above the first question that follows.
- Writing an answer in your own words no longer has a Check button: you write it and move on, and it self-assesses on the results screen instead, where each written answer shows what you wrote, the correct answer, the explanation, and two icon-only buttons to mark it right or wrong; a written answer left unassessed doesn't count against your score.
- The application menu lights one row at a time, the one under the pointer or reached with the arrows, and its Display submenu no longer has an Interface scale list: Ctrl + wheel still zooms.
- A course card's play button takes the colour of its folder, lightened so that a dark folder colour stays readable.
- Settings are reorganised in two panes: General, Folders, AI, Appearance and Languages on the left, one category at a time on the right, each setting a row with its name and help on the left and its control on the right; on/off settings are switches.
- In a fill-in-the-blanks, what you type starts at the left of the blank instead of its middle, and once corrected a right blank shows only its answer in green, without a box around it; a wrong one keeps its red box and the right answer next to it.
- A timed test's clock is a pill at the top right, on the line of the close cross and the title: a ring that empties as time passes and the time left, amber from half the time, red in the last fifth, instead of a track across the quiz above the question dots.

### Fixed
- "Check for updates…" in the application menu no longer lands on Settings with nothing to say: it checks and tells the outcome in a notice (up to date, a version downloading or ready to install, or why the check failed).
- The back arrow of the quiz editor returns to the quiz's page, as "Done" does, instead of closing it and going back to the folder.
- "Try again" then reaching the score again now counts the new attempt in the Progress tab and in spaced review; it counted only the first one.
- Moving to another question no longer makes the quiz as tall as its longest reading for the length of the slide, and no longer flashes a scrollbar at the end of each move.
- Fill in the blanks with a blank inside a formula ($du = ▢ dx$) shows the formula around the blank instead of raw LaTeX, and a blank whose answer is itself written in LaTeX (a fraction) is a blank again.
- An answer typed in the equation editor is no longer marked wrong for how the editor writes it: a derivative prime (f'(3) = 6), a decimal comma (1,5 for 1.5) and a fraction typed with a slash (15/7) now match the expected answer.
- A numeric answer given in percent counts as a percent: 62,5 % is accepted for a probability of 0.625, and 0,625 % no longer is; a question whose unit is % still reads 25 % as 25. A number starting with its decimal point (.49) is read too.
- A revealed hint no longer fades in again each time you pick another answer: only a newly revealed level appears with its animation.
- A quiz page shows image answers as thumbnails instead of their raw text, and labels an equation as Equation and a program output question as Program output instead of Free text and Bash terminal.
- Opening or closing a quiz no longer lets a band of wallpaper open between the page and the quiz sliding over it.
- "What does this program print?" on C, C++ or any language other than Python: the answer field sits right under the code, as for Python, instead of a tall separate box.
- Fill in the blanks on code is shown as one code block that keeps its indentation, instead of one spaced-out line per paragraph with the loop body at the level of its `for`. The "Fill in the N blanks" banner above the text is gone.
- Move to no longer reports a failure when the quiz did move, if its old file had already disappeared at the last moment; and a failed move can no longer remove another file created under the same name in the meantime.
- Moving a folder to another vault (Move to in its menu) failed with "already exists" whenever the folder was not at the root of its vault; the current vault is no longer offered as a destination.
- Inline code containing a dollar sign, such as `$HOME` and `$PATH` in the same sentence, is shown in full instead of losing part of the text.
- Going back from a quiz started from a card (its Learn or Practice pill, the next step button of a folder, the home page) now returns to that quiz's page, whose back arrow returns to its folder, instead of the list of folders.
- The AI tools (Claude Code, Codex, Antigravity) can only be started with the exact options Neo Quiz uses for a generation: an option that would let them run commands on their own is refused.
- Opening a file from a quiz refuses more kinds of programs and scripts, including when the name ends with a dot or a space, which Windows ignores.
- A typographic apostrophe (’) in a translated message or a folder path no longer breaks the scripts that install and connect the AI tools, and can no longer be used to run something else in them.
- Importing a shared folder or quiz only brings in its notes (.md): any other file in the archive is left out.
- "Create with AI" from a folder no longer keeps the files of the previous folder in the request.
- A quiz copied from a website is read even when the model forgot a comma between two fields or inserted section headings between questions, instead of being rejected.
- A Learn path whose model forgot to mark it as Learn is saved as Learn, not as a Practice bank.
- In Learn quizzes, a "from memory" matching, ordering or fill-in question keeps its real interaction instead of turning into a free-text answer.
- A terminal question whose language is a real program (Python, Java…) is now an editable code block labelled "Program output", instead of a command prompt ("C:\>") that suggested typing a command; real shell prompts (cmd, PowerShell, bash) keep an adapted prompt (`C:\>`, `PS>`, `$`).
- Every written-answer field now starts at the height of the expected answer (one to a few lines) instead of always opening ten lines tall, and grows as you type.
- A single-line code block (```` ```python … ``` ````) inside an ordering item or an option is shown as inline code, syntax-highlighted when the language is recognized, instead of showing its raw backticks.
- The explanation shown after correcting a question now uses the same font and size as the question text, instead of a smaller, harder to read one.
- `\neq`, `\ne`, `\notin` and `\not=` now show their diagonal stroke instead of an empty box.
- A terminal window no longer flashes on screen when the app checks the Antigravity account (Settings, generation): Antigravity's own background update check, which opened it, is now turned off for the processes the app launches. CLI account status also loads in the background right after launch, so Settings shows it immediately.
- Coming back from a quiz's page to its folder, the Documents, Links and Notes tile no longer blinks out and back in at the end of the motion.
- Folder and quiz page transitions: nothing lights up under a still pointer while pages slide; slowed down or paused (DevTools), the motion is no longer cut short and jumps to its end; going back, the page slides out as whole glass instead of fading into a half-frosted double image; a folder's back arrow fades in with its page; and the shine of a Resume button no longer jumps at the last frame.
- A paid assistant hidden from the generation menu shows as off when Settings open again, instead of always on; and the wallpaper row no longer shows a remove cross when no wallpaper is chosen.
- The search field of a quiz page gets one clean blue edge with a soft glow when focused, instead of two blue outlines one inside the other; and in a narrow window its counts ("16 questions · 4 readings") drop under the Learn | Exam selector instead of sliding under the search field.
- An open folder's title shows the same icon as its card: a folder named after its subject ("XTI301 - Python") showed its braces on the card but a book on its own page.
- Screen readers announce the Name and Weight fields of the exam window by their label, instead of an unnamed field and "2".
- An empty equation answer field shows "Your answer..." like the other answer fields, instead of nothing that says you can write in it.
- Leaving the Generate page during a generation and coming back no longer makes it forget the chosen AI tool ("Choose a provider"): a tool busy generating was taken for a missing one.
- In a Learn, a recall question whose choices are the question itself ("Which of these statements are true?", or any multiple-choice recall) keeps its choices instead of turning into a free answer whose statements had disappeared; generated single-choice recalls are now written to be answerable without their options.
- A Learn reading that compares three things or more in a table uses the card's full width, instead of squeezing the table into the reading column one word per line.
- Generate no longer takes an attached .html file for a web development course when the file's name, the destination folder or the request name another subject: a Python revision sheet saved as a web page sent to a Python folder is Python.
- Deleting one quiz of a course card names it with its type in the confirmation (« CM1 (Learn) »), since the Learn and the Test of a course share their title.
- Generated quizzes write code in a question's title between backticks too, so a title such as « The `__name__` test » no longer shows "name" in bold.

## [1.19.0] - 2026-09-23

### Added
- The Generate page has a Learn | Practice switch: Learn builds a step-by-step learning path through a course, Practice an exam-style exercise bank. The number of questions and their type can be left on Auto.
- Generated notes are named after their source: "<course> — Learn" and "<course> — Practice". A Practice bank points each question to the part of the Learn note that teaches it, and anything missing from a generated note (explanations, reading, recall) is reported by name.

### Fixed
- A question no longer turns into a blank page after going to the next question and back.
- Math formulas in the app are now laid out properly: exponents, fractions and roots no longer collapse into plain text, and \dots (…) is displayed instead of an error.
- Reading cards of a Learn note no longer carry two empty answer options.
- The Claude Code model list now follows the model catalog that Claude Code downloads itself, like Codex: new models (such as Opus 5.5) appear with their exact names as soon as the command-line tool knows them, and older ones move under "More models".

### Changed
- In the Claude model menu, a model that requires usage credits (such as Fable 5.1 on a Pro plan) is shown greyed out at the top of the list and can no longer be picked; a saved choice falls back to the default model. Only the newest model of each family stays in the main list, older ones move under "More models".
- The model list updates on its own as soon as Claude Code or Codex refreshes its model files, without reopening the menu. It never runs the command-line tool to do so.
- The side rail no longer shows the app logo above its buttons.

## [1.18.0] - 2026-09-23

### Added
- Every question now has previous and next arrow buttons under it, in every question type. On the last question, the next arrow takes you to the submit screen or your results, like the right arrow key.

### Changed
- The installer no longer asks for administrator permission when you click Install: Neo Quiz installs in your user folder, which needs none. The Windows permission prompt only appears if the chosen folder requires it.

### Fixed
- In the preview of a video tile, the YouTube link is now clickable and opens in your browser.

## [1.17.0] - 2026-09-23

### Added
- A YouTube link pasted into the prompt now becomes a video tile in the composer: the video's transcript and description are read in their original language and attached to your request like a document, for command-line and web channels alike. Reading videos requires yt-dlp, which the app offers to install from its official release the first time. A link from another site still tells you, under the prompt, that it will not be read.

## [1.16.0] - 2026-09-22

### Changed
- The installer window now appears the instant you open `NeoQuiz-X.Y.Z.exe`, in its final dark style, instead of a light progress box followed by several seconds of waiting. The download is larger (about 310 MB instead of 100 MB) because the installer no longer needs to decompress itself before showing anything.

## [1.15.0] - 2026-09-22

### Added
- The assistant menu marks every channel a free account can use with a "Free" badge, and a new "Paid assistants" settings section lets you hide the subscription-only assistants (Claude Code, Codex CLI) from that menu. Hiding the one you were using falls back to the first free assistant instead of leaving a dead selection.

### Fixed
- The app window now appears much faster on first launch: the file watcher no longer crawls and monitors `.git`, `.obsidian`, `node_modules` and other hidden folders it was going to discard anyway.
- The app window now appears noticeably faster on cold starts: the file watcher's initial scan used to run before the window was shown and slow that down, it now starts right after instead.
- Generating a quiz through a web channel (Mistral) no longer occasionally leaves the prompt box empty: the paste is now retried if the page redirects right after the first attempt, and each attempt replaces any text already there instead of risking a blind keystroke into the wrong window.
- The retried paste above no longer overwrites text typed in the meantime, and no longer keeps running in the background after the action is cancelled.

## [1.14.1] - 2026-09-21

### Fixed
- Stopping the wait for a website now shows the actual website name in the confirmation title instead of the raw `{site}` placeholder.
- Stopping the wait for a website no longer hides your browser window from the desktop and taskbar while its sound keeps playing: the window is properly restored to its previous state and guarded against being minimized or hidden during focus transitions.

## [1.14.0] - 2026-09-21

### Changed
- Claude Code and Codex show their official logos in full color in the assistant menu, instead of the single-color silhouettes.

### Fixed
- In the waiting dialog, only "Send the prompt" carries the blue accent now — the site name after it reads in the normal ink.
- Every numbered step of the waiting dialog highlights its own action in blue: "Drag the file below onto the page" no longer reads as plain text next to the copy step that was already blue.
- Stopping the wait for a website no longer leaves your browser window minimized with its sound still playing: the window is always brought back visible at its place, without stealing focus from Neo Quiz.
- When Neo Quiz starts your browser itself, your prompt now reaches the page on the first try: the side-by-side layout no longer targets the invisible window the browser shows while it is still starting up.

## [1.13.0] - 2026-09-21

### Added
- Mistral joins the list of assistants you can send a quiz prompt to, through chat.mistral.ai. It is the one with a student price in France, and its free tier is enough to generate a quiz.

### Changed
- The assistant menu now shows each command-line tool's own logo next to it, instead of repeating the brand's.

## [1.12.1] - 2026-09-21

### Fixed
- Your Antigravity quota now appears by itself: clicking the usage icon opens the CLI and runs `/usage` for you, instead of leaving you to type it.

## [1.12.0] - 2026-09-21

### Added
- Settings now list your Claude Code, Codex, Antigravity and Ollama CLI accounts with the address each one is signed in with, and let you sign in and out directly without opening a terminal.
- Every connected account gets a usage icon: hover it for Claude Code and Codex to see the five-hour and weekly windows with their reset times, click it for Ollama to open your usage page on ollama.com, and click it for Antigravity to open its CLI, where `/usage` shows your quota.
- Signing in to Antigravity now says up front that the link Google gives you is only valid for a minute, and offers you a fresh one instead of leaving you on a window that no longer responds.

## [1.11.0] - 2026-09-20

### Added
- Updating Neo Quiz no longer leaves an empty screen: a small window in the installer's own style stays on screen while the update installs, and steps aside by itself the moment Neo Quiz reopens. It costs nothing to show — the window runs from a mirror of the installation made of hard links, so not a single byte is copied — and if that mirror cannot be made, the update proceeds silently as before rather than being held up.
- Gemini joins the providers, between ChatGPT and Perplexity, with its two channels: Antigravity CLI, Google's terminal tool that generates with your Google account (Gemini CLI itself stopped serving personal accounts, free, Pro and Ultra alike, on June 18, 2026), and gemini.google.com. The CLI installs from the app like the others, with Google's official installer, and its model list comes from the tool itself ("agy models"), so a new model appears without an update.
- The header of a quiz page now shows when it was generated: the tile that named the model carries the exact date and time underneath, with the logo of whoever generated it.
- Perplexity can generate a quiz from the web too: picking "perplexity.ai" opens it with your request already written, waiting for you to send it. Perplexity's usual link ("?q=") searches straight away, which would leave no time to attach a course; Neo Quiz uses the one that only fills the box.
- ChatGPT can now generate a quiz from the web too: picking "chatgpt.com" opens chatgpt.com with your request already written in the composer, and the answer you copy comes back into Neo Quiz, exactly like claude.ai. ChatGPT shows no warning banner above the request, so no dialog is shown when you pick it.

### Changed
- In a provider's submenu, the website now comes before the command-line tool: it works right away, for everyone, without installing anything.
- The submenu always opens on the right of the menu, the way its arrow points: the menu itself now leaves room for it, shifting left when it sits against the window's edge. It used to flip the submenu to the left, or lay it over the menu.
- "Claude Code CLI" is back to "Claude Code" in the menu.
- Connecting Antigravity CLI needs nothing typed in the terminal: the window opens the Google sign-in page in your browser by itself, waits for you to allow it, and closes once Gemini has answered.
- The install dialog no longer closes as soon as the tool is detected: it says "Signing in to your account in the terminal…" and stays until the terminal window has closed, so the sign-in that follows the installation is never mistaken for a missing step.
- While a tool installs or connects, Neo Quiz moves to the right half of the screen and the terminal window takes the left half, so both stay visible; Neo Quiz comes back to its place when the terminal closes.
- The PowerShell window that installs or connects a tool now counts down "3... 2... 1..." before closing on success, instead of vanishing after two silent seconds; and if anything goes wrong in it, it stays open on the error instead of closing. Its full output is also kept in a file (neo-quiz-installation.txt in your temporary folder), for the case where the window is gone before you could read it.
- The "Generated" folder no longer shows the Documents, Links and Notes sections: only generated quizzes are ever written there, so the three boxes stayed empty for good. Every other folder keeps them.
- In that same folder, the header button is now "Generate" and opens the Generate page, instead of "New quiz" which offered to create a blank quiz or import one, neither of which lands there.

### Fixed
- Ollama's cloud model list keeps itself up to date again: the app asks ollama.com for the current catalogue when Ollama is selected (at most once every six hours), so a newly published cloud model such as DeepSeek V4.1 Flash shows up in the model list without an update of Neo Quiz. The refresh used to live in the plugin's settings tab, which the reader plugin no longer has, and nothing had taken over. The whole cloud catalogue is now listed after the default selection, on every plan: a paid account only ever saw the seven default models, and a free account never saw a paid model outside them; on a free account, the paid ones still go to "More models" with their badge.
- A newer version of one variant no longer removes the others: DeepSeek V4 Pro stayed in the list when DeepSeek V4.1 Flash came out, and Kimi K2.7 Code is no longer treated as an old version of Kimi K3. Only genuinely superseded versions leave (GLM-5.2 for GLM-5.3, DeepSeek V4 Flash for V4.1 Flash).
- A quiz generated from a website no longer shows its channel's internal name twice ("chatgpt-web" over "CHATGPT-WEB"): the tile reads "chatgpt.com", the name of the site itself. A quiz generated by a CLI still shows its model.
- The installer now shows a window right away instead of looking like nothing happened: it used to unpack itself in complete silence, which on a slow or nearly full disk lasted long enough that people relaunched it or gave up. A small progress window appears in under a third of a second and steps aside once the installer itself is on screen. The file to download is 14 MB lighter as well, and unpacking writes 385 MB less to the disk, so the installer is ready sooner and needs less room while it works.

## [1.10.0] - 2026-09-19

### Added
- The AI now names the quiz it generates: the file takes the title the model chose ("Python : types, listes et exceptions") instead of the first line of your request. If the model gives no title, the request is used as before.

### Changed
- The AI only generates fill-in-the-blank questions for a language quiz (vocabulary, grammar, a passage in the language being learned), where that format actually appears in exams; never for science, programming, law or other subjects. Existing quizzes are unchanged.
- Confirmation dialogs ("Delete quiz", "Delete module", "Delete question") follow the standard destructive-confirmation layout: a red icon in a tinted disc, the title and message beside it, "Cancel" and a red "Delete" on the right, with hover, press and keyboard-focus states.
- Deleting a quiz can be undone with Ctrl+Z (the "Quiz deleted" message says so): the note comes back as it was, with its statistics. A note that changed in between is left alone. Works for a whole module too.
- When you copy the answer from claude.ai, the waiting dialog turns into "Answer received" with a check mark and the name of the quiz being created, then closes on the quiz page, which slides in. Before, the quiz page replaced the dialog in the same frame.
- The update indicator in the rail now works like Neo Calendar's: while the new version downloads, a small blue pill above Settings shows the percentage; once it is ready, the pill becomes the update icon and "Update" appears under it on hover (and once, on its own, when the download finishes). Clicking installs and shows "Installing…".
- In the Ollama model menu, the selected model is marked by its cloud icon turning blue instead of a check mark, and paid models in "More models" can no longer be selected: clicking one opens Ollama's pricing page.
- Each step of a generation (generating, error, waiting for sign-in, waiting for claude.ai) now appears in a centered dialog. Closing it stops the generation, or cancels the wait, and your request goes back to the composer.
- When you generate with claude.ai, Neo Quiz moves to the right half of the screen and opens your browser on the left. When the answer arrives, Neo Quiz returns to its previous size, centered, in front, and the browser window goes back to where it was, maximized if it was.
- Files attached to a claude.ai request are no longer pasted into the prompt as text. The waiting dialog shows them as stacks of pages that you drag onto claude.ai, all in one gesture, so a PDF arrives as a PDF. They sit on a single row of equal frames; hovering one fans out every stack and turns the other names blue, since they all leave together.
- While you drag files onto claude.ai, the image under the cursor is a fanned stack with the file you grabbed on top and, as in File Explorer, the number of files in a blue badge.
- While a request is being generated or waits for claude.ai, the composer keeps it (text and attachments) behind the dialog, with the send button greyed out, instead of emptying itself and showing the request in a bubble. It is cleared once the quiz is created.
- On claude.ai, the provider button now reads "claude.ai" next to the Claude logo instead of "Claude · claude.ai".
- The cross that cancels a generation or a wait turns red like the close button of a Windows 11 title bar, and its "Cancel" tooltip looks like a Windows 11 tooltip.
- Images now work with claude.ai too: they are dragged along with the other files. In the composer, an image is a card of the same size as a document's, next to it, and clicking it opens a preview.

### Fixed
- A fill-in-the-blank question whose statement repeated the text with its {{blanks}} no longer shows it twice: only the instruction stays above the blanks.
- Deleting a generated quiz now moves its note to the recycle bin: the note was left behind with only the technical header Neo Quiz had written, still listed as a quiz, and deleting it again said "no block found". Such a leftover note is now removed too.
- The format name "quiz-blocks" no longer appears in the app's messages: "No quiz found in this note", "already contains a quiz".
- An answer copied from claude.ai is now recognised even when the model rewrote or dropped the token on its first line (Haiku did both): any copied JSON5 array of questions is taken as the answer. Only what you copy after clicking Open counts: what was already in the clipboard at that moment (the prompt, the answer of an earlier generation) is never taken, so an old answer no longer creates a quiz before you have even sent the request.
- A quiz whose question shows a code block (a Python snippet, for instance) was rejected as "text instead of a quiz": the code block inside the question was mistaken for the block around the whole answer.
- A long file name no longer hides its extension: it is cut in the middle ("GNU dd…let.md") in the files to drag onto claude.ai.
- The outline of the composer no longer changes as the mouse moves: hovering and clicking give the same outline, and it only goes away when you click elsewhere on the page, not when you open one of its menus.
- In the files to drag onto claude.ai, the scroll bar no longer vanishes under the mouse.
- A course PDF sent to claude.ai no longer goes through the clipboard: the request stays in the link as long as claude.ai accepts it, instead of stopping at the much shorter limit of the Windows command line.
- Generating with claude.ai from a long request (files attached, so the prompt travels through the clipboard) failed at once with "JSON5: invalid character 'Y'": Neo Quiz mistook the prompt it had just copied for the answer. It now ignores the text it copied itself and waits for the real answer.

## [1.9.0] - 2026-09-19

### Changed
- Every dialog in Neo Quiz now looks and moves like a Windows 11 dialog: a light dark backdrop without blur, and the dialog settles into place from slightly larger instead of sliding up. The quiz hint window follows the same style.
- "Waiting for sign-in" now appears in a centered dialog; closing it cancels the wait.
- The "Install" button in the provider menu shows that it was pressed before the install dialog opens.

### Fixed
- In the provider menu, only the "Install" button opens the install dialog, and it lights up only when you hover it, not the whole line.
- The "Waiting for sign-in" screen is centered like the rest of the Generate page, instead of stuck to the left. Once the account is connected it says "Account connected." and no longer "Sending your request again…" when there was no request to send.

## [1.8.0] - 2026-09-19

### Changed
- In the provider menu, a provider that is not installed shows an "Install" button instead of a red dot. It opens the install dialog, where you can install automatically or follow the manual steps.

### Fixed
- Once your account is connected, Neo Quiz comes back to the front, ready to generate. While it waits for you to sign in, it no longer also shows "not connected" under the composer before noticing the sign-in.
- Installing Codex automatically no longer stops on "Start Codex now? [y/N]": the window goes straight on to signing you in.
- After "Install automatically", the dialog closes by itself once the tool is detected, and the tool you installed becomes the selected provider as soon as your account is connected. You install Claude Code, Codex or Ollama to use it: no extra click to pick it afterwards.
- On a free Ollama account, the model menu now lists only the cloud models your account includes; paid ones move to "More models", with a Pro badge and an Upgrade link. Neo Quiz finds out which is which by asking Ollama for each model, without generating anything or using your included usage.

## [1.7.0] - 2026-09-19

### Added
- Neo Quiz now checks that your account is connected as soon as you pick a provider, and again when you come back to the window, instead of waiting for your first quiz to fail. When it is not, a notice under the composer offers "Sign in": a terminal for Claude Code and Codex, your browser for Ollama (cloud models need an Ollama account; no command to type).
- On a free Ollama account, cloud models that need a paid plan carry a "Pro" badge and an "Upgrade" link in the model menu, like claude.ai does. Neo Quiz learns which ones from Ollama's own recommendations and from the models it has already been refused.

### Changed
- "The Codex CLI is not installed" reads "Codex CLI is not installed".
- The note about the red warning that claude.ai shows above a question sent from Neo Quiz now appears once, in a dialog when you pick claude.ai in the provider menu, with a "Don't show this again" box, instead of on every waiting card. It uses claude.ai's own colors so you recognize the banner there.
- While Neo Quiz waits for the answer from claude.ai, it now shows a small centered dialog instead of a full-width card: one sentence ("Send the prompt on claude.ai, then copy the answer"), a single "Reopen claude.ai" button, and waves around the icon instead of the generation shimmer, since nothing is being generated here. Closing the dialog cancels the wait; its close button turns red and says "Cancel" on hover. Your request no longer shows as a sent message bubble for a website, only for providers that generate inside Neo Quiz.

### Fixed
- The PowerShell window that installs or signs in to Claude Code or Codex now finds the tool it just installed (it looks in the same folders Neo Quiz does), only says "connected" when the sign-in actually succeeded, and closes by itself two seconds later. When something fails, the window stays open with the error instead of a false success message.
- With a free Ollama account, picking a model that needs a paid plan now says so in plain words, with an "Upgrade" button, instead of a generic HTTP 402 error. Neo Quiz remembers it and marks that model in the menu next time.
- Switching provider while "Waiting for sign-in" was shown left that card on screen, still watching the previous tool. It is dismissed now.
- Right after "Install automatically" finishes, the page waits for the sign-in that the same window is already asking for, instead of leaving you to discover it at the first quiz.
- The cloud icons in the Ollama model menu line up in one column again.

## [1.6.0] - 2026-09-18

### Added
- Generate with claude.ai, from the provider menu: the site opens with your question already typed in, you send it and copy the answer, and the quiz is created in Neo Quiz on its own. The menu now lists one line per brand (Claude, ChatGPT, Perplexity, Ollama) and lets you pick the channel, the CLI on your machine or the website, on a second level. chatgpt.com and perplexity.ai are listed but not wired up yet.

### Changed
- `NeoQuiz-X.Y.Z.exe` now installs the version its name says. Until now every installer read the latest release, so an older one you had kept would silently install the newest version. From this release on, the download page lets you pick any version from a menu on the Windows tile, and every pick gives you the same installer window; versions published before this one are not offered, because their installer would not keep its word.

## [1.5.0] - 2026-09-18

### Changed
- The install window carries the provider's logo, in its brand colour, next to the title, and says less: the sentence under the button repeated word for word what the Windows confirmation says two seconds later, and the four manual steps are down to one line each.

## [1.4.0] - 2026-09-18

### Fixed
- The "Install manually" section of the install window is readable again: its heading is back on one line (the chevron used to stretch over the label), the command no longer breaks in the middle of a word, and the copy button sits inside the code block, appearing on hover like in Obsidian, instead of overlapping its own label below the block. The collapsible heading and the copy button now show a hand cursor.

### Changed
- Neo Quiz installs for your account, in `%LOCALAPPDATA%\Programs\Neo Quiz`, instead of `Program Files`. Windows no longer asks for administrator rights: not when you install it, and above all not on every update, which now applies with a click and a restart.

**Uninstall your current version once before installing this one.** Windows picks the install mode from what it finds in the registry, so an existing "for all users" install keeps asking for elevation whatever this version does. Your settings and your open folders are kept.

## [1.3.0] - 2026-09-18

### Fixed
- Installing a CLI automatically now runs *exactly* the command the dialog shows you. For Codex the two had drifted apart, and the one the terminal ran could fail (`OSArchitecture` not found) on a machine where the printed one installed fine.

### Added
- When a generation fails because the CLI account is not signed in, the error card now offers **Sign in** instead of *Try again*: Neo Quiz opens a terminal on `codex login` (or `claude auth login`), waits while you sign in, shows you the moment it detects the account, and sends your request again by itself.

### Changed
- The installer download is 273 MB lighter: `NeoQuiz-X.Y.Z.exe` was stored uncompressed (371 MB) and is now compressed (97 MB). It self-extracts in a few seconds on first launch instead of not at all.
- Releases are Windows only from now on: the Linux job is asleep (kept commented in the workflow), and the download page's Linux tile points at 1.2.0, the last release with Linux packages.

## [1.2.4] - 2026-09-17

### Fixed
- The release packages are attached again: the upload step no longer depends on a third-party action whose floating tag broke every large upload (1.2.1, 1.2.2 and 1.2.3 shipped incomplete).

## [1.2.3] - 2026-09-17

### Fixed
- The Linux packages are attached to the release again: the release workflow listed the same AppImage twice, and the two concurrent uploads of the same file failed the job (1.2.1 and 1.2.2 shipped without their Linux packages).

## [1.2.2] - 2026-09-17

### Fixed
- The install command in the install window is syntax-coloured (command, flags, string, URL) instead of plain grey text.

## [1.2.1] - 2026-09-17

### Fixed
- The install window's "Install manually" section no longer looks like a grey folder header with a stray count.
- A provider that is no longer installed is no longer kept as the selected one: the selection goes back to "none" instead of showing a model nothing can run (settings survive a reinstall, so a previous choice used to stick).

## [1.2.0] - 2026-09-17

### Added
- Install Claude Code, the Codex CLI or Ollama from the app: a provider that is missing opens a window that explains what it is, installs it in one click (PowerShell opens with the official installer) and detects it once it is there. Manual steps stay available.

### Changed
- The hint under the composer no longer shows a raw command; it opens the same window.
- The welcome screen no longer shows a code block: it offers to generate a quiz, create an empty folder, open an existing folder or import a quiz.
- The "+" button of the composer opens the file picker directly; "Add notes" is gone (use "@" to attach a note). The shortcut is Ctrl+E.
- The note preview hides properties by default (a button shows them), keeps file links readable and renders callouts like Obsidian.

### Fixed
- The dots in the AI provider menu line up whatever the length of the status text.
- The "Add files" shortcut now works in the app.
- A PDF added with "Add files" can now be opened from its preview, like one attached with "@".
- Two destination folders with the same name (two "Generated") are told apart: each entry shows its folder icon and the root it belongs to.

## [1.1.0] - 2026-09-17

### Added
- Thirty-five built-in wallpapers, five per theme, with a picker in Settings; a folder of your own images still works.
- "Open an existing folder" when creating a folder: pick any folder you already have, an Obsidian vault folder for instance.
- A destination folder for generated quizzes, chosen in the generation options.
- A folder page lists its documents, links and notes below its quizzes; "Create with AI" from a folder attaches them for you.
- PDF attachments: their text is extracted and their first page shown on the card; a click opens a preview.
- A rendered preview of attached notes (headings, lists, callouts, tables, code).
- Folder cards show their path, and the folder can be opened or its path copied from the card menu.

### Changed
- The "Generated" folder is a staging area, not a subject: no progress panel, a sparkles icon.
- The AI provider menu shows a dot only when something is wrong (server stopped, not installed).
- Attachments in the composer are cards, like on claude.ai.
- Two play modes, Learn and Exam; "Practice" is gone.

### Fixed
- Creating a new quiz inside a nested folder failed.
- Folder cards no longer jump on hover, and their glow no longer switches off.
- Two neighbouring folder cards no longer get different widths.

## [1.0.3] - 2026-09-16

### Added
- Linux packages: AppImage (x86_64 and ARM64) and a .deb, with automatic updates for both.

### Fixed
- The installer shows real progress instead of an idle bar that jumps to 99 %.
- Running the installer over an existing installation now says "Neo Quiz is already installed" and offers to open it.
- The installer window no longer flickers while downloading.

Version 1.0.2 was withdrawn the same day; its changes are part of 1.0.3.

## [1.0.1] - 2026-09-15

### Added
- A Language setting (auto, English, French) in Settings › General.

### Changed
- The installer is redesigned after Google Play Games: one window, one button, the install location and the disk space on one line.
- The installer reads the release manifest directly and no longer depends on the GitHub API rate limit.

### Fixed
- The application window stays hidden until it is ready to be shown.

## [1.0.0] - 2026-09-13

### Added
- The Neo Quiz desktop app, independent from the Obsidian plugin: read, review, edit and generate quizzes from the folders you open, with automatic updates.
