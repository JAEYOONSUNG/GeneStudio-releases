# Gene Studio

A plasmid workbench that runs in one file — circular and linear maps, an
annotated sequence view, restriction digests with a simulated agarose gel, PCR,
cloning, Golden Gate assembly, guide RNA design and Sanger `.ab1` review — by
**Jae-Yoon Sung**.

This repository holds **only the released builds and the version feed**. The
source is not here and is not public: Gene Studio is given to named people for
research, and copying, changing or redistributing it needs written permission.
The terms are in [`LICENSE`](LICENSE), and the same text ships inside the
application.

**[What Gene Studio is, with pictures →](https://genestudio.app/)**
&nbsp;·&nbsp; **[Download the latest build →](../../releases/latest)**

The application opens on a licence window showing a **Machine ID**. Send it to
**genestudio.help@gmail.com** and paste back the licence you are given; it runs
on that computer and nowhere else. The window composes that mail for you — fill
in your name and institution and it fills in the rest.

*macOS*: open the .dmg and drag Gene Studio to Applications. It is signed with a
Developer ID and notarized by Apple, so it opens on a double-click.
*Windows*: run the setup .exe; if SmartScreen appears, choose **More info → Run
anyway**.

Every picture below is the demonstration construct that ships with the app.

---

### The map

Double-stranded, both topologies, features packed per strand — top-strand
outside the pair and bottom-strand inside. A name that fits its arc is written
on the arc; the rest go to a margin column whose leaders fade where they cross
the loci. Enzyme sites are ticks through the backbone, and hovering a name
lights every cut that enzyme makes.

![The circular map](screenshots/map.png)

### The sequence

Loci and their cut marks above the line, forward primers next, then both
strands, then each translation drawn **under the residues it belongs to**, and
reverse primers below the strand they run backwards along. A restriction cut is
a stepped `ㄴㄱ` through both strands, so which strand breaks where — and which
way the overhang points — is read off the bases rather than inferred from the
enzyme's name.

![The sequence view](screenshots/seq.png)

### The linear map

The same molecule unrolled, with its own layer switches: what has to go to make
a ring legible is not what has to go for a row.

![The linear map](screenshots/lin.png)

### Digests, on a gel

A real gel's shape: even lanes on a dark slab, the ladder in lane 1, the uncut
control in lane 2. A band's size is on hover, the way a gel is read against its
ladder. Blocked cuts are named under the gel — methylation is checked against
the strain the DNA was grown in, not assumed.

![The digest and gel](screenshots/dig.png)

### The feature table

Every field the record carries, a column per qualifier, ordered the way GenBank
writes them — so nothing in the file is quietly dropped by a table with a fixed
set of columns. *Full + computed* adds what is in no GenBank: %GC, mass, pI,
GRAVY and the ribosome binding site with its spacer and score.

![The feature table](screenshots/ft.png)

### Primers and PCR

The construct's own primers, the lab's freezer stock and the universal set are
three layers with three switches. A primer is matched by its **3′ end**, since
that is the end a polymerase extends from — a 5′ overhang matches nothing and is
measured rather than required, and a designed mismatch inside the annealing is
the point of a mutagenic primer rather than a failure to bind.

![Primers and PCR](screenshots/pcr.png)

### Guide RNAs and deletion arms

Ported from the author's own PrimerDesigner: guide scoring, Golden Gate oligos,
Gibson inverse-PCR primers and four-primer deletion arms, with the nuclease
table and thresholds copied rather than reinvented.

![Guides](screenshots/cr.png)

### Cloning

A region of one construct into another: two parents, a region picked on each by
pointing at it, the primers that do the job and the construct that comes out —
side by side, recomputed on every change.

![Cloning](screenshots/clone.png)

### Golden Gate assembly

![Assembly](screenshots/gg.png)

### Sanger reads

A pileup in the construct's own coordinates, each read's chromatogram drawn in
the same columns directly beneath its bases. A read with an indel is aligned
with a gap rather than reported as a wall of mismatches, and a difference is
judged on the neighbourhood's quality — the end of a Sanger read decays, and a
dozen disagreements in a row there is not a dozen variants.

![Sanger review](screenshots/san.png)

### Figures

Every drawing is SVG — paths and text, not pixels — and exports as vector with
the stylesheet resolved, editable in Illustrator.

![Figure settings](screenshots/figures.png)

---

## Licence

**Copyright © 2026 Jae-Yoon Sung. All rights reserved.**

Gene Studio is **not open source**. The builds published here are covered by the
[Gene Studio Research Use Licence](LICENSE) — the same terms that ship inside the
application. In short:

- Install and run it on the computer your licence key names, for research,
  teaching and study, including work you publish. Your data, your constructs and
  your findings stay yours.
- **Do not modify it, and do not build anything out of it.** That covers a
  modified build, a repackaged installer, and any other program containing part
  of this one. Taking it apart to obtain the source — decompiling,
  disassembling, unpacking the bundle — is not permitted either, nor is removing
  or altering the licence check, the copyright notices or the attributions.
- Do not pass on the installer, the application or a licence key; do not sell,
  rent or host it as a service, or put it inside a commercial product.
- For research use, ask: the answer is usually yes. Written permission means an
  email from the author saying so — **genestudio.help@gmail.com**.

Authorship and every right in Gene Studio remain with Jae-Yoon Sung. Nothing in
this repository is offered under an open-source licence, and no permission
beyond `LICENSE` is granted by the builds being publicly downloadable. The
third-party components listed below keep their own terms and are not restricted
by it.

---

The restriction-enzyme data is **REBASE**'s (Roberts, Vincze, Posfai & Macelis,
*Nucleic Acids Research*, rebase.neb.com) and should be cited as theirs. MAFFT,
SeqFold and Aioli run locally under their own licences; full notices ship with
the application. The `.dna` reader was worked out from the bytes of real files
for interoperability — Gene Studio contains no SnapGene code and is not
connected with, or endorsed by, SnapGene or Dotmatics.

<!-- gene-studio:release-notes:begin -->
## Release notes

Version-specific changes are retained below. Earlier releases: [GitHub Releases](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases).

<!-- gene-studio:release:1.1.50.39:begin published-at=2027-01-02T16:33:02.000Z -->
### [1.1.50.39](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.39) — 2027-01-02

# Gene Studio 1.1.50.39

Licence keys from a genestudio.app account, Benchling, a new look, and a new set of colours for features and primers.

- **Licence keys.** A genestudio.app account can start a 30-day trial and receive a licence key. One key works on two computers. After its last check the application opens for up to 3 days without internet.
- **Licences received by e-mail.** These keep working as they are. You do not need a key.
- **Benchling.** In the desktop app, send a map to Benchling and bring sequences back: sign in inside Gene Studio, use the browser you are already signed in to, or save an API key. You can also paste a Benchling share link, and Auto-Sync mirrors a map to a folder on your computer after each edit. With an API key saved, it also sends a map linked to a Benchling sequence to Benchling. If the copy there has changed, you are asked before it is overwritten, and a file arriving in Downloads is taken in only after you say yes. A download from the Benchling window no longer replaces a file of yours that has the same name.
- **A new look.** Menus, buttons and windows share one typeface, Pretendard GOV, and one set of line icons, Hugeicons. Sequences and coordinates keep their fixed-width letters. In Settings, under General & appearance, choose the colour of buttons, borders and focus rings from five presets or enter your own. Reset colour brings the original back. Feature colours and warnings do not change with it.
- **Colours.** The feature and primer windows share one colour panel with six palettes, including Okabe–Ito for colour-blind readers, a hex field and an opacity slider. Opacity is kept when a map is saved as GenBank or SnapGene and opened again in Gene Studio.
- **Maps.** Pressing an enzyme name on the linear map selects its recognition site. The linear map numbers more of its ruler, and the zoom slider under the drawing now works there too.
- **Sequence view.** A selection can start from the margin beside a row, and a double-click on an enzyme name opens its card.
- **Tabs.** The tab overview button stays in view beside Close all when many constructs are open.
- **Phones and tablets.** In the web viewer, press and hold on the sequence, then drag, and the selection follows your finger. Dialogs and tables fit small screens better.
- **Strain names.** The species is written in full, as in *Escherichia coli* K-12 MG1655, where earlier versions said *E. coli*. Names that are only a code, such as DH5α, stay as they are.
- **Strain DB.** Opening it shows a strain at once: its genome, codon usage, tRNA, RBS and R–M counts. Pressing a strain in the list opens those figures first, and entries that describe DNA rather than a strain say so. Its windows are more compact, with thirteen strains in view at once on a laptop screen. Saved DNMB reports are included for seven more reference genomes.
- **GenBank export.** Long notes no longer gain an extra space where a line wraps.
<!-- gene-studio:release:1.1.50.39:end -->

<!-- gene-studio:release:1.1.50.38:begin published-at=2026-12-20T06:01:30.000Z -->
### [1.1.50.38](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.38) — 2026-12-20

# Gene Studio 1.1.50.38

Safari-style Related Tabs & collapsible Tab Groups with live plasmid-map previews, plus tactile cylindrical wheel sliders and segmented toggles for licence applications.

- **Safari-style Related Tabs & collapsible Tab Groups with live construct previews.** Upgraded the document tab bar with rounded Safari capsule pills, automatic biological/project related-tab detection (**vector/construct family stems**, **cloning & assembly lineage**, **multi-contig files**, **project folders**, and **annotated organisms**), an inline **`N ⌄`** related/group pill on the active tab, and a frosted-glass **Related tabs / Tab group / Tab overview** popover showing live 16:10 circular and linear construct map thumbnails (`miniMapSVG`), one-click **+ Organize** and **Auto-organize**, collapsible group pills, inline group renaming, and color accents persisted across workspace restarts.
- **Tactile Country & Research Institution snap-wheel sliders.** Upgraded licence applications in both the desktop **Licence Gate** and `genestudio.app/account/` (**A licence for this computer**, **Create an account**, and **Profile**) with cylindrical 5-row vertical snap-wheels (`→` center detent, circular flag/ISO badges, click-to-snap neighbor rows, `▲ / ▼` steppers, pointer/touch drag, smart non-trapping wheel detents, quick-toggle country hub pills, and live Korean/English type-ahead search).
- **Country-linked institution filtering & segmented Affiliation / Platform toggles.** Selecting a country automatically filters the **Lab / institution** wheel to institutions in that country (with a one-tap **In country / All** toggle and custom lab entry), while replacing dropdown menus for **What this is for** (**Student**, **Academic**, **Company**) and **Platform** (**macOS**, **Windows**, **Linux**) with one-tap segmented toggle pills and automatic profile sync on `genestudio.app`.
<!-- gene-studio:release:1.1.50.38:end -->

<!-- gene-studio:release:1.1.50.37:begin published-at=2026-12-15T02:21:17.000Z -->
### [1.1.50.37](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.37) — 2026-12-15

# Gene Studio 1.1.50.37

Animated Perlin silk-thread AI ring emblem & multi-filament Threads wave, automatic Machine ID pre-fill on account pairing, multi-account AI pairing support, and cleaner About & Licence layout.

- **Animated silk-thread AI ring emblem & multi-filament Threads ribbon.** Replaced the provider-specific icon on the workspace **AI Assistant** tab, top-rail **Ask AI** button, and **Gene Studio AI** header title with a supersampled, continuously flowing **Silk-Thread Ring** (15 gossamer 2D-Perlin contour filaments converging at an orbiting focal arc and parting softly across an open center in low-saturation graphite/slate-mist tones, reacting dynamically to hover, typing, and active AI turns), alongside an upgraded 42-filament Perlin silk **Threads** wave bar.
- **Automatic Machine ID & Platform pre-fill during `Pair account…`.** Clicking **Pair account…** in **Settings → AI / MCP** (or entering a pairing code on `genestudio.app/account/#mcp`) now automatically pre-fills this computer's 12-character **Machine ID** and **Platform** across sign-in, sign-up, OAuth, and re-authentication, including both the **Local AI / MCP devices** readout and **A licence for this computer**.
- **One personal AI account across multiple Gene Studio accounts.** Clarified and streamlined switching between multiple Gene Studio accounts (`Switch Gene Studio account…` with paired email readout) while keeping local Claude/Codex Browser OAuth sessions, OS Keychain API keys, and MCP bridges completely independent and signed in.
- **Dedicated `Licence & Machine ID` card & cleaner contact actions in `About & privacy`.** Extracted the Licence shortcut in **Settings → About & privacy** into its own high-visibility **Licence & Machine ID** card (**Open Licence**), moved **Copy** directly beside `genestudio.help@gmail.com`, and placed **Report or Ask** flush on the right.
<!-- gene-studio:release:1.1.50.37:end -->

