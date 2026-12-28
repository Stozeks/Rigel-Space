
<div align="center">

<img src="../assets/brand/rigel-emblem.png" alt="Rigel Space emblem" width="160" />

# R I G E L &nbsp; R O A D M A P

*From an idea to a complete desktop experience.*

`Active Development` · `Last updated: December 28, 2026`

[Overview](../README.md) · [Development Journey](JOURNEY.md)

</div>

---

## About This Roadmap

I'm building Rigel Space as a long-term, independent software project.

This roadmap reflects what I've already built, what I'm focusing on next, and where I eventually want to take the application.

It's not a fixed release schedule. Priorities may change as I experiment, discover better solutions, and learn more during development.

I'd rather build things properly than commit to artificial deadlines.

---

## Development Overview

| Chapter | Direction | Status |
| :--- | :--- | :--- |
| I | Foundation & Identity | Completed |
| II | Functional Expansion | In progress |
| III | Professional Tooling | Planned |
| IV | Workspace Expansion | Planned |
| V | Public Preview & Distribution | Planned |
| VI | Long-term Evolution | Future |

---

## Chapter I — Foundation & Identity

**Status: Completed**

The first major chapter was focused on turning the original concept into a working desktop application with its own architecture, visual identity, and development environment.

### Platform Foundation

- [x] Product vision and naming
- [x] Rigel brand identity
- [x] Desktop application foundation
- [x] Native Rust backend
- [x] Initial security architecture
- [x] Controlled workspace access
- [x] Modular workspace architecture
- [x] Workspace navigation and lifecycle

### Developer Studio Foundation

- [x] Local Project Explorer
- [x] File and folder navigation
- [x] Workspace-scoped file access
- [x] Monaco Editor integration
- [x] Multi-language syntax highlighting
- [x] Multi-file editor tabs
- [x] Independent editor states
- [x] Undo and redo
- [x] Unsaved changes protection
- [x] Breadcrumb navigation
- [x] Contextual status bar
- [x] Activity Bar
- [x] Focus Mode

### Visual Foundation

- [x] Astral Minimalism design direction
- [x] Rigel Design System
- [x] Dedicated workspace layouts
- [x] Animated Rigel Signature
- [x] Home and Workspace Launcher
- [x] Individual workspace identities
- [x] Animated workspace transitions
- [x] Custom application title bar
- [x] File identity system
- [x] Custom tooltips
- [x] Developer Studio Welcome Canvas
- [x] Visual consistency improvements

I'm happy with how the initial foundation has taken shape. Rigel Space is now a working internal desktop prototype rather than just a concept.

There are still improvements to make, but I can now focus more on what the application actually does.

<div align="center">

<img src="../assets/previews/rigel-home.png" alt="Rigel Space visual foundation" width="100%" />

*December 2026 — The first visual foundation.*

</div>

---

## Chapter II — Functional Expansion

**Status: In progress**

My focus is making Developer Studio more useful by introducing tools that help users understand, navigate, and work with their projects.

### Project Intelligence

- [x] Local, workspace-scoped project analysis
- [x] Programming language detection
- [x] Technology and framework detection
- [x] Project structure analysis
- [x] Project metadata
- [x] Dependency overview
- [x] Project knowledge and insights
- [x] Project overview interface

Project Intelligence works locally and uses bounded, read-only analysis. Its results describe static project evidence, not verified runtime behavior.

### Search & Navigation

- [x] Project-wide file search
- [x] Content search
- [x] Quick file navigation
- [x] Search filters
- [x] Search result previews
- [x] Intelligence Search

### Rigel Command Center

- [x] Central command interface
- [x] Quick access to workspace actions
- [x] Keyboard-driven navigation
- [x] Extensible command registry
- [x] Context-aware recommendations and recent commands
- [x] Integrated project knowledge search

### Advanced Editor & Workspace Experience

- [x] Pinned and reorderable editor tabs
- [x] Editor navigation history
- [x] Recent files and interactive breadcrumbs
- [x] Project Explorer refresh, active-file reveal, and filtering
- [ ] Recent projects
- [ ] Workspace preferences
- [ ] Editor customization
- [ ] Configurable keyboard shortcuts

### Astral Home Evolution

- [x] Astral Genesis
- [x] Interactive workspace portals
- [x] Living Cosmos
- [x] Astral Passage transitions

### Secure File Operations

- [x] Secure Save Engine architecture
- [x] Workspace-scoped write authorization foundation
- [x] Document revision foundation
- [x] File management contracts and preliminary validation
- [x] Initial Secure Save Core and native Ctrl+S workflow (Stage 13.3c)
- [x] Editor integration, Save All and per-document outcomes (Stage 13.4)
- [x] External modification detection and conflict handling for saves
- [x] Save / Don't Save / Cancel for unsaved tabs
- [x] Native file and directory creation (Stage 13.5)
- [ ] Secure rename and move operations (Stage 13.6 — in progress)
- [ ] Rigel Action Dialog and expanded file context menu (in progress)
- [ ] Recoverable deletion and quarantine
- [ ] Recovery Center (Stage 13.7)
- [ ] Broader format compatibility, data integrity and recovery validation

