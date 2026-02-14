# Geisha Herald architecture

Welcome! This repository is where architectural decisions for
[Geisha Herald](https://gitlab.com/geisha.app/herald) are proposed, discussed,
and recorded.

## What is Herald?

Herald is a privacy-first podcast and internet radio platform. It brings
together podcast discovery, subscription management, audio playback, live radio
streaming, and listening progress tracking — all grounded in open standards and
end-to-end encryption.

People own their listening history and subscriptions completely. Herald syncs
across devices through multiple backends — the hosted Geisha Herald service,
self-hosted WebDAV servers (Nextcloud, ownCloud, Synology), or Git
repositories — with conflict-free merging and zero-knowledge encryption
throughout.

The name reflects the role: a herald announces and carries messages through
voice. Herald carries podcasts, radio, and audio content to people across every
device and context.

## Ecosystem context

Herald operates within the broader Geisha and Naamio ecosystem:

- **Geisha Courier** is Herald's text content companion. Courier handles feeds,
  bookmarks, and reading; Herald handles podcasts, radio, and audio. They share
  a unified content timeline and sync layer, extending the content platform from
  text to audio without duplicating infrastructure.

- **Naamio Link Space** provides the federation layer — service discovery via
  `.well-known/naamio-link`, cross-instance content sharing, and encrypted sync
  infrastructure that Herald consumes as a client.

- **Geisha suite** encompasses privacy-first lifestyle applications (Barista,
  Chef, Grocer, Courier, Herald, Host, Guide, Aide), all governed by the Omnifi
  Foundation and built on shared Minttu design language.

## What this repository is for

This repository tracks architectural decisions using two complementary
approaches:

- **Decisions** capture internal technical and organisational choices — how
  Herald is built, structured, and maintained.

- **Comments** handle community-facing proposals — changes to public interfaces,
  features, behaviour, and integration patterns that affect how people use
  Herald.

These terms map to well-established practices — decisions are also known as
architecture decision records (ADRs), and comments are also known as requests
for comments (RFCs). We use plainer language to lower the barrier to
contribution.

Both approaches are open to everyone. You don't need to be a maintainer or a
regular contributor to submit a proposal. If you have an idea or see something
that could be improved, you're welcome here.

## How the process works

1. **Create an issue** using one of the issue templates (decision or comment) to
   signal your intent and invite early feedback.
2. **Draft a proposal** using the document templates in `templates/`.
3. **Submit a merge request** with your proposal in `decisions/` or `comments/`.
4. **Discuss** — for decisions, technical leads review over 7–14 days. For
   comments, the community discusses for a minimum of 14 days.
5. **Decision** — once consensus is reached, the proposal is merged and becomes
   part of the project's record.

The full process, including how consensus works, how disagreements are resolved,
and what happens with urgent decisions, is documented in the
[Omnifi Foundation handbook](https://handbook.omnifi.foundation/engineering/architecture/).

## Projects in scope

Proposals in this repository may affect any part of the Herald ecosystem:

**Audio engine**
- HTML5 Audio and Web Audio API integration
- Media Session API for system media controls
- Codec support and adaptive bitrate streaming
- Gapless playback and crossfade
- Audio processing (normalisation, equalisation)
- Wake lock and background playback management

**Podcast discovery and subscription**
- RSS 2.0 with podcast namespace extensions (iTunes, Podcast Index)
- Automatic podcast detection in visited pages
- Feed quality scoring (update frequency, episode completeness)
- Podcast directory integration (Podcast Index API)
- Subscription management with categorisation
- OPML import/export for subscription portability
- Cross-platform feed compatibility

**Playback experience**
- Variable speed playback with pitch preservation
- Chapter marker navigation (ID3, Podlove Simple Chapters)
- Skip silence detection and removal
- Sleep timer with fade-out
- Playback position tracking and resume
- Queue management with drag-and-drop reordering
- Smart playlists based on listening patterns
- Trim silence and boost voice (audio enhancement)

**Live internet radio**
- Icecast and Shoutcast stream support
- HLS and DASH adaptive streaming
- Station discovery and directory browsing
- Stream metadata display (artist, title, album art)
- Recording and time-shift listening
- Favourite station management

**Library and content management**
- Episode library with download management
- Automatic episode cleanup policies
- Storage quota management and priority downloads
- Per-podcast playback settings (speed, skip intro/outro)
- Episode notes and bookmarks
- Listening history and statistics
- Content search across episodes and show notes

**Offline and download management**
- Background download with queue prioritisation
- Wi-Fi-only download policies
- Storage management with configurable limits
- Automatic download of new episodes
- Download progress tracking and retry
- Partial download resume

**Sync and federation**
- Naamio Link Space protocol discovery via `.well-known/naamio-link`
- Listening progress sync across devices (CRDT, Yjs)
- Subscription sync with conflict-free merging
- Zero-knowledge end-to-end encryption (AES-GCM, client-side)
- WebDAV sync backend (RFC 4918)
- Git-based sync backend
- Shared sync layer with Geisha Courier

**Unified content timeline**
- Mixed text and audio content feed (with Courier)
- Cross-content type recommendations
- Unified search across podcasts, radio, and text feeds
- Content handoff between Herald and Courier
- Timeline filtering by content type

**Intelligence and personalisation**
- On-device listening behaviour analysis
- Episode and podcast recommendations (privacy-preserving)
- Smart queue ordering based on listening patterns
- Content freshness and relevance scoring
- Transcript search and topic extraction
- Wasm plugin interface for custom audio processing

**Progressive web application**
- Deno Fresh application with Islands Architecture at `herald.geisha.app`
- Offline playback via Service Workers and Cache API
- Background audio with Media Session API
- Web Share Target API for podcast link capture
- Responsive layout with Minttu and Geisha styling
- View Transitions API for smooth navigation

**Native applications**
- iOS and iPadOS (Swift/SwiftUI, AVFoundation, CoreData + CloudKit)
- Android (Kotlin Multiplatform, ExoPlayer)
- CarPlay and Android Auto integration
- watchOS and Wear OS companion apps
- Seamless handoff between progressive web application and native apps

**Community and social**
- Shared playlists and episode collections
- Collaborative listening queues
- Federated podcast reviews and ratings
- Community-curated station directories
- ActivityPub integration for fediverse content discovery

If your proposal spans multiple areas, note all affected projects in your
proposal so the right people can weigh in.

## Governance

Geisha Herald is governed by the
[Omnifi Foundation](https://omnifi.foundation), a community-driven organisation
that stewards open source projects. The architecture decision process — how
proposals are written, reviewed, and decided — is defined in the
[Omnifi Foundation handbook](https://handbook.omnifi.foundation/engineering/architecture/)
and applies equally to all contributors.

Decisions are made through consensus. Technical leads facilitate the process but
don't dictate outcomes. Every voice carries weight, and dissenting perspectives
are documented and valued. See the
[governance model](https://handbook.omnifi.foundation/engineering/architecture/governance/)
for full details.

## Getting started

New to the project? Here's how to get oriented:

1. **Browse existing proposals** in `decisions/` and `comments/` to see what's
   been decided and how proposals are structured.
2. **Check open merge requests** for proposals currently under discussion.
3. **Read the handbook** for
   [detailed process guidance](https://handbook.omnifi.foundation/engineering/architecture/).
4. **Open an issue** if you have questions — there are no bad questions.

## Repository structure

```
├── README.md              You are here
├── CONTRIBUTING.md        How to submit proposals
├── templates/
│   ├── decision.md        Decision template
│   └── comment.md         Comment template
├── decisions/             Accepted decisions
├── comments/              Accepted comments
└── .gitlab/
    └── issue_templates/
        ├── decision.md    Issue template for proposing a decision
        └── comment.md     Issue template for proposing a comment
```

## Code of conduct

All participation is subject to the
[Omnifi Foundation code of conduct](https://handbook.omnifi.foundation/CODE_OF_CONDUCT/).
We're committed to a welcoming, respectful, and inclusive environment.

## License

CC BY-SA 4.0 — see LICENSE for details.