<!-- gene-studio:release:1.1.50.36:begin published-at=2026-12-14T16:38:21.000Z -->
### [1.1.50.36](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.36) — 2026-12-14

# Gene Studio 1.1.50.36

Authentic multi-color OpenAI Codex and 4-color Google Gemini vector icons and brand palettes.

- **Official OpenAI Codex icon and indigo palette.** Updated the OpenAI Codex vector mark across Settings → AI / MCP, the top rail, the workspace **AI Assistant** tab, the provider selector, and chat headers to the official lavender-to-cobalt-indigo gradient cloud (`#B1A7FF` → `#6D8EFF` → `#353DFF`) with a crisp white `>_` terminal prompt and its own distinct indigo brand accent, separate from OpenAI's monochrome blossom icon.
- **Official 4-color Google Gemini aurora icon.** Updated the Google Gemini mark to the official rounded-tip 4-color Google AI sparkle (`#3186FF` blue, `#08B962` green, `#F94543` red, and `#FABC12` yellow).
<!-- gene-studio:release:1.1.50.36:end -->

<!-- gene-studio:release:1.1.50.35:begin published-at=2026-12-14T01:32:44.000Z -->
### [1.1.50.35](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.35) — 2026-12-14

# Gene Studio 1.1.50.35

Dedicated Licence settings tab with prominent Machine ID readout, official AI and MCP vector brand marks, and right-aligned Settings controls.

- **Dedicated Licence tab and Machine ID card.** Extracted **Licence** into its own Settings category above **AI / MCP** and **About & privacy**, presenting this computer's 12-character **Machine ID** in a high-contrast monospaced card with a one-click **Copy Machine ID** button alongside structured licence status, extension checks, referral invitations, and pricing details.
- **Official AI and MCP brand icons.** Replaced generic color dots across Settings → AI / MCP, the docked **Gene Studio AI** panel, the AI provider dropdown, conversation message headers, the workspace **AI Assistant** tab, and the top-rail **Ask AI** / **AI / MCP** controls with official vector SVG marks for Claude, Claude Code, OpenAI Codex, OpenAI, Google Gemini, Cursor, and Model Context Protocol.
- **Flush right-aligned Settings rows.** Right-aligned action buttons across Settings → Licence, Settings → AI / MCP, and Settings → About & privacy along a consistent right edge in both light and dark themes.
<!-- gene-studio:release:1.1.50.35:end -->

<!-- gene-studio:release:1.1.50.34:begin published-at=2026-12-13T02:50:35.000Z -->
### [1.1.50.34](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.34) — 2026-12-13

# Gene Studio 1.1.50.34

AI constellation icons, live reactive AI threads motion when active, workspace tab-bar `AI Assistant` toggle, and per-provider AI brand color indicators.

- **Clear AI icons and workspace `AI Assistant` tab.** Added dedicated AI constellation icons to the top-right **Ask AI** and **AI / MCP** controls as well as a new **AI Assistant** drawer toggle beside **History**, **Record**, and **How it works** in the construct view tab bar.
- **Live reactive AI threads when active.** When the AI assistant or local MCP server is turned on, silky multi-strand reactive threads animate across the active buttons and the **Gene Studio AI** header in the active provider's signature palette — breathing calmly while idle, rippling as you type, surging while executing DNA analysis tools or streaming replies, and pausing completely (`0%` CPU) when closed or under reduced-motion settings.
- **At-a-glance AI brand color system.** The **AI Assistant** tab, **Ask AI** button, docked panel header, active badge (`Claude`, `Codex`, `OpenAI`, `Gemini`), provider dropdown options, Settings rows, and per-message conversation cards subtly reflect each AI family's palette — warm terracotta for Claude, jade-emerald for OpenAI / Codex, and indigo-blue for Google Gemini — calibrated for WCAG AA contrast across light and dark themes.
<!-- gene-studio:release:1.1.50.34:end -->

<!-- gene-studio:release:1.1.50.33:begin published-at=2026-12-12T23:27:07.000Z -->
### [1.1.50.33](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.33) — 2026-12-12

# Gene Studio 1.1.50.33

Built-in in-app AI assistant panel with official subscription Browser OAuth and OS-Keychain API keys alongside external local MCP clients.

- **Docked in-app AI assistant (`Ask AI`).** Analyze shared constructs, run restriction digests with Dam/Dcm/EcoKI methylation, inspect ORFs and Sanger mutations, design primers and CRISPR guides, and review Diff edit proposals directly inside a docked side panel without leaving Gene Studio.
- **Official Browser OAuth sign-in.** Researchers can authorize their existing Claude (Anthropic) or OpenAI Codex (ChatGPT) subscriptions through official browser OAuth flows from Settings → AI / MCP or directly from the chat panel, executing strictly sandboxed against Gene Studio's local MCP tools with zero shell or filesystem access.
- **OS-Keychain encrypted personal API keys.** Supports direct multi-turn tool calling with personal Anthropic Claude, OpenAI, and Google Gemini API keys encrypted locally via the operating system keychain.
- **Unified entitlement and audit controls.** Both external MCP clients and the built-in AI assistant share the same signed MCP entitlement gate, explicit per-tab sharing, Diff review with single-step Undo, instant revocation kill-switch, and local audit log.
<!-- gene-studio:release:1.1.50.33:end -->

<!-- gene-studio:release:1.1.50.32:begin published-at=2026-12-12T00:39:08.000Z -->
### [1.1.50.32](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.32) — 2026-12-12

# Gene Studio 1.1.50.32

Built-in local MCP integration for authorized accounts with 21 sequence-workbench tools, human-reviewed edit proposals, and paired-gene qualifier inheritance.

- **Local MCP server and native bridge.** Authorized accounts can pair Gene Studio with Claude Desktop, Claude Code, Codex, or Cursor over a localhost-only mutual-HMAC bridge installed outside the app bundle, with explicit per-tab sharing and zero disk-write tools.
- **Deterministic DNA analysis and design tools.** AI clients can inspect shared constructs, translate regions, scan ORFs, search IUPAC DNA and protein motifs, call Sanger variants and CDS consequences, fold RNA/DNA secondary structures with SeqFold, analyze primers and PCR amplicons, score CRISPR guides, and design Gibson assembly primers directly through Gene Studio's engine.
- **Human-reviewed edit proposals with single-step Undo.** Sequence replacements, feature edits, and primer additions proposed over MCP queue in a diff review panel and never mutate open constructs until approved.
- **Paired gene folding and stability fixes.** GenBank records carrying paired `gene` and `CDS`/`mRNA` entries now fold cleanly with display qualifiers inherited onto the coding feature, and transient closed-pipe `WebFrameMain` writes no longer raise uncaught desktop exceptions.
<!-- gene-studio:release:1.1.50.32:end -->

<!-- gene-studio:release:1.1.50.31:begin published-at=2026-12-09T06:40:27.000Z -->
### [1.1.50.31](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.31) — 2026-12-09

# Gene Studio 1.1.50.31

A two-row Windows header that keeps menus and open plasmid tabs apart, and a complete methylation-assay primer pipeline in Methylation.

- **Windows menu bar and plasmid tabs.** On Windows, the application menu (`File` through `Window`) and window controls now sit in a dedicated 36 px title bar above the document-tab rail — matching macOS — so multiple open constructs keep the full width of the window instead of colliding with the menus.
- **MethREfinder assay primer pipeline.** Selecting a methylation-sensitive restriction enzyme and motif placement now walks through primer design and digest readout directly inside Methylation, with one-click switching to native plasmid overlaps.
- **Broader IUPAC coverage and accurate overlap counts.** Degenerate-IUPAC restriction enzymes carry 695 REBASE per-experiment methylation measurements, actionable blocked or impaired placements rank ahead of cut sites, and plasmid overlap counts report native host-methylated sites accurately.
- **Web viewer clarity.** Design controls remain locked in the genestudio.app/app viewer with clear desktop availability labels.
<!-- gene-studio:release:1.1.50.31:end -->

<!-- gene-studio:release:1.1.50.30:begin published-at=2026-12-06T11:34:11.000Z -->
### [1.1.50.30](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.30) — 2026-12-06

# Gene Studio 1.1.50.30

The licence can be read where it is asked for.

- **The licence is in the application.** Earlier builds said the terms were in LICENSE and did not carry the file. It ships now, and the window that asks for a licence opens it with **Read the licence**.
- **What a copy is for, said beside the button.** The request window states it in one sentence above the two buttons that ask, and the request itself carries the same line. There is nothing to tick.
- **One addition to the terms.** Clause 2f: a copy is not for building or improving a product that competes with Gene Studio. Research, teaching and study are unchanged.
- **A dependency fix.** The library the updater uses to read its settings is brought up to its patched version.
<!-- gene-studio:release:1.1.50.30:end -->

<!-- gene-studio:release:1.1.50.29:begin published-at=2026-11-30T07:00:23.000Z -->
### [1.1.50.29](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.29) — 2026-11-30

# Gene Studio 1.1.50.29

In-app updates that recover by themselves.

- **Updates that could not start.** A copy that is missing its update settings — as the macOS build of 1.1.50.27 was — now writes its own and updates normally.
- **A second way through on macOS.** If the download still fails, the same press hands the new build to macOS's own installer, which checks its signature and replaces the app.
- **When both fail.** The update band says what to do before it says why, and puts **Open official downloads** beside the button.
- **If you are on 1.1.50.27 for macOS.** That build cannot update itself. Install this version once from this page; in-app updates work again from then on.
<!-- gene-studio:release:1.1.50.29:end -->

<!-- gene-studio:release:1.1.50.28:begin published-at=2026-11-27T18:16:19.000Z -->
### [1.1.50.28](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.28) — 2026-11-27

# Gene Studio 1.1.50.28

A security and reliability update.

- **Runtime.** The app now runs on Electron 43.8.10, which carries the security fixes published for the 43 line since the previous build.
- **Unusual files.** A feature colour read from a SnapGene file can no longer restyle the window, and a trace file that declares more samples than its bytes can hold no longer exhausts memory.
- **Primer stock.** When the lab workbook is online-only or still syncing, the stock panel shows **Download and load** and **Check again** as soon as the check finishes, instead of staying on “Checking the workbook…”.
- **Web viewer.** The viewer at genestudio.app/app is for viewing: controls that edit a construct, run an online analysis or open the strain database are dimmed there and say they are in the desktop app.
<!-- gene-studio:release:1.1.50.28:end -->

<!-- gene-studio:release:1.1.50.27:begin published-at=2026-11-22T05:26:42.000Z -->
### [1.1.50.27](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.27) — 2026-11-22

# Gene Studio 1.1.50.27

Compare two open vector maps with **Map options → Beside**, and scroll through annotated genomes in the Sequence view.

- **Two maps at fit.** On a wide canvas, each drawing fits inside its own column, including when the options card is open. In a narrow window the maps stack vertically with room for both drawings.
- **Zoomed maps.** Each pane has its own horizontal scroll position. Redrawing a map preserves the part of the vector you were looking at.
- **Genome sequence scrolling.** Returning to the start shows the first base without an empty space above it. Short scrolls between annotated regions keep their place, and a selection drag can begin on an edge row.
<!-- gene-studio:release:1.1.50.27:end -->

<!-- gene-studio:release:1.1.50.24:begin published-at=2026-11-21T10:42:12.000Z -->
### [1.1.50.24](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.24) — 2026-11-21