I have verified saving and creation on disk in the internal Windows development build. Saving remains debug-only, non-atomic and subject to text-format restrictions; creation is limited to local NTFS. The regular-file rename backend is under development; document lifecycle integration and native UI acceptance are still pending. Move and recoverable deletion are not yet implemented.

---

## Chapter III — Professional Tooling

**Status: Planned**

Once the core project tools are established, I want to expand Developer Studio into a more capable development environment.

### Git Integration

- [ ] Repository detection
- [ ] Branch overview
- [ ] Working tree status
- [ ] File change indicators
- [ ] Diff viewer
- [ ] Commit history
- [ ] Controlled Git operations

### Integrated Terminal

- [ ] Native terminal foundation
- [ ] Terminal sessions
- [ ] Project-aware working directories
- [ ] Terminal tabs
- [ ] Session lifecycle management
- [ ] Permission-aware execution

### Developer Utilities

- [ ] JSON viewer and formatter
- [ ] Log viewer
- [ ] API development tools
- [ ] Markdown preview
- [ ] Configuration file tools
- [ ] Additional developer utilities

### Editor Improvements

- [ ] Expanded language support
- [ ] Improved code navigation
- [ ] Editor personalization
- [ ] Additional language intelligence
- [ ] More advanced editing capabilities

### Performance & Reliability

- [ ] Large project handling
- [ ] Background processing
- [ ] Resource management
- [ ] Application startup optimization
- [ ] Performance profiling
- [ ] Stability improvements

I want these tools to feel like natural parts of the workspace rather than disconnected utilities added for the sake of having more features.

---

## Chapter IV — Workspace Expansion

**Status: Planned**

Developer Studio is only the first part of Rigel Space.

The long-term idea is to provide several independent environments within the same application, each built around a different way of working.

### Creative Studio

*A space for ideas to take shape.*

- [ ] Creative workspace foundation
- [ ] Reference collections
- [ ] Image and asset previews
- [ ] Color palettes
- [ ] SVG tools
- [ ] Creative resource organization
- [ ] Export workflows

### Productivity

*A calmer way to organize your work.*

- [ ] Productivity workspace foundation
- [ ] Tasks and planning
- [ ] Notes
- [ ] Calendar
- [ ] Document organization
- [ ] Personal workflows

### Rigel Vault

*A personal space for what matters to you.*

- [ ] Personal workspace foundation
- [ ] Local file organization
- [ ] Collections
- [ ] Metadata and previews
- [ ] Local search
- [ ] Archives
- [ ] Backup and recovery tools

The exact capabilities of these workspaces will evolve as I begin developing them.

I don't want every environment to become a variation of Developer Studio. Each should have its own purpose and experience.

---

## Chapter V — Public Preview & Distribution

**Status: Planned**

Before making Rigel Space publicly available, I want to make sure the application is ready to be used outside my own development environment.

### Release Preparation

- [ ] Review application architecture
- [ ] Security hardening
- [ ] Permission and access review
- [ ] Data integrity testing
- [ ] Dependency review
- [ ] Performance testing
- [ ] Windows compatibility testing
- [ ] Application stability testing
- [ ] Accessibility improvements

### Distribution

- [ ] Windows installer
- [ ] Application versioning
- [ ] Update infrastructure
- [ ] Public documentation
- [ ] Getting started guide
- [ ] Bug reporting process
- [ ] Official project website
- [ ] First public preview

The scope of the first public preview is not finalized yet. Some workspaces or tools may remain under development when it becomes available.

There is currently no public application download.

---

## Chapter VI — Long-term Evolution

**Status: Future**

There are several ideas I'd like to explore once the application has a solid foundation and real-world usage.

### Rigel Core

Continued development of shared architecture, platform services, and communication between workspaces.

### Rigel Flow

Local automation and configurable workflows, with explicit user control over permissions and actions.

### Workspace Integration

A more connected experience where different environments can share useful resources without compromising privacy or independence.

### Personalization

More control over layouts, appearance, tools, and individual working environments.

### Platform Evolution

Exploring additional platforms, capabilities, and professional tools as the project matures.

These are long-term directions rather than confirmed features.

---

## Principles I'm Building Around

- **Work First** — The workspace should serve the work, not get in its way.
- **Local-first** — Keep data and processing local wherever possible.
- **Security** — Treat permissions, privacy, and data integrity seriously.
- **Modularity** — Give every component a clear purpose.
- **Performance** — Avoid unnecessary complexity and resource consumption.
- **Craftsmanship** — Care about both how things work and how they feel.

I want Rigel Space to grow into something coherent, useful, and distinctive rather than simply become a collection of features.

---

## Following the Progress

I'll continue updating this roadmap as development moves forward.

Completed milestones, technical decisions, experiments, and major changes will be documented in the [Development Journey](JOURNEY.md).

For an introduction to the project and its current capabilities, see the [main README](../README.md).

---

<div align="center">

### R I G E L

*Your Space. Your Possibilities.*

One step at a time.

An independent project by **[Stozeks](https://github.com/Stozeks)**

© 2026 Rigel Space. All rights reserved.

</div>
