
<div align="center">

<img src="assets/brand/rigel-emblem.png" alt="Rigel Space emblem" width="260" />

# R I G E L &nbsp; S P A C E

**One platform. Different worlds. Your workflow.**

*A modular desktop workspace designed around the way you work.*

`Active Development` · `Windows-first` · `Local-first`

[About](#about-rigel-space) · [Previews](#a-first-look-at-rigel-space) · [Workspaces](#workspaces) · [Development](#current-progress) · [Roadmap](docs/ROADMAP.md)

</div>

---

## About Rigel Space

Rigel Space is an independent software project I started in early October 2026.

The idea is to build a desktop application that brings different tools, projects, files, and workflows together without forcing everything into the same interface.

I want each workspace to feel like its own dedicated environment, while still being part of a single application.

Something practical, visually distinctive, and enjoyable to use every day.

Rigel Space is also a long-term project through which I want to explore software architecture, desktop development, interface design, and security.

---

## A First Look at Rigel Space

Here's a first look at what I've been working on.

These screenshots are taken from the December 16 internal development build. Both the interface and functionality will continue to evolve as I introduce new tools and refine the experience.

### Rigel Home

<div align="center">

<img src="assets/previews/rigel-home.png" alt="Rigel Space — Home and Workspace Launcher" width="100%" />

*One platform. Different worlds.*

</div>

The starting point of Rigel Space. A dedicated launcher that brings together different working environments, each with its own purpose and visual identity.

### Inside Developer Studio

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/previews/welcome-canvas.png" alt="Developer Studio Welcome Canvas" width="100%" />
      <br />
      <b>Welcome Canvas</b>
      <br />
      <sub>A quiet starting point for your work.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/previews/workspace-preview.png" alt="Dedicated Workspace" width="100%" />
      <br />
      <b>Dedicated Workspace</b>
      <br />
      <sub>Built around focus and simplicity.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/previews/project-explorer.png" alt="Rigel Project Explorer" width="100%" />
      <br />
      <b>Project Explorer</b>
      <br />
      <sub>Clear structure and distinct file identities.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/previews/developer-studio.png" alt="Developer Studio Code Editor" width="100%" />
      <br />
      <b>Editor Experience</b>
      <br />
      <sub>A dedicated environment for working with code.</sub>
    </td>
  </tr>
</table>

### Focus Mode

<div align="center">

<img src="assets/previews/focus-mode.png" alt="Developer Studio — Focus Mode" width="100%" />

*Less interface. More room to think.*

</div>

Focus Mode removes unnecessary interface elements and gives more space to the editor without losing the current working state.

Some internal project details have been obscured in these previews.

---

## Workspaces

| Workspace | Focus | Status |
| :--- | :--- | :--- |
| **Developer Studio** | Code, local projects, Git, and development tools. | In development |
| **Creative Studio** | Design assets, references, and visual tools. | Planned |
| **Productivity** | Tasks, notes, documents, and organization. | Planned |
| **Rigel Vault** | Personal files, collections, and local storage. | Planned |

I'm currently focusing on Developer Studio before moving on to the other workspaces.

Each environment will have its own tools, interface, and workflow while sharing the same platform foundation.

---

## Developer Studio

*Precision. Focus. Creation.*

Developer Studio is the first workspace I'm building for Rigel Space.

The goal is to create a comfortable development environment with useful project tools, a clean interface, and as much space for actual work as possible.

### What's Already Implemented

- Local Project Explorer
- Workspace-scoped file access
- Monaco-based code editor
- Multi-language syntax highlighting
- File and folder identity system
- Multi-file editor tabs
- Independent editor states
- Undo and redo
- Unsaved changes protection
- Breadcrumb navigation
- Contextual editor status bar
- Resizable and collapsible Explorer
- Modular Activity Bar
- Focus Mode
- Custom application title bar
- Custom interface tooltips
- Welcome Canvas
- Dedicated workspace architecture
- Rigel Design System
- Animated workspace launcher
- Smooth workspace transitions
- Local Project Intelligence and project overview
- Technology, framework, and dependency recognition
- Quick Open, workspace content search, and Intelligence Search
- Adaptive Rigel Command Center
- Pinned and reorderable editor tabs
- Editor navigation history, recent files, and interactive breadcrumbs
- Improved Project Explorer controls
- Astral Genesis, Living Cosmos, interactive workspace portals, and Astral Passage
- Persistent file saving with native confirmation and external-change conflict detection
- Save All with per-document results and protection for unsaved changes
- Native file and folder creation from Project Explorer and Command Center

The application is already running as an internal desktop prototype.

In the internal Windows development build, I can now open, edit, create and save real files within an authorized local project. I have manually verified the complete create–edit–save workflow on disk. These write operations remain limited to the supported debug environment; they are not public release features.

### What I Want to Build Next

- Secure rename, move and recoverable deletion
- Recovery Center and further save-format compatibility
- Integrated terminal
- Git integration
- Workspace customization
- Code and symbol intelligence
- Performance and stability improvements

The order may change as development progresses.

---

## Astral Minimalism

**A visual identity built around precision, restraint, and purpose.**

Astral Minimalism is the visual direction I'm developing for Rigel Space.

I wanted the application to have its own identity rather than look like another generic desktop tool.

Dark graphite surfaces, metallic silver accents, subtle geometry, soft lighting, and carefully designed animations form the basis of its visual style.

The design follows two complementary directions:

| Experience | Direction |
| :--- | :--- |
| **Astral Experience** | Atmospheric, expressive, and identity-driven. |
| **Professional Experience** | Functional, focused, compact, and distraction-free. |

The Home experience is more atmospheric and expressive, while the actual workspaces are designed to remain practical and focused.

I want Rigel Space to feel distinctive without making its interface unnecessarily complicated.

I'm still refining this design language as the project grows.

---

## The Rigel Ecosystem

I'm gradually building Rigel Space around several related concepts:

### Rigel Core

The shared architectural foundation and services behind the application.

### Rigel Studio

Editors, tools, and dedicated professional and creative workspaces.

### Rigel Vault

Personal files, collections, archives, and local data management.

### Rigel Flow

Future workflows, local automation, and productivity capabilities.

These concepts are part of the long-term direction of the project. They will evolve progressively as the application grows.

---

## Development Principles

There are a few things I want to keep at the heart of Rigel Space:

- **Work First** — Give users space to focus on what they're doing.
- **Local-first** — Keep data and processing local wherever possible.
- **Security** — Consider permissions and data integrity from the beginning.
- **Modularity** — Build independent components that can evolve over time.
- **Craftsmanship** — Pay attention to both engineering and design.
- **Performance** — Keep the application responsive and avoid unnecessary complexity.
- **Thoughtful Evolution** — Improve through testing, experience, and measured iteration.

I'd rather take the time to build a solid foundation than rush into adding features that aren't ready.

---

## Built With

| Technology | Purpose |
| :--- | :--- |
| **Tauri** | Desktop application framework |
| **Rust** | Native backend and system-level functionality |
| **React** | Application interface |
| **TypeScript** | Application logic and workspace architecture |
| **Monaco Editor** | Code editing experience |
| **CSS & SVG** | Custom interface and visual identity |
| **Vite** | Frontend development and build tooling |

Windows is currently my primary development platform.

---

## Current Progress

**December 2026 — Functional Expansion**

Following the completion of the visual foundation, I shifted my attention toward making Developer Studio a more capable development environment.

The latest development milestones introduce local Project Intelligence, project-wide search, an adaptive Rigel Command Center, improved editor navigation, and a new generation of the Astral Home experience.

**December 28, 2026 — Native file operations milestone.**

I have completed the initial Secure Save Engine workflow and native file and folder creation. Ctrl+S writes to disk; Save All uses one native confirmation and reports individual document outcomes. I also tested authorization denial, external modification conflicts, and Save / Don't Save / Cancel when closing unsaved tabs.

The next stage is secure file management. A reusable movable Action Dialog and the backend for same-directory regular-file rename are under development; rename is not yet exposed in the editor. Move, recoverable deletion and the Recovery Center remain unfinished.

Rigel Space remains an internal Windows desktop prototype. The current write workflow is debug-only, supports a limited set of text formats and line endings, and does not provide atomic writes. File creation is restricted to local NTFS. There is no public application download.

| Milestone | Status |
| :--- | :--- |
| Product Concept & Branding | Completed |
| Core Architecture | Implemented |
| Security Foundation | Implemented |
| Project Explorer | Implemented |
| Editor Foundation | Implemented |
| Multi-file Editor Experience | Implemented |
| Dedicated Workspace Architecture | Implemented |
| Home & Workspace Launcher | Implemented |
| Astral Visual Identity | Implemented |
| Rigel Design System | Implemented |
| Professional Workspace Experience | Implemented |
| Project Intelligence | Implemented |
| Search & Navigation | Implemented |
| Rigel Command Center | Implemented |
| Advanced Editor Foundation | Implemented |
| Secure Save Engine (initial workflow) | Implemented · native workflow tested |
| File & folder creation | Implemented · native workflow tested |
| Secure rename, move & delete | In progress |
| Recovery Center | Planned |
| Terminal Engine | Planned |
| Git Integration | Planned |
| Settings & Personalization | Planned |
| Performance & Stability | Planned |
| Creative Studio | Planned |
| Productivity | Planned |
| Rigel Vault | Planned |
| Internal Alpha | Planned |
| Public Alpha | Planned |

There is still a lot of work ahead, but the project is beginning to take shape.

---

## Follow the Development

I'm using this repository to document the development of Rigel Space, share progress, publish selected previews, and keep track of the project's evolution.

- [Development Journey](docs/JOURNEY.md)
- [Public Roadmap](docs/ROADMAP.md)
- [Project website](https://vision.rigelspace.app)

The application source code is currently maintained in a separate private development repository.

This repository contains public documentation, development updates, branding materials, and selected product previews.

**There is no public application download yet.**

---

## A Personal Note

Rigel Space is more than just another project for me.

It's an opportunity to build something of my own, explore new technologies, improve as a developer, and turn a long-term idea into a real piece of software.

I'm taking this project one step at a time, learning along the way and trying to make each part a little better than the last.

Thanks for taking an interest in what I'm building.

— Stozeks

---

<div align="center">

### R I G E L

*Your Space. Your Possibilities.*

**Designed with purpose. Built with precision.**

An independent project by **[Stozeks](https://github.com/Stozeks)**

© 2026 Rigel Space. All rights reserved.

</div>