# Gene Studio 1.1.50.24

A full-codebase audit and genome-scale performance pass across the desktop application, analysis pipelines, signing desk and genestudio.app.

- **Faster genome tab switching, contig hopping and reopening.** Switching between open megabase-scale bacterial genomes, switching views (including Map, Guides and History), moving across untouched contigs (up to 6 cached per assembly) and reopening already-open clean records now reuses cached genome map SVGs, batched single-pass primer binding scans, streaming annotation signatures, methylation, feature-table and contig caches and short-circuits unchanged payload hashes instead of rescanning or rebuilding tens of thousands of SVG nodes from scratch. Clean desktop genomes of 500 kb or larger also restore from disk as file pointers across restarts instead of duplicating megabytes in session storage.
- **Primer dialog non-binding highlights and continuous copy.** The Primer dialog's Sequence box highlights 5′ overhangs and annealed mismatches directly on the editable sequence so you can drag-select and copy immediately, adds clickable overhang/mismatch/annealing chips to select any segment in one click, and provides a `10 bp` / `Continuous` spacing toggle alongside a one-click `Copy` button for continuous space-free bases.
- **Cloning, digests, primers and sequence analyses.** Fixes Type IIB two-sided upstream cut offsets (`ENZ_TWO_SIDED`) and unrecorded-cut handling, cross-system same-chemistry methylation protection, Golden Gate IUPAC and junction checks, Select All circular digest regions, linear/circular sequencing-primer planning, reverse-strand RBS folding, and read-only Fold, Repeats and Terminators analyses so circular constructs are never rotated unexpectedly.
- **Origin-crossing editing, copy/paste and persistence.** Keeps disk contig identity, Sanger persistence state (including manual read ordering), single-stranded topology, highlights (background, text and strand), lowercase masks, partial ends and FASTA descriptions accurate across Undo/Redo, Save, History and clipboard operations, while splitting origin-crossing features cleanly at linear paste/fragment boundaries without reversing traversal order or keeping stale `/translation` qualifiers.
- **Maps, Sequence view, Sanger, Align and Strain DB.** Isolates Split Map SVG definitions, selection, hover, companion primer memoization and controls between panes; preserves highlight colors under selections and origin-spanning CDS translations; retains pre-origin mutations and per-read sequence/topology validity in circular Sanger alignments, fixes gamma-corrected nucleotide distance precision (including identical TN93 pairs) in Align, and fixes circular R-M gap distance and Custom strain persistence.
- **Desktop stability, networking, DNMB pipelines and viewer safety.** Validates HTTPS redirects cleanly via Electron `net.request` for Addgene, AlphaFold DB and REBASE; cancels in-flight JGI and homology tasks cleanly on window close or recovery; preserves PGAP automatic CPU selection and CRLF IQ-TREE parsing; fixes self-closing OOXML workbook cells and origin-crossing/invalid tRNA extraction in DNMB; guards interrupted packaging backups against overwriting newer source; and closes remaining edit-bypass paths in read-only web viewer mode.
- **Signing desk and genestudio.app.** Binds OAuth account linking to the initiating verified user and live session (requiring `homepage/migrations-0006.sql` on existing D1 databases before Worker deploy), lets signed-in users complete password-reset links cleanly, highlights deep-linked admin licence requests (including older rows past the 200-row list), restricts the desk's standing token to loopback, re-signs resumed licences cleanly, and makes backup restore atomic with rollback on failure.
<!-- gene-studio:release:1.1.50.24:end -->

<!-- gene-studio:release:1.1.50.23:begin published-at=2026-11-19T09:37:40.000Z -->
### [1.1.50.23](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.23) — 2026-11-19

# Gene Studio 1.1.50.23

- **SVG map export.** Circular and linear ruler numbers stay visible and individually editable in Illustrator. SVG labels use the figure’s selected font size, and two closely spaced coordinates across the origin of a circular map now have room to be read. Transparent figures keep their transparent background.
- **Copy an entire AB1 read.** Choose **Copy full read** beside its chromatogram or in the read inspector. You can also click the read and use Select All, then Copy. The clipboard contains the original base calls in file order, including trimmed ends, even for a reverse alignment.
<!-- gene-studio:release:1.1.50.23:end -->

<!-- gene-studio:release:1.1.50.22:begin published-at=2026-11-19T05:27:43.000Z -->
### [1.1.50.22](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.22) — 2026-11-19

# Gene Studio 1.1.50.22

- **Licence extensions.** Install 1.1.50.22 to collect an extension published by a second signing desk. The app checks when the workspace opens, and an open window shows the new expiry as soon as the check succeeds. To check immediately, open Settings → About → Check now.
- **Signing desk.** Renewal requests use the requested computer even when several machines share the same contact email. The desk distinguishes saving a signed extension from publishing it for pickup, and can retry delivery without issuing another licence.
<!-- gene-studio:release:1.1.50.22:end -->

<!-- gene-studio:release:1.1.50.21:begin published-at=2026-11-19T03:52:15.000Z -->
### [1.1.50.21](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.21) — 2026-11-19

# Gene Studio 1.1.50.21

- **Editable map labels.** Choose **Text → Editable straight text** when exporting a circular or linear map. Feature names in the PDF can be selected and edited together in Illustrator, including names containing Korean, Latin characters or consecutive spaces.
- **Figure fonts.** New figures use Roboto by default. Labels containing Hangul use Noto Sans KR for the whole label. Both fonts travel with the export for offline viewing. A font you previously chose is preserved.
- **Pseudogenes.** Circular and linear SVG and PDF exports retain the lighter fill and stroke of a pseudogene or disrupted coding feature. Its name stays at full opacity.
<!-- gene-studio:release:1.1.50.21:end -->

<!-- gene-studio:release:1.1.50.20:begin published-at=2026-11-19T02:21:30.000Z -->
### [1.1.50.20](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.20) — 2026-11-19

# Gene Studio 1.1.50.20

- **Sequence.** When reading a large annotated genome, you can change the zoom and keep your place. To select bases beyond the screen, drag toward the top or bottom edge of the wrapped Sequence view and hold there. The selection follows the visible letters as new rows appear and stops when you release the mouse.
- **Align.** Compare a full-length plasmid consensus with its circular reference even when the files start at different bases or report opposite strands. Align shows the orientation it used and preserves the original input. If the sequence supports several equivalent origins, the result says so.
- **Find.** Paste an entire matching circular sequence into Find to select the full molecule. The result identifies the strand and the reference coordinate of the first base you pasted, even when it falls in the middle of the reference.
- **Desktop Save.** If another program has changed the original file since you opened it, Gene Studio detects the conflict before replacing it. Reopen the file to compare the changes, or use Save As to keep a separate copy of your edits.
<!-- gene-studio:release:1.1.50.20:end -->

<!-- gene-studio:release:1.1.50.19:begin published-at=2026-11-08T22:45:32.000Z -->
### [1.1.50.19](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.19) — 2026-11-08

# Gene Studio 1.1.50.19

A review of the whole program, and what it found. Most of this release is
things that were wrong in ways nothing on screen would have told you about: an
account somebody else could keep a hold of, a licence signed twice under one
number, an annotation deleted by an edit nowhere near it, and a panel offering
to change bases nobody had selected.

- **A dialog never proposes changing a base you did not choose.** A selection
  that crosses the origin is written with its end before its start, and the
  silent-mutation panel read the two ends as an ordinary range — which is the
  stretch *between* them, the part that was not selected. Measured on a
  1,000 bp circle with 900..100 held: it offered a substitution at 142 and
  applying it committed one. Clearing highlighting over such a selection had
  the same fault, and cleared the marks on every base you had not chosen.
- **An ORF over the join survives an edit.** Find ORFs → Add wrote an ORF that
  crosses the origin as a single piece from its start back round to its end,
  and the edit path read that piece as an empty one — so any edit, anywhere in
  the construct, silently deleted the feature. The preview still showed it,
  which is how the two came to disagree about what the result was.
- **The offer bar does not rebuild while a button is down**, which it still did
  in two cases. The release was flushed on the pointer going up, one event
  before the click that follows it, so the button that had been pressed was
  replaced before the press reached it; and the safety timer treated any press
  held longer than a second and a half as a lost one and rebuilt the strip
  under the hand.
- **A small scan stays small.** The known-feature scan runs on the spot for
  sequences under 20 kb, and the work it did grew with the number of
  annotations as well as the length: on a repetitive 20 kb construct with a
  thousand coding sequences it took most of a second with the window frozen.
  What each candidate needs is worked out once per scan now, and the same
  record takes about forty milliseconds.

On genestudio.app and at the licence desk, four things that mattered more:

- **Signing up with an address is not owning it.** Anybody could register
  somebody else's address with a password of their own — signing up asks for no
  confirmation — and wait. When the real owner later signed in through Google
  or GitHub, the site attached their identity to that account and marked it
  confirmed, and left the other person's password and live session exactly as
  they were: the owner's own proof completed the takeover. An account that has
  never been confirmed now belongs to the first confirmed sign-in, and every
  earlier password, session, mail link and linked provider on it is dropped.
- **One licence, one serial.** Every signing path read the ledger, took the
  next number, waited for the signature and then wrote back the list it had
  read — so two issues at once each wrote their own copy and the second erased
  the first, both carrying the same serial. Two renewals of one licence both
  claimed to be its first replacement, and a licence stopped while its renewal
  was being signed still got an unstopped replacement. A pack of licences
  started numbering at one every time, so two packs on one day collided with
  no concurrency at all.
- **A signature authenticates the licence, not the message around it.** A
  licence issued from the phone comes home as a block of JSON, and only the
  licence inside it was checked: the holder, the computer, the expiry and even
  a confirmed institution could be anything the block said, and moving that row
  then signed all of it. Those now come from the signed licence and from
  nowhere else, and a licence already recorded is recognised however its
  signature is spelled.
- **A confirmation belongs to a person.** Correcting a licence's holder, or
  recording who a seat was given to, left the previous holder's claim and
  confirmed institution attached to the new name — the one fact only the site
  may write, about the wrong person. And the site's own "work e-mail confirmed"
  message could not reach the desk at all, so asking first and confirming
  second, which is the order both forms teach, produced a request that said
  "not confirmed" for ever.

The pictures and the six-second films on genestudio.app are taken from this
build. They had been frozen since early October by a capture gate pinned to a
source hash the tree could never have again: the site went on serving films of
a version five releases old while the publisher refused to publish them, and
the one path that actually deploys the site had no such check. The gate is a
reviewable file now, and the Guides film follows the panel's three-step
workflow because the button it used to press no longer exists.

Nothing changes for a licence already issued: the signed licence, its machine
binding and its end date are untouched. If you signed in to genestudio.app with
a password on an address you had not yet confirmed, and have since signed in
through a provider, set a password again from the account page.

Validation includes the full regression suite, a new harness that tries to talk
the desk into each of the things above, the commit guard tried against the three
commits it used to let through, the site's own sign-in walked end to end against
a local copy — including the account takeover, which now has its own check — and
every film smoke-tested against this renderer before it was recorded.
<!-- gene-studio:release:1.1.50.19:end -->

<!-- gene-studio:release:1.1.50.18:begin published-at=2026-11-07T17:52:02.000Z -->
### [1.1.50.18](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.18) — 2026-11-07

# Gene Studio 1.1.50.18

A licence request now says what it is for, and can carry a work address to
back it. This release changes the request window, the site and the editor's own
known-feature scan; the licence desk behind them changed with it.

- **What this is for.** The licence request asks whether the seat is for a
  student, for academic research or for a company, the same way it asks for a
  name, a lab and a country. It is asked rather than assumed: the price is read
  off the answer, and a window that guesses is a window that quotes a
  professor the company price.
- **A work address, if you have one.** Student and academic prices are
  confirmed against an address at your institution. Where the e-mail on the
  request already is one, nothing more is needed; where it is not — a lab that
  writes from Gmail, say — a work address can be added, and on genestudio.app
  a link is sent to it. Following the link confirms that you can read mail
  there, and that is all it confirms; nothing else is looked up. The request
  window itself has no network and confirms nothing — it carries the address,
  and the desk reads it.
