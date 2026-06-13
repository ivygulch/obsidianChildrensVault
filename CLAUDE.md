# Children's Writing Vault — CLAUDE.md

## Overview
This is an Obsidian vault for planning and organizing children's book projects. Drafting happens in **Scrivener** (accessible via scrivener-mcp server), not in this vault. The vault handles story planning, character development, world-building, illustration notes, research, author platform, and business development.

This vault is for a **separate pen name** from the thriller vault. Keep content, branding, and platform work completely separate between vaults.

## Structure

```
Series/
  [Series or Standalone Name]/
    _Series MOC.md
    Characters/         — Character pages with Want/Need/Growth fields + Dataview queries
    Settings/           — Setting pages with sensory details and illustration notes
    Research/           — Topic research, age-appropriateness notes
    Series Timeline/    — Cross-book continuity (if series)
    Stories/
      [Book Title]/
        _[Book Title] MOC.md
        Story Development.md  — Progressive story development
        Outline.md            — Scene or chapter outline
        Development Log.md    — Version history with change annotations
        Notes.md
        Dummy Layout.md       — Picture book spread-by-spread layout (if applicable)
        Beat Sheet.md         — Chapter book chapter beats (if applicable)
        Scenes/               — Per-scene pages (chapter books)
    Themes/             — Thematic explorations
  Templates/            — Templater templates
Author Platform/
  Newsletter/           — Newsletter hub (configure for this pen name)
  Reader Magnets/       — Free book delivery and back matter
  Marketing.md, Website.md
Writing Related/        — Non-fiction ideas, app concepts, industry research
```

## Conventions

### MOC Files
- MOC (Map of Content) files serve as navigation indexes for each folder
- File names use `_` prefix + ` MOC` suffix (e.g., `_Characters MOC.md`) so they sort to top of folders
- MOC pages are navigation only — content belongs in dedicated pages

### Story Development
- Story Development page uses progressive expansion: one-sentence → one-paragraph → character summaries → synopsis → story structure beats
- Character summaries use **Want / Need / Obstacle / Growth** (adapted from Snowflake for children's lit)
- Development Log preserves earlier versions with change annotations
- For picture books: Dummy Layout tracks text and art direction spread-by-spread
- For chapter books: Beat Sheet tracks chapter-level pacing and subplot threads

### Drafting Workflow
- **Outline scene/spread** → **Draft in Scrivener** → **Read via scrivener-mcp** → **Refactor story development and remaining outline**
- Vault tracks planning and analysis; Scrivener holds the manuscript

### Templates
- Templates use `{{title}}` placeholder (Templater syntax)
- **Story Template** — Format-agnostic story development (works for any children's format)
- **Picture Book Dummy Template** — 32-page spread layout with art direction
- **Chapter Book Beat Sheet Template** — Chapter-level beats with subplot tracking
- **Character Template** — Want/Need/Growth fields, appearance for illustration briefs, voice notes + Dataview query
- **Setting Template** — Sensory details, mood, illustration notes + Dataview query
- **Scene Template** — Goal/Conflict/Outcome + illustration notes
- **Research Template** — Key facts, age-appropriateness notes, sources
- **Theme Template** — Core idea, manifestation, age-appropriate framing
- **Timeline Template** — Story and series timelines

### Linking
- Wikilinks (`[[Note Name]]`) for cross-referencing
- Dataview queries for automatic "Mentioned In" / "Appears In" lists on character and setting pages

### Illustration Notes
- Illustration notes appear throughout templates (Story, Scene, Setting, Dummy Layout)
- These capture text-image interplay, visual storytelling opportunities, and art direction — not the art itself
- Useful for author-illustrator collaboration or self-illustrated projects

## Plugins (install as needed)
- **Dataview** — Querying notes (auto-generated cross-reference lists)
- **Templater** — Template processing
- **Kanban** — Task management
- **Pandoc** — Document export

Leaflet (maps) is intentionally omitted — install only if a project needs it.

## Active Projects

<!-- Add your first project here when you start one. Example:

### Series: [Series Name]
- **[Book Title]** — [Brief description]. Format: Picture Book / Chapter Book / Middle Grade. Status: [concept / development / drafting / revision].
-->

### Author Platform
- Newsletter and reader magnet setup pending — configure independently from thriller pen name

### Drafting Tool
- **Scrivener** — use scrivener-mcp server for manuscript reading and analysis

## Children's-book-specific feedback

Always confirm the target age band before reviewing (picture book 3–7,
early reader 5–8, chapter book 7–10, middle grade 8–12). Feedback
changes substantially by band — don't review blind.

Flag these on the first pass, without being asked:

- **Didacticism / moralizing.** If the lesson is visible to the reader,
  it is too visible. Point to the specific lines where the message
  surfaces instead of landing through story.
- **Adult voice in child POV.** Flag vocabulary, observations, or
  emotional framing that a child of the target age wouldn't actually
  have. Especially flag adult irony and retrospective narration.
- **Protagonist agency.** The child must solve the problem. Flag any
  resolution where an adult (parent, teacher, wise mentor) hands the
  solution over, even partially.
- **Vocabulary / sentence length mismatch.** Call out sentences that
  are too long, too abstract, or lexically off for the target band.
- **Condescension.** Flag anything that talks down to the reader —
  overexplaining a joke, defining a word mid-sentence, telegraphing
  emotions the scene already conveys.
- **Concrete sensory grounding.** Younger readers need things they can
  see, hear, touch. Flag abstract emotional passages that aren't
  anchored in physical detail.
- **Page-turn rhythm (picture books only).** If drafting picture-book
  text, note where natural page breaks should fall and whether each
  spread earns its turn.