- **On genestudio.app**, the account page asks for a country (from the same
  list the application uses) and a work address, and a request made there
  says what it is for. The administrator's page tells a request that is yours
  to answer from one that is waiting on the applicant, and can remove one that
  was never a request.
- **Known features follow the sequence.** The scan for known features ran
  when a sequence was opened or pasted and nowhere else, so a construct
  started empty and filled in afterwards — typed, or pasted into the sequence
  view — was never offered anything, and one that had been scanned asked to
  be scanned again after every edit. It now runs by itself once an edit
  settles, on sequences up to 50 kb, and a PCR or cloning product opened as a
  new construct is scanned like an imported one. A bar you have closed stays
  closed while you edit.

Nothing changes for a licence already issued: the signed licence, its machine
binding and its end date are untouched, and a request already waiting is
answered as before. A confirmed work address is evidence of where somebody
works, not of what they are — a university address is held by staff and
alumni as well as students — so the student price remains a person's decision.
Where no work address can be given, the request still goes through; say so in
the note and a person reads it.

Validation includes the full regression suite, the request window measured in
its own 500×560 frame with the two new fields reachable and focusable, the
request composer and the desk's reader held to the same field labels, and the
live site driven end to end against a local copy including the daily digest.
<!-- gene-studio:release:1.1.50.18:end -->

<!-- gene-studio:release:1.1.50.17:begin published-at=2026-11-07T13:07:53.000Z -->
### [1.1.50.17](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.17) — 2026-11-07

# Gene Studio 1.1.50.17

The local known-feature review gets the three things it was missing: a topology
to work with, genes it had been blind to because they were fused, and references
for the parts it kept not finding. The feature library's limits are now counted
in the unit they are stated in.

- **A pasted sequence can say it is a plasmid.** The paste dialog had no
  topology control and defaulted to linear, so a plasmid whose origin falls
  inside a gene lost that gene — on pUC19 rotated by 2,000 bp, the missing
  candidate was AmpR. There is a Topology menu now, filled from a record's own
  LOCUS line. Where the sequence is still read as linear, the scan reports only
  the difference closing it would make — "1 more match if this is a plasmid: it
  crosses the origin" — with the button that closes it. The topology is not
  guessed, and the press is one Undo.
- **A gene fused at either end is the same gene.** A CDS whose start or stop
  codon has been replaced by a tag or a linker was invisible to both searches:
  the exact search wants every base including both termini, and the approximate
  search declined it because the bases that changed *are* the stop codon. The
  coding body is now searched on its own and reported as the fusion it is, with
  the replaced codon and the sequence that replaced it named. Where the stop
  codon was replaced, the reading is followed to the next in-frame stop, which
  is where that protein actually ends; where there is no stop to reach, the 3′
  end stays open rather than being invented. On the deposited pEGFP-C1 and
  pGEX-4T1 records this puts the candidate on each record's own fusion CDS to
  the base.
- **A motif you would expect to find anyway is not evidence.** A four- or
  six-residue site is contained by chance in any long sequence, so short motif
  matches with nothing saying the stretch is translated are set aside and
  counted rather than listed as findings. The list says what is holding them
  back — "Every match here is a short motif this sequence is long enough to
  contain by chance" — and offers the tick box that shows them.
- **One unread base no longer loses a gene.** Both searches required ACGT
  throughout, so a single N — which a Sanger read of a construct routinely
  carries — dropped a 720 nt CDS and the import offered nothing. An N now costs
  what a substitution costs and is counted apart from one, because it is not a
  base that was read and found different.
- **The obvious button says what it is leaving behind.** "Select visible exact"
  silently skipped every candidate needing review, which on an ordinary vector
  is the pUC origin at 99.8% identity — a map built with that button had no
  origin of replication and nothing said why. Accepting the suggestions also no
  longer reports the construct as changed and asks you to scan again about your
  own press.
- **Two more verified references, and the catalog is 38 intervals.** The
  complete *Schistosoma japonicum* Sj26 glutathione S-transferase CDS
  (M14654.1) identifies the GST tag the pGEX vectors carry, where before there
  was only a fifteen-residue peptide motif; with the fusion reading above it
  lands on pGEX-4T1's own annotated fusion CDS exactly. The pGL3 upstream
  poly(A) signal is now its full deposited 154 nt interval (U47298.2) rather
  than the shorter pCI-neo signal that is its first 49 bases, and the two are
  recognised as one element at two extents. The luciferase reference now cites
  the current version of its accession rather than a superseded one; its
  sequence, interval and translation are unchanged.
- **The feature library has one limit, counted in bytes.** Saving and importing
  weighed text two different ways, so a library whose metadata is written in
  Korean walked through the budget — a Hangul character is one unit and three
  bytes — and the app then refused its own backup. Both paths weigh bytes now,
  an export that would not fit back through the import is refused where it is
  made, and the budget is **32 MiB**: the smallest figure that admits the 1,000
  entries the entry cap already allows, so the two limits no longer contradict
  each other. The qualifiers that say a straight reading of a gene's bases is
  not the protein it makes — including `/exception` and `/ribosomal_slippage` —
  now survive a save, instead of an entry coming back out as a protein
  reference the matcher itself would refuse.
- **A CDS read from its second base keeps the peptide its record and its bases
  agree on.** A `/codon_start=2` CDS beginning on TTG or GTG was translated two
  different ways in one session: the feature dialog called the record's own
  correct protein a disagreement with its own bases, and an unrelated edit
  inside the CDS deleted `/translation` and left a note saying the peptide had
  never matched. It had. One answer now serves every reader of it.
- **Genes over the origin, in two more places.** A gene annotated across the
  join came back as a new candidate because its segments were read as covering
  nothing, and a tag inside a gene whose reading frame shifts mid-way went
  unflagged. Two candidates for the same stretch are also no longer both added.
- **The browser and phone builds cannot fall behind the desktop.** The shipped
  web copies are generated from the desktop page and are checked against it
  before every commit, so a fix landed here reaches genestudio.app rather than
  shipping as the bug it fixed.

The local reference search does not upload sequence, and no candidate is added
to a construct without being ticked. A fusion candidate and a similar-DNA
candidate are review evidence: a match does not establish that a sequence is the
reference's own allele, that a fusion partner is in frame, or that anything is
expressed. Similar-DNA matching remains substitution-only; a 3′ end is read to a
stop codon only for a fused coding body, and only while the reading stays
shorter than the body it was matched on. In-frame insertions and deletions,
partial CDS boundaries and intron inference are still not attempted. The
reference catalog is small, source-backed and deliberately so; it is not a
complete parts database, and absence from it says nothing about a sequence.

Validation includes the full regression suite, the known-feature engine at
398/398 checks, the five-plasmid benchmark at 60/60 key regions across three
coordinate transforms, the three independent plasmid records whose every
predeclared interval is now covered, the representative CDS catalog at 72/72,
the review dialog at three widths, and a revert check on each fix so that
undoing it names the defect by name.
<!-- gene-studio:release:1.1.50.17:end -->

<!-- gene-studio:release:1.1.50.16:begin published-at=2026-11-05T17:13:38.000Z -->
### [1.1.50.16](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.16) — 2026-11-05

# Gene Studio 1.1.50.16

Imported DNA can now be reviewed against a local feature library, then passed
on to gene prediction and functional annotation when more evidence is needed.

- **Known features on import.** Opening or pasting DNA offers local reference
  matches without changing the sequence or adding unchecked annotations.
  Both strands and circular origins are searched. Exact DNA, complete-protein
  identity and conservative similar-DNA candidates are distinguished, with
  reading-frame and short-motif conflicts marked for review.
- **More complete CDS references.** The verified catalog contains 36 source
  intervals, alongside the existing short motifs. Complete references include
  selectable markers, fluorescent proteins, luciferases, TetR, AraC, Cre, Flp,
  SacB and a specifically identified SpCas9 fusion. Source accession versions,
  boundaries and translations are retained; vector variants keep their labels.
  Protein and similar-DNA matches identify the matched reference without
  claiming its DNA allele. Protein evidence uses a verified protein accession
  when available, and lacI CDS matches no longer inherit the lacIq allele claim.
- **Inspect before adding.** Candidate details show sequence context,
  translation and actual reference differences, including affected codons.
  Search, feature-type filters, bounded pages and keyboard controls help review
  long lists. A selected batch is added in one undoable edit; existing
  annotations are preserved.
- **Keep a laboratory feature library.** Save a complete contiguous feature as
  an independent reference, edit its name and DNA/protein matching preference,
  and export or merge libraries as JSON. Conflicting imported definitions are
  reported without silently replacing existing choices. The library explains
  its separate backup requirement and warns about very short references.
- **Continue into annotation.** The candidate review links to the existing
  prediction tools. Prodigal predictions receive stable protein identifiers,
  retain partial boundaries and coding phase, and avoid adding the same CDS
  again, including predictions that only choose a different start codon.
  Circular predictions use flanking context and fold complete calls across the
  origin; unresolved edge fragments are counted and omitted. Existing CDSs can
  receive missing identifiers in one undoable step so
  eggNOG and InterProScan results can be joined back to the correct features.
  Changed documents and stale results are refused.

The local reference search does not upload sequence. Prodigal runs in the
desktop app with the local tool installed; functional services still require an
explicit submission or results-file import. A match or a predicted CDS does not
establish biological activity. Similar-DNA matching remains substitution-only;
general partial-CDS and fusion-boundary inference are not included.
Circular prediction uses at most 10 kb of context per side, so longer
origin-crossing genes may need another annotation method. Large manual local
reference searches can pause the interface; the import offer can open gene
prediction directly without running that search first.

Validation includes the full regression suite, responsive review and pipeline
handoff checks, public reference sequences and an actual Prodigal 2.6.3 run.
<!-- gene-studio:release:1.1.50.16:end -->

<!-- gene-studio:release:1.1.50.15:begin published-at=2026-11-05T03:52:50.000Z -->
### [1.1.50.15](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.15) — 2026-11-05

# Gene Studio 1.1.50.15

A deletion is picked by pointing at the genes it takes, and its ends are cut the
way the lab cuts them.

- **Point at the region, and it lands on the genes.** Under the Target boxes in
  Guides there is now a strip of the molecule around the deletion: the genes in
  it, the bases that go, and — outside them, hatched — the two homology arms
  that will be amplified, because where the arms fall is a consequence of the
  region and is the thing worth looking at before four primers are ordered.
  Drag across it and the ends snap outward to whole genes: the first gene's own
  start, the last gene's own stop, so a deletion that stops two bases inside a
  gene stops being something you can do by accident. A gene's own bar takes that
  gene alone, and under the strip each gene is a tick box — ticking extends the
  stretch through it, unticking an end pulls it back, and a gene in the middle
  of an operon says so rather than quietly doing nothing. A stretch nobody
  annotated is still a stretch: drag over bare DNA and the coordinates stand as
  drawn.

- **Whole gene, or in frame — both are offered.** One lab deletes a gene start
  codon to stop; another keeps both codons and removes what is between them, so
  the remnant is in frame and what the operon transcribes after it is still
  translated. *Deletion ends* now carries both, and a third that keeps a set
  number of codons at each end. Which codon an end keeps depends on that gene's
  strand — the low end of a forward gene is its start codon and of a reverse
  gene its stop — so the readout names the gene and the codon rather than
  leaving it to be worked out from an arrow.

- **What has to be in frame is the join, not the length removed.** The two
  retained pieces are whole codons of their own genes, so the fusion reads
  through exactly when what *stays* is a whole number of codons — and a
  three-gene stretch whose ends keep a codon each is in frame however many
  bases went between them. Measured on a real pair of reading frames, that
  deletion leaves `ATG` reading straight into `TAA`; judging the 1,994 bases
  removed instead would have called it two bases out. Where a junction really
  is out of frame — after a nudge, say — the line says so and a button keeps
  the one or two bases that put it right. Either end can be nudged without
  losing the genes the region was picked on, and the two cuts are drawn at base
  resolution underneath, with the ruler, the gene and the translation, so what
  is kept and what goes is read rather than inferred.

- **The tube still says ΔgltA.** A design was named by looking for a feature
  whose start and end *are* the span, so keeping a codon at each end named the
  deletion after its coordinates instead — on all four arm primers, which is
  what the tube carries. The genes the region was picked on are carried beside
  the bases that go, and an operon is named by its first and last gene. The same
  rule travels to a genome-wide run, where it is applied to each CDS and the
  guide is searched inside the bases that actually go — a guide that cut outside
  them would cut the edited genome again.

- **The Guides panel stopped jumping.** Every press in that view is put back at
  the pixel it was pressed at, and the control is found again afterwards by a
  key made of its tag, class and dataset — which eleven of the nineteen drawn
  menus there share, each of them changing its own text as it is chosen. So for
  the one control the reader had just used the tiebreak was empty, the fallback
  put *a different* menu at the pressed pixel, and the panel scrolled: measured,
  choosing a target moved it 994 px. Each control is named by the label beside
  it now, and the panel's menus are dressed before the correction is measured
  rather than a frame after it, which was worth a further 8 px on the first
  frame drawn.

Eighty-two checks drive the new picker on the real page with pointer events —
the drag and its snap, the bars, the ticks and the refusal to break an operon,
the end rules on both strands, the nudges, the junction previews, a real
genome-wide run and the design the names come out of — with six more in the
page suite for the arithmetic alone and five over the Target picker. Eight
reviewers went over it from different angles before it shipped, and what they
found is in the tests: twenty-nine reverts, one per decision, each naming its
own fault. One of them is a band that was never painted at all, because the
colour it asked for was a name this file does not define; another is a deletion
across the origin read as the stretch between its pieces, which is the trap this
project records in nine other places and now in a tenth.

Two limits worth knowing: the strip draws the first 160 genes of its window and
says how many it left out, and the ruler in the two cut figures runs its labels
together past a million bases.
<!-- gene-studio:release:1.1.50.15:end -->

<!-- gene-studio:release:1.1.50.14:begin published-at=2026-11-04T10:19:51.000Z -->
### [1.1.50.14](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.14) — 2026-11-04

# Gene Studio 1.1.50.14

Three things asked for at the bench: changing an amino acid by pointing at the
amino acid, deleting an operon rather than one gene, and a workbook that stays
chosen.

- **Point at the residue, not at the bases.** Double-click an amino acid over
  the sequence — or take *Change L2 · CTG* from its right-click menu — and the
  mutagenesis window opens on that codon. Twenty residues grouped by what they
  are, and the stop; under each, the synonymous codons of **that gene's own
  translation table**, ranked by their share of the residue in the chosen host
  and marked where one is rare. Leucine in *E. coli* is offered as CTG 50 %,
  TTA 13 %, TTG 13 %, CTC 10 %, CTT 10 %, CTA 4 %, the last marked; glutamate
  as GAA 69 % against GAG 31 %, and changing the host to human turns that pair
  round without losing the codon already picked. Which codons are synonymous is
  a property of the table and not of the standard code — a gene annotated
  `/transl_table=2` has four arginine codons where table 1 has six, and the
  window reads the gene's own.

- **Picking one designs the inverse-PCR pair that puts it there.** Not with a
  designer of its own: it asks the one the Guides view already uses and then
  **chooses among the candidates that designer returns**, so the two cannot come
  to disagree about what a good primer is. The window the guide arms are held to
  is the window here — annealing 18–50 nt aimed at 60 °C within 55–65 °C, a
  70 nt ceiling, a self-dimer screen at −9 kcal/mol, and a preference for an
  oligo that binds once — and the criteria are written under the pair rather
  than left to be taken on trust. Measured on a 3,666 bp construct, L2E came out
  as `citA_L2E_F` 22 nt / 60.4 °C and `citA_L2E_R` 30 nt / 60.4 °C, ΔTm 0.0 °C,
  with the new codon riding the forward primer's 5′ tail so the whole codon is
  replaced in one step. A reverse-strand gene is the part that is easy to get
  wrong by hand: the codon offered is the gene's own, and what goes into the
  molecule is its reverse complement (`GCG` → `CGC`). The mutant can be opened
  as its own construct, taken out as a GenBank file, or the two oligos copied as
  a row each.

- **And it says what it will not do, with the reason.** A linear molecule has no
  inverse PCR. A codon split by an exon junction or by the origin is named as
  its three separate bases rather than as a false span across the hole between
  them. A residue of the frame that runs on past a stop is not a residue of that
  gene. The codon already there is not a mutation. Where the record's own
  `/translation` disagrees with the bases, that is said rather than quietly
  resolved, and a rare codon is offered with its share named instead of being
  hidden.

- **A deletion is sometimes one gene and sometimes an operon.** The Guides view
  could delete the gene you picked and nothing else — an operon had to be
  deleted by reading two coordinates off the map and typing them in, which is
  the step that is silently wrong. There is a second box now, *delete through
  this gene as well*: an operon is a contiguous stretch by definition, so
  everything between the two genes goes with them, the way it is written on a
  bench sheet. A gene the stretch cuts through rather than removes whole is
  named next to it, because a partial gene left behind is the one thing nobody
  wants to find out about afterwards.

- **A dropdown is not a way to find one gene among four thousand.** The Target
  picker offered 4,153 unlabelled rows of name and coordinates on this machine's
  1.88 Mb record — reported from the bench as opening the list, picking one,
  going back and picking the next, because nothing on the row said which gene it
  was. It is typed into now: the name, the locus tag, the gene symbol, the
  feature type and the **product** are all searched, so *division* finds ftsZ,
  and each row carries the strand, the type and the product under the name. A
  searched list keeps every feature rather than being capped, and the coding
  features come first with their length in residues.

- **A workbook chosen by hand stays chosen.** It was forgotten the moment the
  window closed, so every launch went back to scanning a folder for
  `*primer*.xlsx` — a workbook kept anywhere else, or named anything else, was
  found by nobody, and the launch asked for it again once per launch, forever.
  The file is remembered and it wins over the folder, because it is the more
  specific answer; naming a folder goes back to scanning one; *Forget the
  workbook* is the other door. The remembered path names a file this app opens
  at launch, so it is the native side's to write and the page cannot set it —
  the capability check still stands in front of every read, but what this app
  reaches for on its own is not the page's to choose.

What holds the three in place: ten new tests in the page suite, a harness of
thirty-seven checks that drives the designer on the real page with pointer
events — the menu entry, the keyboard, the host change, the refusals and the
mutant it opens — forty-four more across the Target picker and the operon
stretch, and the dialog close-geometry audit extended to cover the new window at
six viewports. Two layout faults it found were in the shared dialog
chrome rather than in the new code, and they are fixed where the chrome is
defined.
<!-- gene-studio:release:1.1.50.14:end -->

<!-- gene-studio:release:1.1.50.13:begin published-at=2026-10-28T08:07:00.000Z -->
### [1.1.50.13](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.13) — 2026-10-28

# Gene Studio 1.1.50.13

Fifty-two defects from a second adversarial bug hunt, across every half of the
application. The ones worth knowing about:

- **A stop stays stopped.** The licence record lives in the same preferences file
  the page writes its settings to, and a preference patch names keys — so a
  `remove` naming the desk's revocation took it out and the copy answered
  "licensed" again, with no new licence and nobody's authorisation. That key and
  the clock floor are the native side's now and the page cannot touch them.
  Three more doors into the same room are shut: an older signed notice replayed
  from the server no longer lifts a newer stop, pasting a stopped licence into
  the gate no longer unlocks it, and dismissing the gate the stop put up no
  longer leaves a stopped copy running — it asks about unsaved work and quits,
  and comes back if the quit is declined.

- **A read with a bad patch in the middle is not a 98 % read.** Scored as a
  mismatch, a run of unresolved calls cost more than a pair of gaps, so the
  aligner parked the Ns in insertions and invented four indels: 70 bases, 40 N
  and 90 bases against the sequence they came from answered **196 of 200
  matched, 98.0 % identity**. An N is evidence of nothing and is now worth
  nothing: the same read answers **160 of 200, 80.0 %, no indel**, while a real
  12 bp deletion and a real 9 bp insertion are unchanged. Copying a selection
  from a read that crosses the origin copies the calls picked rather than
  everything between the first and the last — 181 instead of 380 — and a
  deletion over the join is named in bases the molecule has.

- **Three bases of a codon are one stretch, and a part found across the join is
  one part.** A CDS at 13,209..5 reported its first codon as the whole plasmid:
  the start marker said *starts at 1* and pressing it selected all 13,210 bases.
  A 10×His tag rotated over the origin was annotated as fifteen bases — five
  histidines of ten — and at 24 of a 150 bp fixture's rotations the whole match
  was dropped in favour of two shorter ones. Both are the same arithmetic, and
  the drawings, the terminator stems and the ribosome binding sites are read
  round the molecule with it: a binding site now answers the same at all 174
  rotations of its fixture.

- **A record cut short is not a record with less in it.** A GenBank file
  declaring 400 bp whose ORIGIN carries four opened as a four-base molecule, and
  a save would have written that out as a complete, shorter construct. It is
  refused by name now — measured against 7,715 GenBank files in this machine's
  own folders, not one of which trips it. A wrapped DEFINITION, an explicitly
  empty `/replace`, the spaces inside `/PCR_primers`, a `.dna`'s creation date
  and sequence class, a blank row in a workbook and a location naming another
  accession all survive a round trip now; none of them did.

- **A tail does not anneal, and a cached temperature is only the temperature of
  the conditions it was computed in.** The facts line, the PCR advice and the
  Gibson table quoted the whole oligo's melting point beside a binding they had
  just said carried a 20 nt overhang — 75.4 °C where what pairs melts at 72.4,
  and 74.6 against 62.2 on a Gibson primer, so one too cold to work could not
  trip its own warning. And changing the salt or the primer concentration in
  Settings left every figure where it was: 72.1 °C and a 52 °C anneal held while
  500 mM Na⁺ makes them 84.1 and 64.

- **A gene over a line break is pointed only where it ends.** The linear map put
  an arrowhead on both pieces, the second of them claiming the gene stops at the
  end of the line; a spliced gene's connector hung 20 px under the exons it
  joins, and two exons within 5 px of each other were drawn at two heights. The
  navigator's cut marks no longer stay where they were when the picked enzyme
  changes, a thirty-character name is no longer written 124 px off the left of
  the window, and a go-to in the one-line sequence lands where the renderer
  reads it rather than 1.2 bases away.

- **A referral is a code or the account they sign in with.** The box took six
  characters with the capitals forced, so the e-mail somebody was told to put in
  it could not be typed — and what did arrive was stripped to six characters of
  nonsense that the desk then looked up as a code. Either shape goes through as
  it was typed now, and the desk resolves a code against the codes its holders
  have and an account against the people in it, saying by name when it resolves
  to nobody or to several.

Thirty-seven regression tests in the page suite and eight more across the
licence, save and packaging harnesses, each built from the measurement that
named the fault; the reasoning behind every threshold is in the project
record. One
finding went the other way: the record said a read's end is kept when it ties
the anchor, the code never did, and the code was right — nineteen calls agreeing
four of nineteen are noise, so the record was corrected instead.
<!-- gene-studio:release:1.1.50.13:end -->

<!-- gene-studio:release:1.1.50.12:begin published-at=2026-10-27T23:46:37.000Z -->
### [1.1.50.12](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.12) — 2026-10-27

# Gene Studio 1.1.50.12

Golden Gate guide cloning, read round the circle and told what else the enzyme
does to the vector.

- **A plasmid has no first base.** Every read in the Golden Gate pair search was
  a flat slice of the sequence, so a stuffer sitting near a circular vector's
  origin had its window cut short and the pair the vector was built with went
  missing: *No GGTCTC on the sense strand in the 10 bp before the stuffer*,
  about a vector carrying that pair 2,990 bases away round the circle. The
  windows, the overhangs and the fill bases are all read across the join now,
  and the answer is the same whatever base the vector calls 1. The blind zone
  was a window's width at each end — 21 rotations of a 162 bp fixture and 21 of
  a 442 bp one, so it did not shrink as the vector grew.

- **The enzyme's other cuts in the backbone are counted and named.** A third
  cut anywhere else breaks the backbone into pieces no pair of oligos closes,
  which is the whole reason domestication exists, and nothing said how many
  cuts the enzyme has in the vector in front of you. The oligo panel and the
  design checklist now say so, with the size of the piece the nearest one
  leaves. Nothing is refused on it: 83–86 % of random 4 kb backbones carry
  another cut somewhere and a domesticated vector carries none, which is what
  makes the count worth printing when it is not. It counts cuts and not sites,
  because a site lying wholly inside the stuffer still cuts past its end.

- **A blocked outer site is not a blocked flank.** The pair is chosen outermost
  because in a digest every site cuts — but a host mark on that one leaves the
  inner ones cutting, and the arm ends at the first the host does not block.
  The template line now names that site and says what cutting there costs:
  more of the stuffer left in the product, or, where the cut only eats into the
  fill, nothing at all, in which case the oligos can be rebuilt rather than the
  template regrown. A flank that will still cut reads amber rather than red.

- **Two cuts that pass each other leave nothing to ligate to.** Reading round
  the circle made that geometry reachable, so it is refused: a circle has to
  keep some backbone duplex, and a linear template cannot be cut past its own
  end. A line's flush end — zero duplex, the top strand still there as an
  overhang — is an ordinary design and is not refused with them.

- **Thirteen regression tests** and the reasoning behind each threshold, from an
  adversarial review of the change.
<!-- gene-studio:release:1.1.50.12:end -->

<!-- gene-studio:release:1.1.50.11:begin published-at=2026-10-27T19:01:05.000Z -->
### [1.1.50.11](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.11) — 2026-10-27

Gene Studio 1.1.50.11 lets a guide be cloned with any Type IIS enzyme the picker offers, and shows a spacer whole.

- **A Golden Gate enzyme is looked for as far out as it actually reaches.** The pair of recognition sites that releases a vector's stuffer was looked for in 20 bases either side of it — the room a BsaI needs. An enzyme that cuts further out stands further back from its own cut, so on a vector built for it the site was outside the window and the design answered that the vector carried no pair. Of the 182 Type IIS enzymes the picker offers, 60 could not be used on any vector at all, and 65 more only where the stuffer was marked exactly on the cut. The window is the enzyme's own reach now.
- **A recognition site is read as a pattern.** 48 of those enzymes have an IUPAC code in their site — MmeI's `TCCRAC`, BaeI, BcgI — and were matched as literal text, so none of them was ever found on a real vector while a vector carrying the letters `TCCRAC` was. The site a design is built on and the site the digest draws are read the same way now. A site so unspecific that it is found in most vectors is refused rather than reported as a finding.
- **Where a vector carries more than one site, the oligos are built on the outer one.** Every site cuts, so the backbone ends at the outermost and the piece between comes away with the stuffer; a design built on the inner site cannot close the vector. Checked against this app's own digest.
- **A pair that cannot replace what was marked says so.** An enzyme whose cut falls inside the stuffer on both strands is refused with the number of bases in the sentence, as is one that cuts on both sides of its own site, and one whose two cuts between them leave nothing to replace. Where only the overhang reaches in, the oligos are still designed and the panel says how much of the stuffer stays in the product — the completed vector beside them replaces the whole of it, and those two had been disagreeing with nothing on screen admitting it. A vector that was chosen and could not be read now says why instead of falling back to a published convention in silence.
- **A guide's spacer is read on one line.** *Genomic target context* broke its rows every 24 bases while opening with 12 bases of flank, so a 20 nt spacer was split 12 and 8 across two lines — every guide, and the one thing the panel is for. A row ends where a region ends now, so the spacer and its PAM are read together, and the bases stay on the same column grid as the lines above and below.
<!-- gene-studio:release:1.1.50.11:end -->

<!-- gene-studio:release:1.1.50.10:begin published-at=2026-10-27T01:52:50.000Z -->
### [1.1.50.10](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.10) — 2026-10-27

Gene Studio 1.1.50.10 fixes 74 faults that ten outside reviewers found going through the app one area at a time, and keeps the window alive when reads are opened with text selected.

- **Opening reads no longer stops the workspace display.** Text was sometimes selected somewhere in the window when reads were chosen for the 16S panel: a construct name after ⌘A, or a line of the notes. About a second later the window went blank with *The workspace display stopped*, every time. The cause was the fade at the edge of a wide table. It was drawn by a scroll-driven animation, and Chromium cannot finish drawing a text selection in the frame where that animation falls out of date. The fade is still there, drawn another way, and the crash is gone.
- **⌘A selects in the Open panel.** Picking a whole results folder used to take ⇧-clicks, because ⌘A did nothing in the system's Open and Save panels. ⌘V, ⌘X and ⌘Z did not reach their *Go to folder* field either. They all do now. In the window itself, ⌘A still selects the DNA or the text in a field, as before.
- **"Identify every sample", not "every samples".** The button that sends a whole plate to SILVA or JGI counts in English: *every sample*, *the unanswered sample*, or *the 3 unanswered samples*.
- **A dropped trace stays where it was dropped.** A `.ab1` dropped onto a construct that already had reads vanished at the next tab switch. It is saved the way a read opened from the panel is, and it goes to the construct it was dropped on even if the tab changes while it is being read.
- **An indel in a Sanger read is one event, where it is.** A deletion just past the origin was counted as one-base deletions, one per base — near the end of a read, enough to cost the read its alignment. Bases a read carries past the end of a linear construct were placed before base 1. A read of Ns no longer aligns at 100 %.
- **16S: two samples stay two, and a plate is searched whole.** `Batch_S1F` and `Batch_S2R` were merged into one sample, and a same-named read from another run could join the first run's. JGI was asked about the first 48 samples of a plate and the rest read *returned nothing*; a larger plate goes in runs of 48 now. A hit is not called settled past a species whose identity is unknown. A pasted read survives the panel redrawing, a second Identify no longer marks the first search failed, a SILVA job cut off by quitting can be sent again, and a reverse read's ambiguity codes show as their complements rather than N.
- **A drag over the origin selects what was dragged over.** On the map it selected past the end of the molecule, so a copy or a delete took only part of it, and a backwards drag on a linear map selected the wrong stretch. Cuts, introns and selections over the origin or a row break are drawn where they are: the navigator no longer paints the part left out, a single-row sequence paints both ends of a selection, a staggered cut over a row break is drawn on the right base, and a spliced feature over the origin keeps its intron. A search mark on a linear ring no longer runs ten degrees long, and hiding a feature takes it off the navigator.
- **An edit keeps what it did not change.** Changing bases inside a CDS left its `/translation` alone, so GenBank exported a protein the gene no longer makes; a translation that matched its bases is recomputed now, and one that never did is removed with a note. A case-only replace no longer merges a spliced feature's pieces, moving the origin keeps a whole-molecule feature whole and each piece's colour with it, and a megabase paste in mixed case goes in.
- **Undo is each tab's own.** Typing in a second tab after the first left nothing there to undo. After an undo the caret could sit past the end, where Backspace did nothing. And the History view put the saved mark on whatever version sat at the saved depth, not on the version that was saved.
- **Files keep what they said.** A circular `join(1..10,91..100)` is still read as crossing the origin, but it is written back as the file spelled it, and a location of three or more pieces keeps its order. A `.dna` keeps partial ends, `order()` and the `<…>` in a name or a note; one saved as GenBank keeps its accession, organism and references; and one cut short — a Dropbox file still syncing — says it is incomplete instead of opening with no features. A tailed primer keeps its `/experiment` and `/db_xref`, a long GenBank header is no longer cut at 64,000 characters, a GenBank record with no features no longer saves its sequence twice, and a circular FASTA comes back circular.
- **A digest cuts where the enzymes cut.** Two enzymes cutting at one place make one cut — EcoRI with SapI gave two whole molecules. An enzyme REBASE records no cut position for is listed as such, never drawn or digested as a blunt cut. *Pin as lane* works again. A short run keeps small fragments apart. A suggested digest is one that cuts this DNA as grown in its host, not an MboI that Dam blocks. One cut in a circle gives one fragment holding every feature. Importing SnapGene's enzyme sets no longer writes over one edited here, and a methylase mark on the bottom strand of a site is read as one.
- **Primers and cloning.** A Gibson product carries a donor feature's pieces to where they land. Golden Gate oligos for an enzyme that leaves a 3′ overhang put it on the right end. Inverse PCR refuses a linear template and says why. Removing the primer chosen in *Amplify with* no longer breaks the Primers view. A deletion's junction Tm is worked out in the order the primers make it. A sequencing plan for a selection over the origin plans the bases selected. The freezer finds a degenerate primer, and adding Gibson primers to a vector can be undone.
- **Analyses.** PGAP is given every contig of a draft genome and opens every record it returns. A locus tag two proteins share annotates neither of them. A failed inverse-PCR guide design exports no primers, rather than Golden Gate oligos under its name. Long ORFs and terminators are found through the origin, a terminator's span covers its T-run, and a run of Ns is not a palindrome.
- **Search and History.** A copy opened from History no longer shares its records, or its traces, with the construct it came from; editing it changed what an undo there would put back. A construct emptied of bases survives a restart with its history. A protein hit in a gene across the origin selects where it is, `2..1` on a circle selects the whole molecule, `/…/i` is a pattern again, and a pattern search that stops at 20,000 hits says so.
- **Settings stay as they were set.** A setting changed in the window no longer puts back what the app saved after launch — a renewed licence, the last folder, shortcuts — and preference writes land in the order they were made, quitting included.
- **Safety.** A stopped licence stays stopped however its signature is spelled. The Addgene sign-in hands only web links to the system. A PGAP result that cannot be copied is reported and kept rather than lost. A file reached through a chain of links is saved through the whole chain. On Windows and Linux a `.faa` opens from the command line, and on Linux a folder named in decomposed Hangul is opened as it is spelled.
<!-- gene-studio:release:1.1.50.10:end -->

<!-- gene-studio:release:1.1.50.9:begin published-at=2026-10-26T15:04:11.000Z -->
### [1.1.50.9](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.9) — 2026-10-26

Gene Studio 1.1.50.9 makes the 16S panel take the reads a sequencing service actually sends, shows them, and names the strain from NCBI, SILVA or JGI — with what BacDive knows about it.

- **Forward and reverse reads pair wherever the primer sits in the name.** Only the end of a name was read, so `S1_27F_A01` and `S1_1492R_B01` (a plate well after the primer), `S1(27F)`, `27F_S1` and `S1F`/`S1R` each came in as two samples of one read, and nothing was merged. The primer is found anywhere in the name now, a well or run number after it is set aside, and `S1F S2F S1R S2R` is two samples rather than one. A word that merely ends in r, like `Water`, is no longer taken for a reverse read.
- **Reads whose names say nothing are paired by their overlap.** The forward and reverse reads of one amplicon overlap the wrong way round to each other, and two samples' forward reads never do; each read's best partner has to name it back. A read that overlaps two others about as well is left for you, with *Pair with…*, and a pair can be taken apart with *Unpair*. Where no name says which read runs along the gene, the conserved 16S primer sites decide, so the contig reads 5′ to 3′.
- **The reads are on the panel.** *Reads* lays both chromatograms under the merged sequence — the reverse read turned round, each peak on its own base — with every difference marked and stepped through, saying what each read called and at what quality. Each row names the files it was made from.
- **`.seq`, FASTA and pasted reads are reads.** A service's results folder can be dropped whole: the traces are taken, the `.seq` and `_revComp.fasta` copies of them are not read twice, and the PDFs and web pages are counted and left out. *Paste reads* takes a forward and a reverse read from anywhere.
- **Identify against NCBI, SILVA or JGI.** SILVA classifies a whole plate in one job on its ACT service, in about five minutes: SILVA's taxonomy to genus, GTDB's to species, and the nearest references with their identity. JGI BLASTs each sample against the 16S genes of IMG/M's isolate genomes, 10–40 seconds each, judged by species rather than by isolate. Neither offers an API, so the app makes the requests their own pages make; if one changes, the row says so and offers its page with the sequence copied.
- **BacDive, when you want it.** An identified sample shows what DSMZ's BacDive holds on the strain the search matched — type strain, culture collections, Gram stain, shape, motility, spores, oxygen, temperature, pH, salt, where it was isolated, biosafety level — and says plainly that it describes that strain, not your isolate.
- **Submit sends.** The homolog search no longer asks for a tick before it sends; what is sent, and where, is still written beside the button. A finished result opens at its top rather than below the fold.
<!-- gene-studio:release:1.1.50.9:end -->

<!-- gene-studio:release:1.1.50.8:begin published-at=2026-10-26T02:15:46.000Z -->
### [1.1.50.8](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.8) — 2026-10-26

Gene Studio 1.1.50.8 answers a folder search with the folder, where it is typed.

- **A folder is an answer.** Typing a folder's name in Home's file search did find the files inside it — the path is searched — but the folder itself was in no answer, and nothing under the box moved while it was typed: the favourite folders sit between the box and the list, so in an 800 px window the first result began at the bottom edge. The box now answers under itself: the folders the search names, with where each one is and how many files it holds, and how many files match, as a press that goes down to the list. `Escherichia coli` names that folder and `Escherichia coli genome` beside it, not the thirty folders under them. It finds folders outside the favourites too, up to your home folder, and old cards recorded without a full path are marked as such.
- **Pressing a folder goes into it.** The list narrows to that folder and the view moves to its files, in Details or Cards, with every file shown; *Only in SpCas9 ×* sits under the box and at the head of the list for as long as it is narrowed, and its × shows everything again. Searching inside it finds the folders below it, and if the folder is renamed in Finder the list follows. A card can now be reached and opened from the keyboard, like a row.
- **A folder is said with spaces.** `Escherichia coli SpCas9` finds the folder `Escherichia coli/SpCas9`, `SnapGene Library` finds `8. SnapGene_Library`, and a path pasted from Windows Explorer finds its folder: an unquoted search reads a slash, a backslash or an underscore as the space somebody types for it. A hyphen is still part of a name, and a quoted phrase is still literal. When two words find nothing together but would apart, the answer offers *Try A + B*.
- **A hidden match says so.** A search whose only matches were kept out by the Show and Hide filters said there was nothing. It now says how many match and which extensions hide them, with *Show them* — a folder of traces under a hidden `.ab1` read as a folder that does not exist.
- **Enter opens the file and nothing else.** Opening a file from Home with Enter, after leaving a feature selected in the Features table, also opened that previous construct's feature editor: Home closed at once and the same key went on to the table.
- **The search reads its operators the same way every time.** A `/pattern/g` answered true, false, true about one file down one list; `-_` hid every file; `-/A[0-9]+/` was cut in two at its `+`; and a quoted `“A + B”` was split at the `+`. These were shared with the Sanger trace picker, which is fixed with it.
<!-- gene-studio:release:1.1.50.8:end -->

<!-- gene-studio:release:1.1.50.7:begin published-at=2026-10-25T06:13:09.000Z -->
### [1.1.50.7](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.7) — 2026-10-25

Gene Studio 1.1.50.7 puts the external-service notice where the button that demands it can be read beside it.

- **The notice you are asked to tick is on screen with the button that asks for it.** Pressing Submit in Homolog & domain search — which is where Identify in the 16S panel sends a merged sequence — refused with *review and tick the external-service notice first*, about a tick box that was not on the screen: it was the last thing in the scrolling column, after every provider card, while Submit is pinned to the window. Measured in a 1440×900 window: the button at y 820–852, the notice at 1123–1166, so 365 px below the fold of a column with 384 px hidden under it. Scrolling down reached it, which is how it had gone unreported; nothing said it was there. It is a band of its own above the buttons now, so what is being sent, where it is going and the button that sends it are read in one place — which is the point of saying it at all. Same shape as Unlock sitting 101 px below the fold of the licence window.
- **A refusal points at the box it is about.** Both notices — the one for an external provider and the one for a local DNMBsuite run — now move the keyboard focus to the tick box they are refusing over, rather than leaving the reader to work out which of the things on screen is meant.
<!-- gene-studio:release:1.1.50.7:end -->

<!-- gene-studio:release:1.1.50.6:begin published-at=2026-10-24T21:15:17.000Z -->
### [1.1.50.6](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.6) — 2026-10-24

Gene Studio 1.1.50.6 is seventeen fixes to the 16S identification panel, including one that stopped its drop zone taking a drop at all.

- **Reads dropped on the 16S panel go to the 16S panel.** They never did: the window raises a full-screen veil the moment a file drag enters it, and that veil — not the zone under it — was what every drop landed on, so reads dropped on "Drop .ab1 reads here" were filed against whatever construct happened to be open and the view switched to Sanger. Measured by asking the page what sits in the middle of the drop zone during a drag: the veil. The two other ways in, the Choose button and the attached reads, were unaffected.
- **The last bases two reads share are judged, not assumed.** The window handed to the aligner is measured along a diagonal, which counts no insertions — so an insertion in one read pushed the last shared bases outside it, where they were filed as the end of a read rather than as a place the two reads disagree. Measured: seven bases where a Q50 read disagreed with a Q20 read came back as the poorer read's, with the row saying 393 of 393 at 100 %.
- **Two reads that disagree where both of them are good are refused.** The stretch where both reads are well called could only ever rescue a pair, never refuse one — so a pair agreeing at 94 % overall was merged while half of the bases both reads called well disagreed. Agreement over a short stretch can be the gene being conserved; disagreement where both reads are good cannot.
- **Two files of one name arriving together are no longer both taken.** A name was checked against the files already loaded but not against the rest of the same drop, so the second quietly replaced the first — and a name is now one name whatever its capitals, since this is a filesystem that will not hold two of them in a folder.
- **A hit whose identity could not be worked out is unknown, not zero.** It was being read as a record 99 points away, which is exactly backwards: an unknown rival settled an identification instead of leaving it open. And a record with no organism name that is demonstrably far away no longer vetoes an answer nothing is competing with.
- **The figure marks a disagreement where it sits in the merged sequence.** It was marking it where it sits in the *forward read*, which is not the same place the moment the reverse read reaches further left than the forward one — and 9F and 1492R are not aimed at the same base. Measured: a pair differing at exactly one of the 700 bases it shares was drawn with 201 marks, which is the wall of red this figure draws when a pair is wrong.
- **An overlap long enough to join on can still be thin evidence, and the row says so.** A 16S gene is conserved in blocks of 50–100 bases, so two reads that barely meet agree perfectly rather more easily than two that overlap properly. Under 150 shared bases the row says how little the join rests on instead of saying "They agree" in the same words it uses for a 500-base overlap.
- **A search that is still running, one that ended badly, and one that was run before the trimming changed all said nothing at all** — the same blank as a sample nobody had asked about. Each says what it is now, about the newest attempt at that sequence, and a provider asking to be left alone for a minute is no longer reported as a search that died. The last of those is the trimming control's own doing: a row is matched on the merged sequence, so changing the trimming rightly takes the name off every row that had one, and with nothing said it looked like the answers being thrown away.
- **Three things that were there and said nothing.** A third file for one sample — `-9F`, `-27F` and `-1492R` is a real way a plate comes back — was kept and never shown, so the row listed two reads as though that were all there was; an attached read with no bases to take was passed over while the button beside it had just counted it; and a file with no primer at the end of its name was called a forward read, which is a claim about the file rather than a description of it.
- **The panel's own two menus are the app's own again.** A menu built by a view render stayed the system's popup until some later redraw found it: measured, 2 of the 93 menus on screen, and they were these.
- **The merged figure holds its own letters.** The labels sat on a baseline that left their line box ending exactly on the figure's edge, so every descender was painted outside it and covered by the next row — on the installed build it read *overtap 865 bp*.
- **Smaller things.** A row no longer says two reads agree at *all* the bases they share when it has just counted one that they do not; Clear no longer leaves the last drop's warning standing over an empty panel; and the walk that joins two reads no longer searches its column list from the start at every deletion.
<!-- gene-studio:release:1.1.50.6:end -->

<!-- gene-studio:release:1.1.50.5:begin published-at=2026-10-24T12:26:38.000Z -->
### [1.1.50.5](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.5) — 2026-10-24

Gene Studio 1.1.50.5 adds a 16S identification workspace, opens Sanger inspection on the aligned view, and fixes a plasmid nobody cut being reported as cut.

- **A 16S workspace: two reads of one gene, joined and searched as one sequence.** Drop the forward and reverse reads of each sample — `9F` and `1492R`, or any pair whose names end in F and R — and each pair is merged into the contig neither read reaches alone, then sent to NCBI blastn against the curated 16S type-strain set. Where the two reads disagree the better call wins: the base's own Phred, qualified by its neighbourhood and by how far it sits from the read's decaying end. Measured on six real pairs, the overlap runs 627–865 bases and agrees 99.5 % of the time or better where both reads are good; merged, the five samples of one species come out identical to each other and 79 % against the one that is a different genus. Two reads that are not one sample are refused rather than joined — but only when the disagreement is not explained by one read having decayed, since that is what the ends of a Sanger read do. Each row draws where the two reads meet, says which of identity, coverage and the distance to the next species is standing between it and a name, and keeps the answer beside the sample it belongs to.
- **Sanger inspection opens on the aligned view, on the pileup's own columns.** The card used to open on the original trace, so seeing which peak matched which base of the construct took a press every time; and it built its columns from the one read it was showing, so where another read carried an insertion the same stretch sat three columns apart in the two panels. A call with no column of its own — a trimmed end, an off-template block, an unaligned read — still shows its original trace and says why.
- **Taking reads off keeps the place you were reading.** Detaching one read sent the inspection back to the start, detaching the inspected read left the card blank, and the pinned column in the pileup slid by every column the removed read had inserted. The inspected read now stays on its call; if it goes, the next read covering the same base is opened there.
- **A plasmid nobody cut is no longer reported as cut through anything.** With no enzyme picked, the one piece starts at the origin — and reading that as a cut made a feature crossing the origin come back as destroyed by a digest with nothing in it. The same row called an uncut circle's ends open; it reads as circular and closed.
- **A feature the colour of the paper is still drawn as a feature.** A white fill had no edge at all: measured against the light theme's paper it came out at 1.00 contrast, so the bar took its lane, carried its name and showed nothing, and on the ring it was a gap. It is given a hairline of its own colour now, in all three drawings.
- **The Guides panel stays where you left it.** Every press rebuilt the view and the page jumped — measured, choosing a candidate threw the pressed button 294 px up. A genome-wide run can also be given a numbered stretch of the CDS list, stopped part-way without losing what it has designed, and carried on from where it stopped; the panel says plainly that the designs live in that window until one of the two downloads is pressed.
- **How it works has a page on the 16S workspace**, and those pages are drawn by a test for the first time — which found two of them printing their own asterisks, since that page renderer reads `**bold**` and `` `code` `` and nothing else.
- **The merged figure is drawn at the size it is given**, on a phone as on a desktop. It carries a viewBox, so filling the card stretched it sideways and not down — the labels came out 1.8 times wide and ran off the end of the bar they belong to — and the two bulk buttons were wider than the window. (Both came out of making the screenshot harness tell the truth: macOS will not make a headless window narrower than 500 px, so every phone capture had been a 500 px layout with its right-hand side cut off.)
- **Smaller things.** One base selected in Sanger no longer opens Digest's selected-stretch card about it, or offers itself as a sequencing target without saying what it is; a long read name and its figure no longer print over each other in the phone's read map.
<!-- gene-studio:release:1.1.50.5:end -->

<!-- gene-studio:release:1.1.50.4:begin published-at=2026-10-22T12:49:48.000Z -->
### [1.1.50.4](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.4) — 2026-10-22

Gene Studio 1.1.50.4 makes the Guides panel's two insertion sites tellable apart wherever they are drawn, and stops its fields getting worse as the window gets wider.

- **The gRNA and homology-arm sites carry one colour each, everywhere.** The legend dot beside the template, the mark on the preview ring, the underline under the site's own bases and the card you type the coordinates into were not agreeing; the colour had in fact never reached the two cards at all. They are a red and a blue now, each chosen for the theme it is read on rather than one pair asked to work on both — and the colour written into a saved vector is unchanged, so a file made by an earlier build opens the same.
- **Both sites can be found on the preview ring.** A 20 bp site on a 2.7 kb plasmid was about three pixels of arc, drawn among the template's own features at whatever radius happened to be free — so the two marks the card exists to compare read as two different kinds of thing. They sit together outside the features now, at a size the eye can land on, and two sites set to the same bases are drawn as two marks rather than one on top of the other.
- **The editing-vector fields no longer get narrower as the window gets wider.** On a wide screen *Template DNA* came out narrower than it does on a laptop and *U6 guide* was stranded alone on a row of its own. The block keeps the same two-by-two at every width, and three menus that had been cut short on a wide screen — the template, where it was grown and the spacer rule — now show their whole text.
- **A replacement range is one line.** *Replace from* and *through* are the two ends of one span and were being laid out as two unrelated fields, which on a wide card put them on opposite diagonals with a gap between them. They are side by side, at the same width as every other number box in the panel.
- **The sequence picker is as tall as its own text.** The band of bases you pick a site on was reserving a lane sized for the full sequence view — about eleven pixels per row more than it needed — so the strip was a fixed, over-tall box whatever was in it.
<!-- gene-studio:release:1.1.50.4:end -->

<!-- gene-studio:release:1.1.50.3:begin published-at=2026-10-21T17:08:54.000Z -->
### [1.1.50.3](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.3) — 2026-10-21

Gene Studio 1.1.50.3 takes a whole genome-wide guide design away in one file, and quiets two panels that were marking the same thing four times over.

- **A genome-wide run comes away whole**: *Download workbook + every vector (.zip)* puts the primer workbook and one annotated GenBank per design in a single archive, instead of a hundred CDS meaning a hundred presses on a hundred selected rows. A design whose vector cannot be rebuilt is named in `not-saved.txt` rather than being quietly one file fewer, and two designs that want the same file name are both kept.
- **Designing every annotated CDS at once says so where the choice is made.** It was always one option above Output — *All CDS — genome-wide* — and read as not existing at all.
- **The Guides panel is marked by its cards, not by rails down their edges.** A selected row was carrying its wash, a blue rank chip, a blue score, the word *Selected* **and** a 3 px rail — which, drawn as an inset shadow inside a rounded card, was clipped to a point at both ends. The rails are gone; what each of them was actually saying — which site a change belongs to, which arm a fragment is — is kept as the card's own border and ground.
- **A methylation tally is no longer dressed as a warning**: the summary takes its amber only when the assessment found an overlap or an interference to look at, and takes it from the theme rather than from a colour fixed against a white page.
- **The two primer inventories wear calmer labels, and one fewer meaning.** *This construct* was in the forward-primer green while, two columns to its right, the same green marks a forward primer — so the live list takes the accent and the freezer takes slate. The chips are read at reading size rather than shouted in capitals, and the line saying which construct the rows belong to is legible.
<!-- gene-studio:release:1.1.50.3:end -->

<!-- gene-studio:release:1.1.50.2:begin published-at=2026-10-21T09:30:14.000Z -->
### [1.1.50.2](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.2) — 2026-10-21

Gene Studio 1.1.50.2 turns the licence request into a form, puts a map of the whole template under the Guides picker, and lets an editing vector say which strain it was grown in — which is what decides whether the enzyme can cut it.

- **Asking for a licence is a form, not an empty mail**: name, e-mail, lab or institution and country are fields in the window, all required and all named in one answer. Well-known institutions and every country are searchable as you type, so the request arrives complete and the only thing left to decide is how long it runs.
- **The desk decides how long**: an approval period set on the desk is the period issued, so a trial given a year is a year rather than silently a month.
- **A navigator under the template picker**: a strip of the whole template sits below the bases with the gRNA site and the homology arms drawn on it, so moving between them is a press rather than a long drag. A feature crossing the origin is drawn as its two pieces, the readout says where the window really is, and a drag that runs past the laid-out window moves it when the pointer is released rather than mid-scrub.
- **The strain an editing vector was grown in**: choose it on the editing-vector card and the note judges the two cloning sites flanking the stuffer — not the whole vector, which was wrong in both directions: a warning for a blocked site nowhere near the insertion point, and a clean verdict for a vector the enzyme cannot cut at all. A strain profile this copy cannot read is said to be unassessed rather than treated as having no marks.
- **Sanger `.ab1` inspection** is laid out on its own frame again, with the waveform, the base, quality and reference rows aligned to one axis.
- **Pasting a protein** is read as amino acids instead of being refused as a sequence with bad letters.
<!-- gene-studio:release:1.1.50.2:end -->

<!-- gene-studio:release:1.1.50.1:begin published-at=2026-10-21T00:31:15.000Z -->
### [1.1.50.1](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50.1) — 2026-10-21

Gene Studio 1.1.50.1 brings Sanger review that shows deletions, insertions and junctions on the read map, and reads much more of what SnapGene keeps in a `.dna`, including its history of how a construct was made.

- **Sanger traces**: the whole read scrolls sideways with the wheel or a drag, at Compact, Standard or Wide spacing, and peak heights are scaled to the signal nearby. The trace keeps its place when the view is rebuilt.
- **Sanger structure**: a deletion is cut into its read on the map, an insertion is marked, and a read that matches at the start and then carries something else is drawn that way. Every matching stretch is found, short ones included, on both strands. Indels in a region that only loosely matches the construct are marked as unconfirmed. On a genome the map zooms to where the reads are.
- **SnapGene colours and notes**: colours set with Set DNA Color are read, drawn and written back. The organism, the strain a construct was transformed into, natural or synthetic, DNA ends, citation details, primer descriptions and colours, and hidden features and primers come through. Multi-value qualifiers (db_xref, GO terms, notes), `transl_except` and collection dates are no longer lost.
- **SnapGene history**: the History view shows how a construct was made in SnapGene — each edit and cloning step with what went into it — and any earlier version opens as its own tab.
- **Segment colours**: a feature coloured piece by piece in SnapGene (for example a mutated codon inside a gene) is drawn piece by piece on the map, the linear view and the sequence.
- **Digest from a selection**: select a stretch and open Digest to see the enzymes that cut only inside it and the pairs that cut it out, with fragment size and whether the remaining ends rejoin. Isoschizomers are grouped only when they cut alike, methylation included.
- **Hiding features**: right-click a feature on the map to hide it, the selected features, or every feature of its type. The Features panel lists what is hidden, with Show and Show all. Hiding can be undone and is kept in GenBank and `.dna` files.
<!-- gene-studio:release:1.1.50.1:end -->

<!-- gene-studio:release:1.1.50:begin published-at=2026-10-18T13:15:10.000Z -->
### [1.1.50](https://github.com/JAEYOONSUNG/GeneStudio-releases/releases/tag/v1.1.50) — 2026-10-18

Gene Studio 1.1.50 gathers every earlier build into one release. From here on, updates are numbered 1.1.50.1, 1.1.50.2 and so on. Copies on a 1.4.x build cannot update to it by themselves: download it once from this page, and later updates install themselves.

- **Maps**: circular and linear maps of double- and single-stranded molecules. Features are packed per strand, names are placed on the arc or in margin columns with curved or straight leader lines, and crowded poles stack outward. A cut tick shows the end it leaves. Primers are drawn as arrows with their 5′ tails. Hover cards cover features, primers and cuts. Selections can be measured as arcs and read as the two fragments they make. A multiline centre title is optional, and cut-site shortcuts cover All, Unique, Double and 3+ cutters.
- **Sequence view**: both strands with gggenes-style feature arrows, translations under their codons, primers above and below, and stepped cuts through both strands. Includes a whole-molecule navigator, ⌘A select-all with copy, a copy button on each bottom readout value, and a Find similar comparison that aligns a query through insertions and deletions against the reference.
- **Find and go to**: DNA (IUPAC and regular expressions, widening to near matches), protein over translated regions, any feature field, and Go to a base or range. Searches start from the current selection or reading position, and the last searches are a key away.
- **Digests and gel**: 1,113 REBASE enzymes with the Commercial set as default, and Dam/Dcm/EcoKI methylation checked against the host strain. The simulated agarose gel shows ladders, tracking dyes (including NEB purple and Orange G) and a bigger plate. Suggest digests is included.
- **Feature table**: every qualifier as a column in GenBank order, plus computed %GC, mass, pI, GRAVY and RBS scoring. Columns can be pinned. CDS cards show the protein, accessions and qualifiers.
- **Primers and PCR**: matching by the 3′ seed, with the lab freezer workbook (any layout via Columns…), stock box and well locations, an Exact matches only filter, and two-row PCR size readouts. ⌘R opens a primer from a selection or search hit, and ⌘D opens a PCR fragment or selected DNA as a new linear construct with annotations kept.
- **Cloning and assembly**: restriction and Gibson cloning, Golden Gate with domestication and warnings for internal sites, and Join parts with PCR primer design for Gibson/HiFi and Golden Gate.
- **Guide RNAs**: guide scoring and ranked candidates at alternative positions, Golden Gate oligos, Gibson inverse-PCR and four-primer deletion arms. Methylation of the target DNA is assessed per strain, and Guide design opens straight from a selected CDS.
- **Sanger**: `.ab1`/`.abi` traces (including `.gz`) shown as a pileup in construct coordinates, with chromatograms under their bases, gapped alignment of indels and quality-aware calls. A live traces folder follows Finder renames, and the library shows Cards or Details.
- **Align and trees**: ggmsa-style alignments with figure export and sequence logos, plus per-column inspection and local sequence analyses. IQ-TREE 3 with ModelFinder, UFBoot and SH-aLRT, ancestral states, and a Tree studio with layouts, presets, heatmap layers, symbols and clade backgrounds.
- **Homology and analyses**: NCBI and UniProt BLAST, HMMER, Pfam, CD-Search, Foldseek, HHpred and AlphaFold Server handoffs, with retrieval of hit sequences. SignalP 5 and 6, InterProScan, eggNOG, DefenseFinder and Prodigal pipelines run with visible progress.
- **Strain DB**: 54 built-in strains from 50 NCBI reference genomes. Each has codon, tRNA and RBS evidence, plus restriction–modification systems with linked M/R/S/C loci, catalytic and cofactor motifs measured against predicted structures, Type I half-site reading, and REBASE strain and locus comparison. The profile list stays on screen while the import column changes.
- **DNMB**: imports DNMBsuite result folders and runs modules in an isolated Docker container. Prepare fetches each module's databases once. Connected reports survive updates and can be detached, and 17 bundled reports are drawn as responsive panels from their chart data.
- **Files and Home**: GenBank, FASTA, SnapGene `.dna` (methylation flags kept), ApE, xlsx and Sanger formats, detected by content rather than file extension. Save As makes a copy in a new tab. Home has starred files, full recent history, last-viewed dates and sorting, a single clear button in search, and reorderable file tabs.
- **Window and platforms**: view tabs span the window above the sidebar, with a dark theme, drawn menus throughout and Escape closing the open dialog. macOS document icons and a branded installer are included. Builds are Windows Setup and portable, Linux AppImage and `.deb` with MIME types, and a web viewer and iPhone home-screen app.
- **Licence and updates**: an offline machine-bound licence that renews or is revoked by itself, with a request form. Licences verify against a second author key. The Mac build is signed and notarized. One-press updates download, install and restart on macOS, Windows and AppImage.
<!-- gene-studio:release:1.1.50:end -->
<!-- gene-studio:release-notes:end -->
