# Universal Player

<p align="center">
  <img src="https://img.shields.io/badge/npm-1.0.0-blue?logo=npm&logoColor=white" alt="npm package 1.0.0">
  <img src="https://img.shields.io/badge/status-experience%20release-orange" alt="Experience release">
  <img src="https://img.shields.io/badge/npm%20registry-published-blue" alt="Published on npm">
  <img src="https://img.shields.io/badge/TypeScript-declarations-blue?logo=typescript&logoColor=white" alt="TypeScript declarations included">
  <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="license">
  <img src="https://img.shields.io/github/issues/malikrajat/universal-player" alt="Open issues">
  <img src="https://img.shields.io/github/stars/malikrajat/universal-player" alt="GitHub stars">
  <img src="https://img.shields.io/github/issues-pr/malikrajat/universal-player" alt="Open pull requests">
  <img src="https://img.shields.io/github/contributors/malikrajat/universal-player?color=blue" alt="Contributors">
  <img src="https://img.shields.io/github/commit-activity/m/malikrajat/universal-player" alt="Commit activity">
  <img src="https://img.shields.io/github/last-commit/malikrajat/universal-player" alt="Last commit">
  <img src="https://img.shields.io/badge/engines-8-blue" alt="Eight engine providers">
  <img src="https://img.shields.io/badge/formats-23-blue" alt="23 media formats">
  <img src="https://img.shields.io/badge/Dependencies-none-success" alt="Zero runtime dependencies">
  <img src="https://img.shields.io/badge/Side%20Effects-allowlist-success" alt="Side-effect allowlist">
  <img src="https://img.shields.io/badge/tree--shaking-supported-success" alt="Tree-shakable">
  <img src="https://img.shields.io/badge/formats-ESM%20only-blue" alt="ESM only">
  <img src="https://img.shields.io/badge/DOM-Shadow%20%7C%20Light-blue" alt="Shadow DOM and light DOM">
  <img src="https://img.shields.io/badge/TypeScript-strict%20%2B%20exactOptionalPropertyTypes-success" alt="Strict TypeScript">
  <img src="https://img.shields.io/badge/Frameworks-React%20%7C%20Vue%20%7C%20Angular%20%7C%20Svelte-blue" alt="Framework adapters">
  <img src="https://img.shields.io/badge/Engines-native%20%7C%20HLS%20%7C%20DASH%20%7C%20image%20%7C%20embed-blue" alt="Engine coverage">
  <img src="https://img.shields.io/badge/WCAG-2.2%20AA%20target-success" alt="WCAG 2.2 AA target">
  <img src="https://img.shields.io/badge/A11y-keyboard%20%2B%20ARIA-success" alt="Keyboard and ARIA support">
  <img src="https://img.shields.io/badge/browsers-Chrome%20%7C%20Edge%20%7C%20Firefox%20%7C%20Safari-blue" alt="Supported browsers">
  <img src="https://img.shields.io/badge/SSR-browser--only-orange" alt="Browser-only runtime">
  <img src="https://img.shields.io/badge/Errors-9%20stable%20codes-blue" alt="Nine stable error codes">
  <img src="https://img.shields.io/badge/Tests-Vitest%20%2B%20Playwright-success" alt="Tests">
  <img src="https://img.shields.io/badge/Coverage-gated-blue" alt="Coverage gated">
  <img src="https://img.shields.io/badge/API-documented-blue" alt="API documented">
  <img src="https://img.shields.io/badge/Examples-available-success" alt="Examples available">
  <img src="https://img.shields.io/badge/Maintained-yes-success" alt="Maintained">
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs welcome">
  <img src="https://img.shields.io/badge/CI-GitHub%20Actions-blue?logo=githubactions&logoColor=white" alt="CI on GitHub Actions">
</p>

<div align="center">
  <h3>
    <a href="https://www.npmjs.com/package/@codewithrajat/universal-player">View on npm</a>
    •
    <a href="https://github.com/malikrajat/universal-player">Source Code</a>
    •
    <a href="./examples/README.md">Run Examples</a>
    •
    <a href="./docs/README.md">Documentation</a>
  </h3>
</div>

<div align="center">
  <p>
    <strong>Zero Dependencies</strong> ·
    <strong>Framework Agnostic</strong> ·
    <strong>8 Engine Providers</strong> ·
    <strong>Type-Safe</strong> ·
    <strong>Browser-First</strong>
  </p>
</div>

## See It In Action

<div align="center">

  <img src="./examples/vanilla/public/poster.svg" alt="Universal Player's example poster: a dark navy-to-sky-blue gradient playback surface with the title Universal Player and a play prompt" width="1000" />

  <p>
    <sub>The poster surface shipped with the vanilla example. The full UI adds the YouTube-style control bar, settings sheet, chapter markers, hover previews and in-player surveys on top of it.</sub>
  </p>

</div>




## Table of Contents

- [See It In Action](#see-it-in-action)
- [Live Demo & Playground](#live-demo--playground)
- [Quick Start](#quick-start)
- [Features](#features)
- [Quick Start Guide](#quick-start-guide)
- [Code Examples](#code-examples)
- [Documentation](./docs/README.md)
- [Installation](./docs/getting-started/installation.md)
- [Usage](./docs/usage.md)
- [API Reference](./docs/api-reference.md)
- [Configuration](./docs/configuration.md)
- [Core Concepts](./docs/core-concepts.md)
- [Architecture](./docs/architecture.md)
- [Scope & Protocols](./docs/reference/formats-matrix.md)
- [Measurement Model](./docs/concepts/performance-model.md)
- [Plugins](./docs/extending.md)
- [Reporting](./docs/analytics.md)
- [Performance Optimization](#performance-optimization)
- [Testing Examples](#testing-examples)
- [Migration & Versioning](./docs/migration.md)
- [FAQ](#faq)
- [Troubleshooting](./docs/troubleshooting.md)
- [Best Practices](#best-practices)
- [Publishing](./docs/maintainers/release.md)
- [Project Structure](./docs/project-structure.md)
- [Changelog](./CHANGELOG.md)
- [License](./LICENSE)
- [Examples](./examples/README.md)
- [Support](./SUPPORT.md)
- [Other Libraries](#other-libraries)
- [Author](#author)



## Live Demo & Playground

<table align="center">
  <tr>
    <td align="center" width="50%">
      <a href="https://stackblitz.com/edit/vitejs-vite-ynzqzzjk" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/StackBlitz_Playground-1389FD?style=for-the-badge&logo=stackblitz&logoColor=white" alt="StackBlitz Playground"/></a><br/><br/>
      <sub><b>StackBlitz Playground</b></sub><br/>
      <sub>Run and edit the live player in your browser</sub>
    </td>
    <td align="center" width="50%">
      <a href="./docs/README.md" target="_blank"><img src="https://img.shields.io/badge/Documentation_Index-1976D2?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Documentation Index"/></a><br/><br/>
      <sub><b>Documentation Index</b></sub><br/>
      <sub>Guides, API reference and internals</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="./examples/README.md" target="_blank"><img src="https://img.shields.io/badge/Code_Examples-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code Examples"/></a><br/><br/>
      <sub><b>Complete Examples</b></sub><br/>
      <sub>23 formats, 16 recipes and 13 use cases</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://www.npmjs.com/package/@codewithrajat/universal-player" target="_blank"><img src="https://img.shields.io/badge/npm_Package-CB3837?style=for-the-badge&logo=npm&logoColor=white" alt="npm Package"/></a><br/><br/>
      <sub><b>npm Registry</b></sub><br/>
      <sub>Package page — published as v1.0.0</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/malikrajat/universal-player" target="_blank"><img src="https://img.shields.io/badge/GitHub_Repo-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository"/></a><br/><br/>
      <sub><b>Source Code</b></sub><br/>
      <sub>Star, fork, and contribute</sub>
    </td>
    <td align="center" width="50%">
      <a href="./docs/decisions.md" target="_blank"><img src="https://img.shields.io/badge/Architecture_%26_Decisions-375A7F?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Architecture and Decisions"/></a><br/><br/>
      <sub><b>Architecture &amp; Decisions</b></sub><br/>
      <sub>How it works, and why it is shaped that way</sub>
    </td>
  </tr>
</table>



## Quick Start


`@codewithrajat/universal-player` is a framework-agnostic media player for JavaScript and TypeScript that plays **video, audio, still images and third-party embeds** through one API. It ships a headless TypeScript core, one `<universal-player>` custom element with the full built-in UI, and adapters for React, Vue, Angular, Svelte 4 and Svelte 5. A source is resolved into one of eight internal engines — native, image, chunked, HLS, DASH, YouTube, Vimeo and generic embed — with optional `hls.js`/`dashjs` peers loaded only when needed.

The package is ESM-only, browser-first, dependency-free at the core and validated with strict TypeScript, publint, attw, a tarball allowlist and a browser-import scan.

> **Published on npm:** `@codewithrajat/universal-player@1.0.0` is available from the public npm registry. Install it with `npm install @codewithrajat/universal-player` and import from the package subpaths shown below. Verify with `npm view @codewithrajat/universal-player version`.

> **Status: experience release.** Native playback, images, HLS, DASH, YouTube/Vimeo time sync, adaptive controls, chapters, playlists, thumbnails, caption menus, in-player surveys and a YouTube-style control surface are implemented. Ads, Chromecast SDK and 360/VR remain contract-only. See [docs/features.md](./docs/features.md).

### Installation

```bash
npm install @codewithrajat/universal-player
```

### Basic Usage

```html
<script type="module">
  import "@codewithrajat/universal-player";
</script>

<universal-player
  src="/media/clip.mp4"
  poster="/media/poster.jpg"
  controls="custom"
  theme="dark"
  locale="en"
></universal-player>
```

The element registers the built-in UI and exposes the live core instance as `element.player`. Because Shadow DOM is the default, the component ships its own styles — `styles.css` is only required when you opt into `shadow="light"`.

---

## Features

- **Universal source resolution**: One source pipeline resolves URLs, `Blob`/`File`, `MediaStream`, `data:` URLs, arrays and chunk streams into eight internal engine providers — no plugin registry, no engine guessing in application code
- **Native video and audio**: MP4, WebM, MOV, MP3, M4A, WAV, FLAC, Ogg and raw AAC through the browser's own media stack, with per-kind capability detection
- **Image engine**: JPEG, PNG, WebP, AVIF, GIF and SVG with zoom, rotate, download, gallery slideshow and poster support
- **HLS and DASH**: `.m3u8` through lazy `hls.js` (or native HLS in Safari) and `.mpd` through lazy `dashjs`, with quality levels exposed to the settings menu
- **YouTube and Vimeo time sync**: Commands plus `currentTime`, `duration`, buffered progress and play/pause/ended state mirrored over `postMessage`
- **Generic iframe embeds**: Render any embed URL without pretending a command bridge exists
- **Stored and chunked media**: Object URLs are owned and revoked; chunked video/audio streams through `MediaSource` when supported and falls back to Blob buffering
- **One headless core, three event styles**: DOM `addEventListener`, typed `on`/`once` subscriptions and RxJS-compatible observables from one event bus
- **Immutable state**: `player.state` is a frozen snapshot covering status, source, timing, volume, rate, quality, tracks, chapters, playlist, survey, live, fullscreen, PiP and the last error
- **Full UI in one custom element**: `<universal-player>` renders the control bar, settings sheet, chapter menu, playlist menu, share sheet, survey overlay, error overlay and stats panel
- **Adaptive controls**: The UI reads `state.kind` and `state.capabilities` and only renders controls that make sense for video, audio, images or embeds
- **Configurable control surface**: Allow-list, hide or reorder controls; configure settings sections, speed rates, timestamp behaviour, downloads, share/embed, gestures and layout flags
- **Quality and speed**: HLS/DASH level lists, `−`/`+` quality steps, Auto, and playback rates from `0.25×` to `4×`
- **Captions**: External WebVTT tracks, CC quick toggle, language menu, caption sizing, persistence per source and headless track APIs
- **Chapters and thumbnails**: Timeline markers, chapter list, active chapter label, next/previous chapter seek, seek-bar hover previews, poster and playlist/chapter artwork
- **Playlists**: Auto-advance, auto-advance delay, loop, next/previous, completion gating and image galleries
- **In-player surveys**: Feedback, review, NPS and quiz forms with radio, checkbox, select, text, textarea, rating and scale questions, validation, auto-submit, instant feedback, retakes and five copy-paste presets
- **Resume, live and stats**: Storage-backed resume, live state and seekable helpers, live label, and a Stats for Nerds panel for resolution, frames, buffer, quality, tracks and network
- **Theming and i18n**: CSS custom properties, `::part()` styling, light/dark/system themes, `accent-color`, locale registration, per-instance string overrides and RTL layout
- **Keyboard and accessibility**: Full YouTube-style shortcut set with a help overlay, native controls, visible focus, ARIA state, reduced-motion and forced-colors support — WCAG 2.2 AA-oriented markup
- **Share and embed**: Native share, copy link, social targets and a ready-to-paste iframe or player snippet with poster preview
- **Analytics hooks**: Six vendor-neutral event types (`loadedmetadata`, `play`, `pause`, `seeked`, `ended`, `error`) through a single safe sink
- **Framework adapters**: React hook and component, Vue 2.7/3 component and composable, Angular decorator-free controller, Svelte 4 and Svelte 5 components, plus `mountUniversalPlayer()` for vanilla apps
- **Zero runtime dependencies**: `dependencies` is empty; `hls.js`, `dashjs`, `rxjs` and framework packages are optional peers
- **Tiny and tree-shakable**: Unbundled ESM, static entry points and a `sideEffects` allowlist limited to CSS and the two registering entries
- **Strict TypeScript**: `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes` and `verbatimModuleSyntax`, with bundled `.d.ts` per entry and nine stable error codes
- **Validated packaging**: publint, attw with the ESM-only profile, tarball allowlist, Node-builtin import scan, CycloneDX SBOM and Changesets-based releases
- **Deterministic tests**: Vitest with jsdom for unit behaviour, Vitest browser mode with Playwright for APIs jsdom cannot model, and coverage gates on the core and key features

---

## Quick Start Guide

### 1. Installation

Choose your preferred package manager:

```bash
npm install @codewithrajat/universal-player
# or
pnpm add @codewithrajat/universal-player
# or
yarn add @codewithrajat/universal-player
# or
bun add @codewithrajat/universal-player
```

Optional peers, installed only when you need them:

```bash
pnpm add hls.js            # HLS streams
pnpm add dashjs            # MPEG-DASH streams
pnpm add rxjs              # optional RxJS interop via toRxjsObservable()
pnpm add react             # React adapter
pnpm add vue               # Vue 2.7 / Vue 3 adapter
pnpm add @angular/core     # Angular adapter
pnpm add svelte            # Svelte 4 / Svelte 5 adapter
```

### 2. Basic Integration

#### Option A: Full UI custom element (Recommended)

```html
<script type="module">
  import "@codewithrajat/universal-player";
</script>

<universal-player
  src="/media/clip.mp4"
  poster="/media/poster.jpg"
  controls="custom"
  theme="dark"
  locale="en"
  label="Product tour"
></universal-player>
```

The element registers the built-in UI immediately. Read or drive playback through the live instance:

```ts
const element = document.querySelector("universal-player");
const player = element.player;

player.on("timeupdate", ({ currentTime, duration }) => {
  console.log(currentTime, duration);
});
```

#### Option B: Headless core (your own controls)

`createPlayer()` mounts the media surface and exposes state, methods and events. It never renders the built-in control bar.

```ts
import { createPlayer } from "@codewithrajat/universal-player/core";

const player = createPlayer({
  container: document.querySelector("#app")!,
  source: "/media/clip.mp4",
  controls: "native", // or "custom" when you render your own chrome
  poster: "/media/poster.jpg"
});

player.on("statechange", (state) => {
  console.log(state.status, state.currentTime);
});

await player.play();
```

| Entry point          | Use it for                                             | Renders built-in chrome? |
| -------------------- | ------------------------------------------------------ | ------------------------ |
| `<universal-player>` | Complete UI on any page or inside any framework        | Yes                      |
| `createPlayer()`     | Headless playback with your own controls               | No                       |
| Framework adapters   | Headless playback inside React, Vue, Angular or Svelte | No                       |

**Only `<universal-player>` renders the built-in UI.** The framework adapters and `mountUniversalPlayer()` mount the core, not the element. Use `controls: "native"` for browser controls, mount the custom element for the full UI, or build your own chrome from `player.state` and methods.

### 3. Common Use Cases

#### Building a Course Player with a Gated Playlist

```ts
import { createPlayer } from "@codewithrajat/universal-player/core";

const player = createPlayer({
  container: document.querySelector("#course")!,
  source: lessons[0].source,
  playlist: {
    items: lessons,
    requireCompletion: true,
    allowPrevious: false,
    autoAdvance: true,
    autoAdvanceDelay: 3
  }
});

await player.play();
```

Gating is enforced in the core, not only in the UI. `next()` throws `invalid-state` before the current item ends, and the same rule applies to keyboard and programmatic calls.

#### Using the React Adapter

```tsx
import { UniversalPlayer } from "@codewithrajat/universal-player/react";

export function Lesson() {
  return (
    <UniversalPlayer
      source="/media/lesson.mp4"
      poster="/media/poster.jpg"
      controls="native"
      onEvent={(event) => console.log(event.type)}
    />
  );
}
```

The [`/react`](./examples/react/README.md), [`/vue`](./examples/vue/README.md), [`/angular`](./examples/angular/README.md), [`/svelte4`](./examples/svelte/README.md) and [`/svelte5`](./examples/svelte/README.md) entries are headless. Use the custom element when you want the built-in UI inside a framework, or use the adapter and render your own controls.

#### Playing a User-Selected File or an API Stream

```ts
// A user-selected File or Blob — the player owns and revokes the object URL.
await player.load(file);

// A chunked API response — MediaSource when supported, Blob fallback.
await player.load({
  kind: "video",
  type: "video/mp4",
  chunks: async function* () {
    const response = await fetch("/api/video");
    const reader = response.body!.getReader();

    while (true) {
      const { done, value } = await reader.read();
      if (done) return;
      yield value;
    }
  }
});
```

### 4. Advanced Configuration

```ts
import { createPlayer, endOfVideoFeedback } from "@codewithrajat/universal-player";
import { registerLocale } from "@codewithrajat/universal-player/ui";

registerLocale("hi", { play: "चलाएँ", pause: "रोकें" });

const player = createPlayer({
  container: document.querySelector("#app")!,

  // Source and identity
  source: "/media/clip.mp4",
  poster: "/media/poster.jpg",
  label: "Product tour",

  // Presentation (consumed by <universal-player>)
  controls: "custom",
  theme: "system",
  locale: "hi",
  strings: { play: "Start" },

  // Playback
  autoplay: false,
  muted: false,
  loop: false,
  preload: "metadata",
  crossOrigin: "anonymous",
  playsInline: true,
  volume: 1,
  playbackRate: 1,
  startTime: 0,
  live: false,

  // Tracks and metadata
  captions: {
    enabled: true,
    defaultTrack: "en",
    tracks: [{ src: "/media/en.vtt", label: "English", language: "en", default: true }],
    style: { fontSize: "120%", color: "#fff", background: "rgba(0,0,0,.7)" },
    persist: true
  },
  chapters: [
    { id: "intro", title: "Introduction", startTime: 0 },
    { id: "demo", title: "Demo", startTime: 90 }
  ],
  thumbnails: {
    cues: [{ startTime: 0, endTime: 10, url: "/media/thumb-0.jpg" }]
  },

  // Feature bags
  playlist: {
    items: [
      { source: "/media/one.mp4", title: "One" },
      { source: "/media/two.mp4", title: "Two" }
    ],
    autoAdvance: true,
    autoAdvanceDelay: 3,
    requireCompletion: false
  },
  survey: endOfVideoFeedback({
    title: "Was this lesson useful?",
    onSubmit: (result) => saveFeedback(result.answers)
  }),
  image: { zoom: true, rotate: true, download: false, slideDuration: 5 },
  resume: { enabled: true, minDuration: 30 },
  analytics: {
    enabled: true,
    onEvent: (event) => queue.push(event)
  },

  // UI surface (only <universal-player> applies these)
  ui: {
    controls: ["play", "seek", "time", "volume", "captions", "settings", "fullscreen"],
    order: ["play", "volume", "time", "captions", "settings", "fullscreen"],
    settings: {
      speed: true,
      quality: true,
      captions: true,
      captionStyle: true,
      audio: true,
      loop: true,
      autoplay: true,
      autoplayNext: true,
      sleepTimer: true,
      stats: true,
      shortcuts: true
    },
    speed: { enabled: true, rates: [0.5, 0.75, 1, 1.25, 1.5, 2], keyboard: true },
    time: { mode: "elapsed", toggle: true, showTotal: true },
    download: false,
    gestures: { enabled: true, swipeSeek: true, swipeFullscreen: true, swipeUp: false },
    theme: {
      colors: { accent: "#22c55e" },
      radius: "0.9rem",
      menuBackground: "rgba(24, 24, 24, 0.82)",
      menuBlur: "16px",
      variables: { "--up-control-size": "2.75rem" }
    },
    showTitle: true,
    showChapterLabel: true,
    showTime: true,
    showBuffered: true,
    showPreview: true,
    showBigPlay: true,
    autoHideControls: true,
    idleDelay: 2500
  },

  // Callbacks
  onStateChange: (state) => console.log(state.status),
  onEvent: (event) => console.log(event.type)
});
```

`theme`, `ui`, `locale`, `strings`, `keyboard`, `clickToPlay`, `doubleClickFullscreen`, `autoHideControls`, `seekStep` and `volumeStep` are UI options. They are accepted by `PlayerOptions` but are inert in a headless `createPlayer()` surface; mount `<universal-player>` to see them applied.

### 5. Programmatic Control

```ts
import { createPlayer } from "@codewithrajat/universal-player/core";

const player = createPlayer({
  container: document.querySelector("#app")!,
  source: "/media/clip.mp4"
});

await player.load("/media/clip.mp4");
await player.play();
player.pause();
player.seek(30);
player.setVolume(0.8);
player.setMuted(true);
player.setPlaybackRate(1.5);
player.setQuality("720p"); // null = automatic
player.setTextTrack("en"); // null = captions off
player.setAudioTrack("commentary");
player.seekToChapter("demo");
await player.next();
await player.openSurvey();
await player.requestFullscreen();
await player.requestPictureInPicture();

player.destroy(); // terminal: releases the engine, timers and object URLs
```

Every failure is a plain `Error` with a stable `code`. Branch on the code, never on the message:

```ts
import { isPlayerError } from "@codewithrajat/universal-player/core";

try {
  await player.play();
} catch (error) {
  if (isPlayerError(error)) {
    console.log(error.code); // "invalid-state", "media-error", ...
  }
}
```

### 6. UI, Captions & Surveys

The built-in UI is a full control surface, not a thin wrapper around native controls. It includes a YouTube-style bar, translucent settings submenus, chapter markers, buffered rail, hover previews, playlist menu, share/embed sheet, sleep timer, stats for nerds, shortcut help, error overlay with retry and an in-player survey dialog.

```ts
const player = createPlayer({
  container: document.querySelector("#app")!,
  source: {
    kind: "video",
    src: "/media/lecture.mp4",
    captions: [
      { src: "/media/en.vtt", label: "English", language: "en", default: true },
      { src: "/media/hi.vtt", label: "हिन्दी", language: "hi" }
    ]
  },
  captions: {
    enabled: true,
    defaultTrack: "en",
    style: { fontSize: "120%", color: "#fff", background: "rgba(0,0,0,.7)" }
  },
  survey: {
    id: "post-watch",
    kind: "feedback",
    title: "How was the video?",
    trigger: "ended",
    once: true,
    allowSkip: true,
    questions: [
      {
        id: "rating",
        type: "rating",
        label: "Rate this video",
        max: 5
      },
      {
        id: "comment",
        type: "textarea",
        label: "Anything else?",
        maxLength: 500
      }
    ],
    onSubmit: async (result) => {
      await fetch("/api/feedback", {
        method: "POST",
        headers: { "content-type": "application/json" },
        body: JSON.stringify(result.answers)
      });
    }
  }
});

player.toggleCaptions();
player.setTextTrack("hi");
player.setCaptionStyle({ fontSize: "140%" });
```

Survey state and events are available headlessly:

```ts
player.on("surveyopen", ({ survey }) => {});
player.on("surveysubmit", ({ survey, answers, result }) => {});
player.on("surveyskip", ({ survey }) => {});
player.on("surveyclose", ({ survey, reason }) => {});

console.log(player.state.survey, player.state.surveyOpen);
```

The package ships five copy-paste presets: `endOfVideoFeedback`, `netPromoterScore`, `contentFeedback`, `blockingReview` and `quizFeedback`. The presets are plain `SurveyConfig` objects, so they also work from source metadata, `player.setSurvey()` or the `survey` JSON attribute.

---

## Code Examples

Explore the recipes in [`examples/`](./examples/README.md). Every page is copy-paste ready:

| Example                                                     | Description                                                              | File                                                                               |
| ----------------------------------------------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------- |
| **Basic Usage**                                             | The smallest full-UI mount and the smallest headless core setup          | [`examples/vanilla/basic-usage.md`](./examples/vanilla/basic-usage.md)             |
| **Advanced Usage**                                          | Methods, events, sources and immutable state                             | [`examples/vanilla/advanced-usage.md`](./examples/vanilla/advanced-usage.md)       |
| **Customization**                                           | Labels, theme, control allow-lists and menu sections                     | [`examples/vanilla/customization.md`](./examples/vanilla/customization.md)         |
| **Edge Cases**                                              | Host sizing, autoplay policy, CORS, iOS and multiple players             | [`examples/vanilla/edge-cases.md`](./examples/vanilla/edge-cases.md)               |
| **Failure Cases**                                           | Stable error codes, causes and recovery paths                            | [`examples/vanilla/failure-cases.md`](./examples/vanilla/failure-cases.md)         |
| **React / Next.js**                                         | Component, hook and StrictMode-safe lifecycle                            | [`examples/react/README.md`](./examples/react/README.md)                           |
| **Vue / Nuxt**                                              | Component, composable and Vue 2.7/3 support                              | [`examples/vue/README.md`](./examples/vue/README.md)                               |
| **Angular**                                                 | Decorator-free controller and consumer-owned standalone host             | [`examples/angular/README.md`](./examples/angular/README.md)                       |
| **Svelte / SvelteKit**                                      | Separate Svelte 4 and Svelte 5 entries                                   | [`examples/svelte/README.md`](./examples/svelte/README.md)                         |
| **16 Recipes**                                              | Upload, source swap, custom chrome, captions, surveys, HLS/DASH, testing | [`examples/recipes/README.md`](./examples/recipes/README.md)                       |
| **13 Use Cases**                                            | Training, reviews, live events, DAMs, archives and portals               | [`examples/use-cases/README.md`](./examples/use-cases/README.md)                   |
| **Format Matrix**                                           | 23 media formats and their engine/status contract                        | [`examples/format-matrix.md`](./examples/format-matrix.md)                         |
| **API Cheatsheet**                                          | The calls you will actually use                                          | [`examples/api-cheatsheet.md`](./examples/api-cheatsheet.md)                       |
| **Error Codes**                                             | Branch on codes instead of strings                                       | [`examples/errors.md`](./examples/errors.md)                                       |
| **Learning Paths**                                          | Pick a route by role and goal                                            | [`examples/learning-paths.md`](./examples/learning-paths.md)                       |
| **Example Book**                                            | The complete Markdown lab book                                           | [`examples/README.md`](./examples/README.md)                                       |

[View All Examples](./examples/README.md)

---

## 📖 Documentation

| Documentation                                                  | Description                                                     |
| -------------------------------------------------------------- | --------------------------------------------------------------- |
| **[Getting Started](./docs/getting-started/introduction.md)**  | Mental model, installation, first mount                         |
| **[Configuration](./docs/configuration.md)**                   | Every `PlayerOptions` setting and precedence rule               |
| **[Options Cheatsheet](./docs/options-cheatsheet.md)**         | The complete options object in one block                        |
| **[Architecture](./docs/architecture.md)**                     | Layers, data flow, engine selection and packaging               |
| **[Scope & Protocols](./docs/reference/formats-matrix.md)**    | Formats, HLS/DASH protocols, capabilities and verification      |
| **[API Reference](./docs/api-reference.md)**                   | Every export, signature, state field and event                  |
| **[Core Concepts](./docs/core-concepts.md)**                   | Lifecycle, events, state, rendering and performance model       |
| **[Frameworks](./docs/frameworks.md)**                         | React, Vue, Angular, Svelte 4 and Svelte 5 recipes              |
| **[Theming](./docs/theming.md)**                               | Tokens, parts, themes, dark mode and responsive styling         |
| **[Surveys](./docs/surveys.md)**                               | Feedback, review, NPS and quiz flows                            |
| **[Migration](./docs/migration.md)**                           | Move from a native `<video>` or another player                  |
| **[Troubleshooting](./docs/troubleshooting.md)**               | Common failures and their causes                                |

---

## Installation & Setup

For detailed installation instructions, see the
[Getting Started guide](./docs/getting-started/installation.md).

The package has no runtime dependencies and ships ESM only. It does not require a
bundler, but the browser must be able to resolve the package export map:

```html
<script type="module">
  import "@codewithrajat/universal-player";
</script>

<universal-player
  src="/media/clip.mp4"
  poster="/media/poster.jpg"
  controls="custom"
  theme="dark"
></universal-player>
```

Without a bundler, point the bare specifier at the built ESM files with an import
map or a CDN that serves the package. Shadow DOM is the default and ships its own
styles; add `shadow="light"` and import `@codewithrajat/universal-player/styles.css`
only when you need light-DOM integration.

---

## Usage

For comprehensive usage examples and the full API, see the
[Usage guide](./docs/usage.md) and the
[API reference](./docs/api-reference.md).

---

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) for release history and updates.

---

### Latest Release

Check the [releases page](https://github.com/malikrajat/universal-player/releases) for the most
recent version and changes.

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

**TL;DR:** You can use this library freely in commercial and personal projects.

### MIT License Summary

**You can:**

- Use commercially
- Modify the code
- Distribute
- Use privately

**You must:**

- Include the license and copyright notice

**You cannot:**

- Hold the author liable

---

## FAQ

<details>
<summary><strong>What exactly does Universal Player play?</strong></summary>

**Video, audio, still images and third-party embeds** through one API. A source is
normalised into one of eight internal engines: native, image, chunked, HLS, DASH,
YouTube, Vimeo and generic embed. The player does not transcode and does not parse
media containers itself; codec and container support remain the browser's
responsibility.

</details>

<details>
<summary><strong>Is it a wrapper around Video.js, Plyr or Shaka Player?</strong></summary>

**No.** It has its own core, adapters and UI. It optionally uses `hls.js` and
`dashjs` for streaming, but neither is required for native media, images or embeds.

</details>

<details>
<summary><strong>Does it send data anywhere or need a backend?</strong></summary>

**No.** The package contains no endpoints, no analytics account and no upload path.
`analytics.onEvent` is a local callback you provide; it does nothing unless you wire
it. Resume and caption persistence use `localStorage` and can be disabled.

</details>

<details>
<summary><strong>Which frameworks and browsers are supported?</strong></summary>

React 18/19, Vue 2.7 and Vue 3, Angular 17+, Svelte 4 and Svelte 5, plus vanilla
ESM. The core is framework-agnostic. Declared browser minimums are Chrome/Edge
125+, Firefox 128+ and Safari 18+, compiled to ES2023. These are declared minimums,
not an automated cross-browser matrix; the executed browser test is Chromium.

</details>

<details>
<summary><strong>Is it safe to import during server-side rendering?</strong></summary>

**Importing `/core` is safe**, but constructing a player requires a DOM container,
and the package does **not** support SSR rendering of the element or framework
wrappers. Use a client-only boundary: `dynamic(..., { ssr: false })` in Next.js,
`<ClientOnly>` in Nuxt, `onMount` in SvelteKit or `isPlatformBrowser` in Angular
Universal.

</details>

<details>
<summary><strong>Do I need to install hls.js or dashjs?</strong></summary>

Only if you load HLS or DASH sources. Both are optional peers and are lazily
imported by the matching engine. Safari can play HLS natively; DASH generally
requires `dashjs`.

</details>

<details>
<summary><strong>Why is the package ESM-only?</strong></summary>

It targets modern browsers and bundlers, avoids the dual-package hazard and keeps
the export map small. There is no `require()` entry; CommonJS consumers can use
dynamic `import()`.

</details>

<details>
<summary><strong>Why does the React/Vue/Angular/Svelte adapter show no controls?</strong></summary>

Because the adapters are **headless**. They mount a media surface and expose state,
methods and events; they do not render the built-in control bar. Use
`controls: "native"` for browser controls, mount `<universal-player>` for the full
UI, or build your own chrome from `player.state`.

</details>

<details>
<summary><strong>How do I prevent viewers from skipping ahead in a course?</strong></summary>

Use a playlist with completion gating:

```ts
playlist: {
  items: lessons,
  requireCompletion: true,
  allowPrevious: false
}
```

The rule is enforced in the core, including keyboard shortcuts and programmatic
`next()` calls — not just hidden in the UI.

</details>

<details>
<summary><strong>How do I load a user-selected file or an API stream?</strong></summary>

Pass a `File`/`Blob` directly, or a chunked source for an API response:

```ts
await player.load(file);

await player.load({
  kind: "video",
  type: "video/mp4",
  chunks: fetchChunks
});
```

The player owns and revokes object URLs. Chunked video/audio uses `MediaSource`
when supported and falls back to Blob buffering.

</details>

<details>
<summary><strong>Can I play YouTube or Vimeo?</strong></summary>

**Yes**, by URL or structured embed source. Time, duration, buffered progress and
play/pause/ended state are mirrored over `postMessage`. Provider restrictions still
apply; some videos disallow embedding. Generic iframes render without a command
bridge.

</details>

<details>
<summary><strong>Can I customise the controls without forking the UI?</strong></summary>

**Yes.** Use an allow-list, hide individual controls or define an order:

```ts
ui: {
  controls: ["play", "seek", "time", "volume", "captions", "settings", "fullscreen"],
  order: ["play", "volume", "time", "captions", "settings", "fullscreen"],
  settings: { stats: false, shortcuts: false },
  download: false,
  gestures: { enabled: true, swipeUp: false }
}
```

Every section is optional; omitted values keep the built-in defaults.

</details>

<details>
<summary><strong>How do I theme the player?</strong></summary>

Set a brand colour with `accent-color` or override tokens:

```html
<universal-player src="/clip.mp4" accent-color="#22c55e"></universal-player>
```

```css
universal-player {
  --up-color-accent: #22c55e;
  --up-radius: 1rem;
  --up-font-family: "Inter", system-ui, sans-serif;
}
```

Shadow DOM is the default. Use `::part(root|controls|play-button|...)` for advanced
styling, or switch to `shadow="light"` and load `styles.css`.

</details>

<details>
<summary><strong>Why did <code>play()</code> throw <code>invalid-state</code>?</strong></summary>

No source is loaded, the operation does not fit the current lifecycle, or the player
has been destroyed. Check `player.state.status` and `player.state.error`; load a
source first with `load()`, and create a new player after `destroy()`.

</details>

<details>
<summary><strong>Why does <code>statechange</code> not fire on every <code>timeupdate</code>?</strong></summary>

High-frequency `timeupdate` and `progress` patches update state without emitting a
second `statechange`. Subscribe to `timeupdate` for progress and use `statechange`
for meaningful transitions such as play, pause, seek completion or track changes.

</details>

<details>
<summary><strong>Does it support DRM?</strong></summary>

**No.** DRM (Widevine/FairPlay/PlayReady) is explicitly out of scope for `1.0.0`.
The player does not include EME or license-server integration.

</details>

<details>
<summary><strong>How large is the package, and will it bloat my bundle?</strong></summary>

The core has zero runtime dependencies, the output is unbundled ESM and `sideEffects`
is limited to CSS and the two registering entries, so unused adapters and features are
tree-shaken. Streaming SDKs and frameworks are optional peers. A bundle budget is not
enforced yet; inspect `dist/entries/core.js` and its imports after `pnpm run build`.

</details>

<details>
<summary><strong>Is it production-ready?</strong></summary>

`1.0.0` is an **experience release**. Implemented: native playback, images, HLS,
DASH, embeds, chunked sources, adaptive controls, captions, chapters, playlist,
surveys, resume, analytics, theming, i18n, shortcuts and six adapter surfaces. Partial:
live/DVR UI. Scaffolded: ads, Chromecast SDK, 360/VR and a formal axe audit. Out of
scope: DRM, SSR and a public plugin registry. Read [docs/features.md](./docs/features.md)
before committing to a scaffolded area.

</details>

<details>
<summary><strong>How do I report a bug or a security issue?</strong></summary>

Bugs: open a GitHub issue with the bug report template and include the package
version, browser/OS, entry point, media source type and a minimal reproduction.
Security: follow [SECURITY.md](./SECURITY.md) and do **not** open a public issue with
exploit details.

</details>

<details>
<summary><strong>Is this library free for commercial use?</strong></summary>

**Yes.** Licensed under **MIT** — use it in commercial products, SaaS applications and
enterprise projects. You only need to retain the copyright notice. See the
[License](#license) section.

</details>

---

## Performance Optimization

### Optimization Tips

#### 1. Keep the Import Surface Small

```ts
// Headless core only
import { createPlayer } from "@codewithrajat/universal-player/core";

// UI only when you need the built-in element
import "@codewithrajat/universal-player/ui";
```

Avoid importing the root when you only need playback; the root also pulls in the
custom element, i18n and feature helpers. Framework adapters import only the
framework you use.

#### 2. Do Not Recreate Players

```ts
// Good: one player for the lifetime of the surface
const player = useMemo(
  () => createPlayer({ container, source }),
  [container, source]
);

useEffect(() => () => player.destroy(), [player]);

// Bad: a new player on every render
const player = createPlayer({ container, source });
```

Framework adapters already own creation and teardown. Recreating on every render is
expensive and loses playback position.

#### 3. Throttle High-Frequency Work

```ts
import { throttle } from "lodash-es";

player.on(
  "timeupdate",
  throttle(({ currentTime }) => updateProgress(currentTime), 250)
);
```

`timeupdate` typically fires 4–10 times per second. Do not call framework state
setters on every tick if the UI does not need it. Use `statechange` for full
re-renders.

#### 4. Preload Deliberately

```ts
createPlayer({ container, source, preload: "metadata" });
```

`metadata` loads dimensions and duration without the full file; `none` avoids
network until play; `auto` may download aggressively. On pages with many players,
prefer `none` or `metadata`, and keep one player per surface.

#### 5. Keep Streaming SDKs on the Routes That Need Them

```ts
// Only the live route imports hls.js at runtime.
const player = createPlayer({ container, source: "/live/index.m3u8" });
```

HLS and DASH peers are dynamically imported by the matching engine. Do not import
`hls.js` yourself just to pass it in, and do not preload every caption language if
bandwidth matters. Use a sprite sheet for dense thumbnail previews.

---

## Testing Examples

### Unit Testing with Vitest

```ts
import { describe, expect, it } from "vitest";
import { createPlayer } from "@codewithrajat/universal-player/core";

describe("player", () => {
  it("starts idle", () => {
    const container = document.createElement("div");
    const player = createPlayer({ container });

    expect(player.state.status).toBe("idle");
    expect(player.state.volume).toBe(1);

    player.destroy();
  });

  it("rejects play without media", async () => {
    const container = document.createElement("div");
    const player = createPlayer({ container });

    await expect(player.play()).rejects.toMatchObject({ code: "invalid-state" });

    player.destroy();
  });
});
```

For playlist gating, survey validation and resume, use a fake `Storage` and assert
the public behaviour — not private fields:

```ts
import { validateSurveyAnswers } from "@codewithrajat/universal-player";

const issues = validateSurveyAnswers(survey, answers);
expect(issues).toEqual([]);
```

### Browser Testing with Playwright

```ts
import { test, expect } from "@playwright/test";

test("renders the custom element and starts playback", async ({ page }) => {
  await page.goto("/");

  await expect(page.locator("universal-player")).toBeVisible();
  await page.getByRole("button", { name: /play/i }).click();

  await expect
    .poll(() => page.locator("universal-player").evaluate((element) => element.player.state.status))
    .toBe("playing");
});
```

The workspace runs unit tests with **Vitest** in jsdom and browser tests with
**Vitest browser mode + Playwright** for media decoding, fullscreen/PiP, `srcObject`,
`MediaSource`, HLS/DASH and layout-dependent behaviour. Coverage is scoped to
`src/core`, `src/features/quality`, `src/features/speed` and `src/features/chapters`
with a 90% lines/functions/statements and 80% branches gate. See
[`docs/testing.md`](./docs/testing.md) for the full checklist.

---

## Migration Guide

### From a Native `<video>` Element

| Native approach                                   | Universal Player                                        |
| ------------------------------------------------- | ------------------------------------------------------- |
| `<video src="..." controls>`                      | `<universal-player src="..." controls="custom">`        |
| `poster` attribute                                | `poster` / `thumbnail`                                  |
| `video.play()` / `video.pause()`                  | `player.play()` / `player.pause()`                      |
| `video.currentTime`                               | `player.state.currentTime` / `player.seek()`            |
| `video.volume`                                    | `player.state.volume` / `player.setVolume()`            |
| `video.playbackRate`                              | `player.state.playbackRate` / `player.setPlaybackRate()` |
| `video.requestFullscreen()`                       | `player.requestFullscreen()`                            |
| `video.requestPictureInPicture()`                 | `player.requestPictureInPicture()`                      |
| `timeupdate` event                                | `player.on("timeupdate", ...)`                          |

### From Video.js or Plyr

| Video.js / Plyr concept | Universal Player                              |
| ----------------------- | --------------------------------------------- |
| Player constructor      | `createPlayer()` / `<universal-player>`       |
| `player.play()`         | `player.play()`                               |
| `player.currentTime()`  | `player.state.currentTime` / `seek()`         |
| `player.volume()`       | `state.volume` / `setVolume()`                |
| `player.on("event")`    | `player.on("event")`                          |
| Plugins                 | Feature modules / core APIs                   |
| Skins                   | CSS tokens + `::part()`                       |
| Tech order              | Automatic provider selection                  |

If you rely on a plugin with no equivalent (ads, DRM), keep the existing player for
that surface until the roadmap item ships.

### From an Earlier `0.0.x` Build

- Read [CHANGELOG.md](./CHANGELOG.md) before upgrading.
- Pin an exact version in applications; `0.0.x` releases may change behaviour.
- Re-run `pnpm run typecheck` and `pnpm run test` after an upgrade.
- Check [docs/defaults.md](./docs/defaults.md) if you rely on omitted values.
- Treat a removed export, option or event as breaking and follow the
  [breaking-change policy](./docs/breaking-change-policy.md).

---

## Troubleshooting

### Common Issues

#### Issue: nothing renders

```ts
// Check the chain in order:
customElements.get("universal-player"); // undefined => not registered
document.querySelector("universal-player")?.player; // null => not connected
```

Import the root or `/ui`, ensure the element is connected to the DOM, give the host a
size and check the console for a `PlayerError`.

#### Issue: player has zero height

```css
universal-player,
.player-host {
  display: block;
  inline-size: 100%;
  aspect-ratio: 16 / 9;
}
```

Percentage-height children need a sized parent. Use `aspect-ratio` for video, a fixed
height for audio and `min-height` for images.

#### Issue: HLS or DASH fails

```bash
pnpm add hls.js
pnpm add dashjs
```

Add CORS to the **manifest and every segment**, use the correct MIME type
(`application/vnd.apple.mpegurl` or `application/dash+xml`) and verify that manifest
URLs resolve. A manifest that loads while segments fail is the most common cause.

#### Issue: controls look unstyled

Import the stylesheet when using light DOM:

```html
<script type="module">
  import "@codewithrajat/universal-player";
  import "@codewithrajat/universal-player/styles.css";
</script>

<universal-player shadow="light" ...></universal-player>
```

Or add the `inject-styles` attribute. Shadow DOM should not need the stylesheet.

#### Issue: `document is not defined` during SSR

`core` imports safely, but constructing a player needs a DOM. Use a client-only
boundary (`dynamic(..., { ssr: false })`, `<ClientOnly>`, `onMount`,
`isPlatformBrowser`). See [SSR guidance](./docs/browser-support.md#8-ssr-frameworks).

#### Issue: next is blocked

```ts
console.log(player.playlistStatus);
```

`requireCompletion` blocks advancing before the item ends; `allowNext: false` blocks
it entirely; `loop: false` returns `null` at the end. Change the playlist options or
wait for `ended`.

#### Issue: a method throws a `PlayerError`

| Code                      | Likely fix                                          |
| ------------------------- | --------------------------------------------------- |
| `invalid-state`           | Load a source first; check playlist gating.         |
| `invalid-argument`        | Bad container, empty source list or survey answers. |
| `unsupported-source`      | PiP on non-video, unsupported provider.             |
| `unsupported-environment` | Fullscreen/PiP/object URLs unavailable.             |
| `network-error`           | CORS, 404, offline.                                 |
| `media-error`             | Codec, decoder or lazy SDK failure.                 |
| `aborted`                 | A newer load superseded the old one.                |
| `destroyed`               | You called a method after `destroy()`.              |
| `not-implemented`         | Ad stub used without an SDK adapter.                |

---

## API Reference Quick Start

### Inputs

`createPlayer(options)` accepts a `PlayerOptions` object. `container` is required; every
other field is optional.

| Setting                  | Type                                                | Default                              | Description                                                       |
| ------------------------ | --------------------------------------------------- | ------------------------------------ | ----------------------------------------------------------------- |
| `container`              | `HTMLElement`                                       | — (required)                         | Element that owns the player surface                              |
| `source`                 | `PlayerSourceInput`                                 | `undefined`                          | URL, structured source, `Blob`/`File`, `MediaStream`, chunks, array |
| `controls`               | `"custom" \| "native"`                              | `"custom"`                           | Mode hint; only `<universal-player>` renders built-in chrome       |
| `theme`                  | `"light" \| "dark" \| "system"`                     | `"system"`                           | Built-in UI theme                                                 |
| `autoplay`               | `boolean`                                           | `false`                              | Attempt playback after load; browser policy may reject            |
| `muted`                  | `boolean`                                           | `false`                              | Initial muted state                                               |
| `loop`                   | `boolean`                                           | `false`                              | Loop the current media                                            |
| `preload`                | `"none" \| "metadata" \| "auto"`                    | browser default                      | Forwarded preload hint                                            |
| `poster`                 | `string`                                            | `undefined`                          | Poster image; `thumbnail` is an alias on the element              |
| `crossOrigin`            | `"anonymous" \| "use-credentials" \| null`          | `undefined`                          | Native media CORS setting                                         |
| `playsInline`            | `boolean`                                           | `true` on element                    | iPhone inline playback                                            |
| `volume`                 | `number`                                            | `1`                                  | Clamped `0`–`1`                                                   |
| `playbackRate`           | `number`                                            | `1`                                  | Clamped `0.25`–`4`                                                |
| `captions.enabled`       | `boolean`                                           | `false`                              | Initial captions state                                            |
| `captions.defaultTrack`  | `string \| null`                                    | `undefined`                          | Track id to select                                                |
| `chapters`               | `readonly Chapter[]`                                | `[]`                                 | Chapter markers and menu                                          |
| `thumbnails`             | `ThumbnailTrack`                                    | `undefined`                          | Seek-bar hover preview cues                                       |
| `playlist`               | `PlaylistOptions`                                   | `undefined`                          | Queue/gallery configuration                                       |
| `survey`                 | `SurveySource`                                      | `undefined`                          | Inline survey config or async provider                            |
| `image`                  | `ImageOptions`                                      | `undefined`                          | Still-image zoom/rotate/download and slideshow                    |
| `resume`                 | `ResumeOptions`                                     | `undefined` (`enabled: false`)       | Storage-backed resume                                             |
| `analytics`              | `AnalyticsOptions`                                  | `undefined`                          | Vendor-neutral event sink                                         |
| `ui.controls`            | array or object                                     | all                                  | Allow-list, hide map or control order                             |
| `ui.settings`            | `SettingsMenuOptions \| false`                      | all sections                         | Settings sheet sections                                           |
| `ui.gestures`            | `GestureOptions \| false`                           | off                                  | Opt-in touch gestures                                             |
| `ui.download`            | `DownloadOptions \| boolean`                        | hidden                               | Download action                                                   |
| `onStateChange`          | `(state: PlayerState) => void`                      | `undefined`                          | Called after each state replacement                               |
| `onEvent`                | `(event: PlayerEvent) => void`                      | `undefined`                          | Called for every event, including high-frequency ones             |

### Outputs

| Output                              | Kind                  | Description                                                              |
| ----------------------------------- | --------------------- | ------------------------------------------------------------------------ |
| `player.state`                      | `PlayerState`         | Immutable snapshot of status, timing, tracks, playlist, survey and error |
| `player.on()` / `once()`            | Typed subscriptions   | Event payloads with an unsubscribe function                              |
| `player.observe()`                  | Observable            | RxJS-compatible stream without importing RxJS                            |
| DOM events                          | `CustomEvent`         | The same events through `addEventListener`                               |
| `element.player`                    | `UniversalPlayer`     | Live core instance on `<universal-player>`                               |
| `mountUniversalPlayer()`            | Vanilla helper        | Mount a headless player into a selector or element                       |
| `useUniversalPlayer()`              | React / Vue composable | Adapter lifecycle and imperative handle                                  |
| `AngularUniversalPlayer`            | Angular controller    | Lifecycle forwarding for a consumer-owned standalone component           |
| `validateSurveyAnswers()`           | Validation helper     | Required/format issues without opening the UI                            |
| `isPlayerError()` / `toPlayerError()` | Error helpers       | Stable code checks and defensive normalisation                           |
| `toRxjsObservable()`                | Optional bridge       | Lazy `rxjs` interop; returns a Promise                                   |

### Methods

| Method                              | Owner         | Returns                            | Description                                              |
| ----------------------------------- | ------------- | ---------------------------------- | -------------------------------------------------------- |
| `load(input)`                       | `UniversalPlayer` | `Promise<void>`                | Replace the source; newer loads cancel older ones        |
| `play()`                            | `UniversalPlayer` | `Promise<void>`                | Start playback; throws `invalid-state` without media     |
| `pause()`                           | `UniversalPlayer` | `void`                         | Pause playback                                           |
| `seek(time)`                        | `UniversalPlayer` | `void`                         | Seek; clamps negatives and non-finite values             |
| `retry()`                           | `UniversalPlayer` | `Promise<void>`                | Reload the current source                                |
| `setVolume(value)`                  | `UniversalPlayer` | `void`                         | Clamp to `0`–`1`                                          |
| `setMuted(value)`                   | `UniversalPlayer` | `void`                         | Set muted state                                          |
| `setPlaybackRate(rate)`             | `UniversalPlayer` | `void`                         | Clamp to `0.25`–`4`                                       |
| `setQuality(id)`                    | `UniversalPlayer` | `void`                         | Select a level; `null` = automatic                       |
| `setTextTrack(id)`                  | `UniversalPlayer` | `void`                         | Select a caption track; `null` = off                     |
| `setAudioTrack(id)`                 | `UniversalPlayer` | `void`                         | Select an audio track                                    |
| `seekToChapter(chapter)`            | `UniversalPlayer` | `void`                         | Accepts a chapter object or id                           |
| `next()` / `previous()`             | `UniversalPlayer` | `Promise<PlaylistItem \| null>` | Playlist navigation; gating is enforced                  |
| `openSurvey(force?)`                | `UniversalPlayer` | `Promise<boolean>`             | Open the configured survey                                |
| `submitSurvey(answers)`             | `UniversalPlayer` | `SurveySubmission`             | Validate and submit answers                              |
| `requestFullscreen()`               | `UniversalPlayer` | `Promise<void>`                | Enter fullscreen or throw `unsupported-environment`      |
| `requestPictureInPicture()`         | `UniversalPlayer` | `Promise<void>`                | Enter PiP or throw `unsupported-source`                  |
| `destroy()`                         | `UniversalPlayer` | `void`                         | Terminal cleanup; later calls throw `destroyed`          |

Full reference: **[docs/api-reference.md](./docs/api-reference.md)**.

---

## Best Practices

### 1. Choose the Lowest API Level That Fits

| Need                                        | Use                              |
| ------------------------------------------- | -------------------------------- |
| Complete UI, any page                       | `<universal-player>`             |
| Complete UI inside React/Vue/Angular/Svelte | `<universal-player>` after `/ui` |
| Headless playback in a framework            | Framework adapter                |
| Your own buttons                            | `/core` or the framework hook    |
| No UI at all                                | `/core`                          |

Do not re-implement the built-in surface unless you need a fundamentally different
interaction model. It already handles adaptive controls, captions menus, gestures,
surveys, sleep timer and ARIA. Framework adapters do not include it.

### 2. Give the Host a Size

```css
.player {
  inline-size: 100%;
  aspect-ratio: 16 / 9;
  background: #000;
}
```

The player fills its container. A percentage-height child inside an auto-height parent
collapses to zero. Use a fixed height for audio and `min-height` for images.

### 3. Always Destroy

```ts
useEffect(() => {
  const player = createPlayer({ container, source });
  return () => player.destroy();
}, []);
```

`destroy()` releases the engine, timers, document listeners and object URLs. Skipping
it leaks memory on route changes and in tests. Framework adapters already do this; if
you use the vanilla mount or core directly, you own it.

### 4. Theme with Tokens, Not Overrides

```css
/* Good: token */
universal-player {
  --up-color-accent: #22c55e;
}

/* Fragile: reaching into shadow internals */
```

Use `::part()` for structure and tokens for colour/shape. Avoid `!important` rules
against internal classes. Keep visible focus and check contrast after changing the
accent.

### 5. Gate Navigation in the Core, Not Just in CSS

```ts
playlist: { requireCompletion: true, allowPrevious: false }
```

Hiding buttons is not enforcement. The core checks the same rules for keyboard
shortcuts and programmatic `next()` calls. Validate survey answers on the client for
UX and on the server for trust.

---

## Documentation

- **[Getting Started](./docs/getting-started/introduction.md)** - Install, first player, mental model
- **[Installation](./docs/getting-started/installation.md)** - npm install, optional peers and entry points
- **[Configuration](./docs/configuration.md)** - Every setting, precedence and defaults
- **[Options Cheatsheet](./docs/options-cheatsheet.md)** - The complete options object in one block
- **[Architecture](./docs/architecture.md)** - Layers, data flow, engine selection and build
- **[Scope & Protocols](./docs/reference/formats-matrix.md)** - Formats, HLS/DASH, capabilities and verification
- **[API Reference](./docs/api-reference.md)** - Every export, state field, event and method
- **[Measurement Model](./docs/concepts/performance-model.md)** - Lifecycle, state transitions and performance model
- **[Core Concepts](./docs/core-concepts.md)** - Events, sources, tracks, playlists and surveys
- **[Frameworks](./docs/frameworks.md)** - React, Vue, Angular, Svelte 4 and Svelte 5
- **[Theming](./docs/theming.md)** - Tokens, parts, dark mode and responsive styling
- **[Testing](./docs/testing.md)** - Unit, browser, coverage and package validation
- **[Migration](./docs/migration.md)** - From native `<video>`, Video.js, Plyr or an earlier build
- **[Troubleshooting](./docs/troubleshooting.md)** - Common failures and their causes

---

## Statistics

[![npm](https://img.shields.io/badge/npm-1.0.0-blue?logo=npm)](https://www.npmjs.com/package/@codewithrajat/universal-player)
[![GitHub issues](https://img.shields.io/github/issues/malikrajat/universal-player.svg)](https://github.com/malikrajat/universal-player/issues)
[![GitHub stars](https://img.shields.io/github/stars/malikrajat/universal-player.svg?style=social)](https://github.com/malikrajat/universal-player/stargazers)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/malikrajat/universal-player/blob/main/LICENSE)

---

## Support This Project

If **Universal Player** has helped you ship video, audio, images and embeds behind one
API, **please consider giving it a star!**

**Why star this repo?**

- Help other developers discover this lightweight, optimized solution
- Support continued development and improvements
- Show appreciation for free, quality tools
- Boost visibility in the JavaScript community
- Supports ongoing development and maintenance
- Encourages more open-source contributions
- Helps other developers find quality tools

### **Want More Quality Libraries?**

This is just one of several useful libraries I've created. **[Explore my other JavaScript & web development libraries](https://github.com/malikrajat?tab=repositories)** that might solve your next challenge:

- **Utility libraries** for common development tasks
- **UI components** for better user experiences
- **Performance tools** for optimization
- **Mobile-friendly solutions** for responsive apps

**Found them helpful?** A star on each repo you find useful helps tremendously! It takes just one click but means the world to open-source maintainers.

[![GitHub](https://img.shields.io/badge/View_All_Repositories-181717?logo=github)](https://github.com/malikrajat?tab=repositories)
[![GitHub followers](https://img.shields.io/github/followers/malikrajat?style=social)](https://github.com/malikrajat)
[![GitHub stars](https://img.shields.io/github/stars/malikrajat/universal-player?style=social)](https://github.com/malikrajat/universal-player/stargazers)

---

## Support and Community

### Getting Help

Need assistance? We're here to help!

| Support Channel | Link | Best For |
|----------------|------|----------|
| Bug Reports | [Report Bug](https://github.com/malikrajat/universal-player/issues/new?template=bug_report.yml) | Technical issues |
| Feature Requests | [Request Feature](https://github.com/malikrajat/universal-player/issues/new?template=feature_request.yml) | New features |
| Questions & Help | [Support Guide](./SUPPORT.md) | General questions and integration help |
| Email | [support@rajatmalik.dev](mailto:support@rajatmalik.dev?subject=Universal%20Player%20Support) | Direct support |

### Documentation

- [GitHub Repository](https://github.com/malikrajat/universal-player)
- [npm Package](https://www.npmjs.com/package/@codewithrajat/universal-player)
- [Examples](./examples/README.md)
- [Changelog](https://github.com/malikrajat/universal-player/blob/main/CHANGELOG.md)
- [Support Guide](./SUPPORT.md)

### Community

- Star the repository to show support
- Watch for updates and new releases
- Share your use cases and feedback
- Contribute code, examples or documentation

### Stay Updated

- Follow the project on [GitHub](https://github.com/malikrajat/universal-player)
- Star the repository for updates
- Watch for new releases

---

## Acknowledgements

This library was built to make video, audio, image and embed playback one API without
a vendor player, a framework lock-in or a hosted backend.

Special thanks to:

- **The JavaScript and media community** — for the standards, tooling and feedback that shaped this API
- **Contributors** — for making the library better with every issue and pull request
- **Everyone debugging a CORS manifest at 2 a.m.** — for reminding us that the hardest part of video is usually the server

---




## Other Libraries

### UI Components

| Library                            | Description                                                                                     | npm Link                                                                                                                          |
| ---------------------------------- | ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **@codewithrajat/rm-ng-drop**      | Angular 22 file drop, file preview and searchable dropdown with signals and zone-less rendering | [![npm](https://img.shields.io/npm/v/@codewithrajat/rm-ng-drop.svg)](https://www.npmjs.com/package/@codewithrajat/rm-ng-drop)     |
| **rm-range-slider**                | Lightweight two-thumb range slider with tooltips and color customization                        | [![npm](https://img.shields.io/npm/v/rm-range-slider.svg)](https://www.npmjs.com/package/rm-range-slider)                         |
| **rm-ng-range-slider**             | Angular-specific version of the dual range slider                                               | [![npm](https://img.shields.io/npm/v/rm-ng-range-slider.svg)](https://www.npmjs.com/package/rm-ng-range-slider)                   |
| **rm-carousel**                    | Simple, responsive carousel component                                                           | [![npm](https://img.shields.io/npm/v/rm-carousel.svg)](https://www.npmjs.com/package/rm-carousel)                                 |
| **rm-image-slider**                | Minimal image slider with smooth transitions                                                    | [![npm](https://img.shields.io/npm/v/rm-image-slider.svg)](https://www.npmjs.com/package/rm-image-slider)                         |
| **rm-ng-star-rating**              | Configurable Angular star rating component with readonly mode                                   | [![npm](https://img.shields.io/npm/v/rm-ng-star-rating.svg)](https://www.npmjs.com/package/rm-ng-star-rating)                     |
| **@codewithrajat/rm-ng-typeahead** | Angular autocomplete/typeahead component with search suggestions and keyboard navigation        | [![npm](https://img.shields.io/npm/v/@codewithrajat/rm-ng-typeahead.svg)](https://www.npmjs.com/package/@codewithrajat/rm-ng-typeahead) |
| **@codewithrajat/rm-ng-editor**    | Rich text editor component for Angular applications with customizable toolbar support           | [![npm](https://img.shields.io/npm/v/@codewithrajat/rm-ng-editor.svg)](https://www.npmjs.com/package/@codewithrajat/rm-ng-editor) |
| **@codewithrajat/universal-document-viewer**    | Rich text editor component for Angular applications with customizable toolbar support           | [![npm](https://img.shields.io/npm/v/@codewithrajat/universal-document-viewer.svg)](https://www.npmjs.com/package/@codewithrajat/universal-document-viewer) |
| **@codewithrajat/universal-player** | Framework-agnostic universal media player for video, audio, images and embeds. One headless TypeScript core, one `<universal-player>` web component and adapters for React, Vue, Angular, Svelte 4 and Svelte 5. Automatic engine selection across native, HLS, DASH, YouTube, Vimeo, generic embed and chunked playback. **Zero runtime dependencies, tree-shakeable, ESM-only** — built-in captions, quality, chapters, playlists, surveys, theming, i18n, keyboard shortcuts and WCAG 2.2 AA-oriented markup. |  [![npm](https://img.shields.io/badge/npm-1.0.0-blue?logo=npm)](https://www.npmjs.com/package/@codewithrajat/universal-player) |

---

### Monitoring & Diagnostics

| Library                        | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Link                                                                                                                            |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| **@codewithrajat/rm-logvault** | Offline-first browser error tracking, logging and one-file diagnostics export. Redacts PII before writing, stores in IndexedDB, uploads only to your own endpoint. **Zero dependencies, tree-shakeable, framework-agnostic** — React, Vue, Angular, axios and TanStack Query adapters included.| [![npm](https://img.shields.io/npm/v/@codewithrajat/rm-logvault.svg)](https://www.npmjs.com/package/@codewithrajat/rm-logvault) |
| **@codewithrajat/tracepulse**  | Zero-dependency API request monitoring, timing and performance observability. Instruments `fetch()` and XHR automatically, measures queue, time-to-response, response-body and UI-render phases, classifies warning/critical thresholds and prints colour-coded console reports or self-contained HTML/JSON exports — no backend, agent or account. **Zero dependencies, tree-shakeable, framework-agnostic** — React, Angular, Vue, Svelte, Node and edge-runtime recipes included. | [![npm](https://img.shields.io/badge/npm-1.0.0-blue?logo=npm)](https://www.npmjs.com/package/@codewithrajat/tracepulse)         |
| **@codewithrajat/runtime-debug-panel** | Framework-independent runtime diagnostics overlay for browser JavaScript. A Lit/Web Components floating panel in Shadow DOM with an Overview tab (this tab's JavaScript heap, event-loop-derived CPU estimate, origin storage, fourteen-day local trends) and a TracePulse tab listing live request timings from the optional `@codewithrajat/tracepulse` peer. Powered by a headless runtime core: lifecycle controller, strictly serial sampling engine, collector registry, bounded frozen snapshot store and capability detection. **Explicit ESM subpath exports, tree-shakeable, no backend, agent or account.** | [![npm](https://img.shields.io/npm/v/@codewithrajat/runtime-debug-panel.svg)](https://www.npmjs.com/package/@codewithrajat/runtime-debug-panel) |

---

### PDF & Export Libraries

| Library                                | Description                                                                        | npm Link                                                                                                                                        |
| -------------------------------------- | ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **rm-ng-export-to-csv**                | Export JSON data to CSV with zero dependencies                                     | [![npm](https://img.shields.io/npm/v/rm-ng-export-to-csv.svg)](https://www.npmjs.com/package/rm-ng-export-to-csv)                               |
| **@codewithrajat/rm-ng-pdf-export**    | Image-based PDF export tool for Angular applications                               | [![npm](https://img.shields.io/npm/v/@codewithrajat/rm-ng-pdf-export.svg)](https://www.npmjs.com/package/@codewithrajat/rm-ng-pdf-export)       |
| **@codewithrajat/rm-ng-structure-pdf** | Generate structured PDFs for reports, invoices, or documents                       | [![npm](https://img.shields.io/npm/v/@codewithrajat/rm-ng-structure-pdf.svg)](https://www.npmjs.com/package/@codewithrajat/rm-ng-structure-pdf) |
| **@codewithrajat/rm-ng-pdf-viewer**    | Angular PDF viewer component with zoom, navigation, and document rendering support | [![npm](https://img.shields.io/npm/v/@codewithrajat/rm-ng-pdf-viewer.svg)](https://www.npmjs.com/package/@codewithrajat/rm-ng-pdf-viewer)       |

---

### Chrome Extension

| Library                | Description                                                          | Link                                                                                                                                    |
| ---------------------- | -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **quickocr**           | Chrome extension that extracts text from images using OCR technology | [![GitHub](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/malikrajat/quickocr/releases)           |
| **readLoude**          | Chrome extension that reads web pages aloud, e.g. articles           | [![GitHub](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/malikrajat/readLoude/releases)          |
| **ai-assistant-reply** | AI Chrome extension to auto-generate replies on LinkedIn posts       | [![GitHub](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/malikrajat/ai-assistant-reply/releases) |

---

### VS Code Extension

| Library                   | Description                                                                                         | Link                                                                                                                                                                                                                                                                                                                                     |
| ------------------------- | --------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **dead-css-cleaner**      | VS Code extension for identifying and cleaning unused CSS styles                                    | [![Install](https://img.shields.io/badge/Install-VS_Code-007ACC?logo=visualstudiocode&logoColor=white)](https://marketplace.visualstudio.com/items?itemName=RajatMalik.dead-css-cleaner) [![GitHub](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/malikrajat/dead-css-cleaner/releases)           |
| **file-coverage-insight** | VS Code extension for automatically generated component file coverage on open                       | [![Install](https://img.shields.io/badge/Install-VS_Code-007ACC?logo=visualstudiocode&logoColor=white)](https://marketplace.visualstudio.com/items?itemName=RajatMalik.file-coverage-insight) [![GitHub](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/malikrajat/file-coverage-insight/releases) |
| **npmDepScript**          | Run npm scripts and review outdated, deprecated and vulnerable dependencies without leaving VS Code | [![Install](https://img.shields.io/badge/Install-VS_Code-007ACC?logo=visualstudiocode&logoColor=white)](https://marketplace.visualstudio.com/items?itemName=RajatMalik.npm-dep-script) [![GitHub](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/malikrajat/npmDepScript)                          |
| **CommitWriter** | Generate AI commit messages from your staged Git diff in VS Code — OpenAI, Claude, Gemini, DeepSeek, OpenRouter, Ollama, LM Studio, llama.cpp, vLLM or OpenCode. Keys stay in the OS keychain. Never commits. | [![Install](https://img.shields.io/badge/Install-VS_Code-007ACC?logo=visualstudiocode&logoColor=white)](https://marketplace.visualstudio.com/items?itemName=RajatMalik.commitwriter) [![GitHub](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/malikrajat/CommitWriter) |

---

### JetBrains Plugin

| Library | Description | Link |
| --- | --- | --- |
| **Commit Generator** | AI commit messages from the files you check in the Commit panel. Works in all JetBrains IDEs with OpenAI, Claude, Gemini, DeepSeek, Ollama and more. Keys stay in the OS keychain. Never commits. | [![Install](https://img.shields.io/badge/Install-JetBrains-000000?logo=jetbrains&logoColor=white)](https://plugins.jetbrains.com/plugin/36380-commit-generator) [![GitHub](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/malikrajat/commit-generator) |

---

### Desktop Applications - All Platforms

| Library       | Description                                                                       | Link                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ------------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **deepwork**  | Cross-platform productivity application for focus sessions and deep work tracking | [![Website](https://img.shields.io/badge/Website-deepwork.rajatmalik.dev-blue?logo=googlechrome&logoColor=white)](https://deepwork.rajatmalik.dev/) [![Web App](https://img.shields.io/badge/Web_App-app.deepwork.rajatmalik.dev-success?logo=googlechrome&logoColor=white)](https://app.deepwork.rajatmalik.dev/) [![GitHub](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/malikrajat/deepwork/releases) |
| **JsSandbox** | Free, open-source desktop JavaScript playground that runs your code as you type. Node.js, sandboxed browser and hybrid runtimes, TypeScript/JSX, in-app npm and optional bring-your-own-key AI. No account, no telemetry. | [![Website](https://img.shields.io/badge/Website-jsandbox.rajatmalik.dev-blue?logo=googlechrome&logoColor=white)](https://jsandbox.rajatmalik.dev/) [![Download](https://img.shields.io/badge/Download-Windows-success?logo=windows&logoColor=white)](https://jsandbox.rajatmalik.dev/download.html) [![GitHub](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/malikrajat/JsSandbox) |
| **Snapleaf** | Local-first screenshot studio for Windows 10/11. Press PrtSc, capture a rectangle, circle or freehand lasso, annotate inline or in a full studio editor, then copy, save or share via a local QR link. No account, no telemetry, MIT licensed. | [![Website](https://img.shields.io/badge/Website-snapleaf.rajatmalik.dev-blue?logo=googlechrome&logoColor=white)](https://snapleaf.rajatmalik.dev/) [![Download](https://img.shields.io/badge/Download-Windows_x64-success?logo=windows&logoColor=white)](https://github.com/malikrajat/snapleaf/releases/latest) [![GitHub](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/malikrajat/snapleaf) |
| **HabitPilot** | Local-first health and habit tracking with consent-gated AI — Tauri v2 desktop app + React/PWA, on-device webcam chew counting, deterministic analytics, and a Fastify AI gateway | [![GitHub](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/malikrajat/HabitPilot-main/releases) |
---

### Device Detection

| Library                    | Description                                    | npm Link                                                                                                                |
| -------------------------- | ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **rm-ng-device-detection** | Detect device type, OS, and browser in Angular | [![npm](https://img.shields.io/npm/v/rm-ng-device-detection.svg)](https://www.npmjs.com/package/rm-ng-device-detection) |

---

### Notifications

| Library                                  | Description                                                                                      | npm Link                                                                                                                                            |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **rm-pushnotify**                        | Lightweight push-style toast notification utility                                                | [![npm](https://img.shields.io/npm/v/rm-pushnotify.svg)](https://www.npmjs.com/package/rm-pushnotify)                                               |
| **@codewithrajat/rm-toast-notification** | Cross-platform toast and desktop notification library for web, Angular, and desktop applications | [![npm](https://img.shields.io/npm/v/@codewithrajat/rm-toast-notification.svg)](https://www.npmjs.com/package/@codewithrajat/rm-toast-notification) |

---

### Layout & Dynamic Rendering

| Library                  | Description                                                                                 | Link                                                                                                                             |
| ------------------------ | ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **@codewithrajat/rm-ng-dynamic-layout** | Dynamic layout rendering engine for Angular applications using JSON-driven UI configuration | [![npm](https://img.shields.io/npm/v/@codewithrajat/rm-ng-dynamic-layout.svg)](https://www.npmjs.com/package/@codewithrajat/rm-ng-dynamic-layout) |

---

### Developer Tools & Extensions

| Library                        | Description                                                     | npm Link                                                                                                                        |
| ------------------------------ | --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **rm-colorful-console-logger** | Structured and colorized console logging utility for developers | [![npm](https://img.shields.io/npm/v/rm-colorful-console-logger.svg)](https://www.npmjs.com/package/rm-colorful-console-logger) |

---

### Meta & Personal Branding

| Library         | Description                                                      | npm Link                                                                                          |
| --------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| **about-rajat** | Developer portfolio package for branding and quick personal info | [![npm](https://img.shields.io/npm/v/about-rajat.svg)](https://www.npmjs.com/package/about-rajat) |


---

### Websites & Live Products

| Website | Description | Link |
| --- | --- | --- |
| **rajatmalik.dev** | Personal portfolio and engineering site: role fit, skills, 15+ years of experience, 30+ open-source libraries and tools, talks, selected product work and 150+ technical articles. Hand-written HTML and CSS with **no framework and no build step**, published from GitHub Pages with structured data and plain-text profiles for search engines and AI assistants. | [![Website](https://img.shields.io/badge/Website-rajatmalik.dev-blue?logo=googlechrome&logoColor=white)](https://rajatmalik.dev/) |
| **dailymilk.rajatmalik.dev** | **DailyMilk** — free, installable dairy operations PWA for milk delivery businesses. Tracks milkmen, daily milk entries, milk rates and price lists, purchases and customer payments, then turns them into CSV and PDF reports, with full JSON database export/import and offline support. Built with an **Angular signals** dashboard and Firebase auth/storage; installable on Android, iOS, Windows, macOS and Linux. | [![Website](https://img.shields.io/badge/Website-dailymilk.rajatmalik.dev-blue?logo=googlechrome&logoColor=white)](https://dailymilk.rajatmalik.dev/) |
| **rent.rajatmalik.dev** | **Rents Collections** — a calm, secure workspace for landlords and property managers to keep tenancies, rent schedules and payment reminders in one place instead of scattered across spreadsheets and notes. Responsive React interface with a dark, focused UI. | [![Website](https://img.shields.io/badge/Website-rent.rajatmalik.dev-blue?logo=googlechrome&logoColor=white)](https://rent.rajatmalik.dev/) |
| **metapurge.rajatmalik.dev** | **Remove image metadata** — a calm, private workspace where you drop a photo, see every field it carries (GPS coordinates, camera serial, timestamps, software tags, XMP/IPTC blocks, embedded thumbnails) and strip the ones you choose. Everything runs in the browser: no upload, no account, no server, and JPEG, PNG, WebP, GIF, TIFF, SVG and ICO are rewritten without recompressing a single pixel. Dark, responsive, keyboard-friendly UI with per-field control and a verified result. | [![Website](https://img.shields.io/badge/Website-metapurge.rajatmalik.dev-blue?logo=googlechrome&logoColor=white)](https://metapurge.rajatmalik.dev/) |
| **deepwork.rajatmalik.dev** | **Product site for DeepWork** — the page that explains a free, local-first focus timer, task board and habit tracker, and hands you the download. Angular 22, prerendered at build time into one static `index.html`, so every word reads with JavaScript off and for crawlers that never run it; no router, no lazy loading, no animation library, no component styles. Eight written guides and four legal documents ship as plain static files, every screenshot is a production build of the real app, the visitor count is a first-party beacon, and a 500-assertion audit drives the built page at ten widths. | [![Website](https://img.shields.io/badge/Website-deepwork.rajatmalik.dev-blue?logo=googlechrome&logoColor=white)](https://deepwork.rajatmalik.dev/) |
| **DeepWork** | **Free, open-source, 100% local focus timer, task board and habit tracker** — a Tauri 2 desktop app for Windows, macOS and Linux plus an installable Angular 22 PWA, with SQLite on disk through `tauri-plugin-sql` (localStorage in the browser), fourteen screens covering the Pomodoro timer, Eisenhower matrix, Jira-style task board, day planner, habits, journal, standing reminders and Time by Task, and analysis that is deterministic arithmetic and rules rather than AI; no account, no backend, no telemetry in the desktop build, MIT licensed. Ships five CI-built installers, 1,514 Vitest cases across 106 spec files, 127 Playwright flows, a 90% coverage gate on the logic layer and 17 written feature specs. | [![Web App](https://img.shields.io/badge/Web%20App-app.deepwork.rajatmalik.dev-blue?logo=googlechrome&logoColor=white)](https://app.deepwork.rajatmalik.dev/) |
| **canvas.rajatmalik.dev** | **Canvas Studio** — "Your words, art-directed." | [![Website](https://img.shields.io/badge/Website-canvas.rajatmalik.dev-blue?logo=googlechrome&logoColor=white)](https://canvas.rajatmalik.dev/) |
| **checkrolefit.rajatmalik.dev** | **Role Fit Analyzer** — privacy-first, frontend-only web app that scores a resume against one job posting (0–100, with matched, partial and missing requirements) and builds a truthful, job-specific LaTeX PDF in the browser. No account, no upload server. | [![Website](https://img.shields.io/badge/Website-checkrolefit.rajatmalik.dev-blue?logo=googlechrome&logoColor=white)](https://checkrolefit.rajatmalik.dev/) |
| **jsandbox.rajatmalik.dev** | **JsSandbox** — free, open-source desktop JavaScript playground that runs your code as you type, with a download page for the Windows installer. | [![Website](https://img.shields.io/badge/Website-jsandbox.rajatmalik.dev-blue?logo=googlechrome&logoColor=white)](https://jsandbox.rajatmalik.dev/) |
| **snapleaf.rajatmalik.dev** | **Snapleaf** — free, local-first screenshot studio for Windows 10/11 with inline and studio annotation, auto-numbered steps, pixelate redaction and QR sharing. No account, no telemetry, MIT licensed. | [![Website](https://img.shields.io/badge/Website-snapleaf.rajatmalik.dev-blue?logo=googlechrome&logoColor=white)](https://snapleaf.rajatmalik.dev/) |

---

### All Packages

Browse all my packages:

- [npm: @codewithrajat](https://www.npmjs.com/~codewithrajat)
- [npm: rajatmalik](https://www.npmjs.com/~rajatmalik)
- [GitHub: @malikrajat](https://github.com/malikrajat?tab=repositories)

---

## Author

**Rajat Malik**

Full-Stack Developer and Frontend Architect at Siemens with 14+ years building scalable enterprise platforms, specializing in micro-frontends, AI-native development, React, and Angular.
Author of 10+ open-source libraries and 100+ technical articles, driving innovation through developer-friendly tools, performance optimization, and AI-assisted workflows.

### GET IN TOUCH

- Portfolio:  [rajatmalik.dev](https://rajatmalik.dev)
- Email:      [support@rajatmalik.dev](mailto:support@rajatmalik.dev)
- LinkedIn:   [errajatmalik](https://linkedin.com/in/errajatmalik)
- GitHub:     [@malikrajat](https://github.com/malikrajat)
- npm:        [rajatmalik](https://www.npmjs.com/~rajatmalik)

### SOCIAL PRESENCE

- Threads:    [rajatmalik](https://www.threads.net/@er.rajatmalik)
- Twitter/X:  [rajatmalik](https://x.com/er_rajatmalik)
- BlueSky:    [rajatmalik](http://devrajat.bsky.social)

### CONTENT & WRITING

- Medium:    [rajatmalik](https://medium.com/@codewithrajat)
- Dev.to:    [rajatmalik](https://dev.to/codewithrajat)
- Substack:   [rajatmalik](https://codewithrajat.substack.com)
- Hashnode:   [rajatmalik](https://hashnode.com/@codeswithrajat)

---

<p align="center">
  Made with care and love by <a href="https://rajatmalik.dev">Rajat Malik</a> for the JavaScript community
</p>

<p align="center">
  <a href="https://github.com/malikrajat/universal-player/stargazers">Star on GitHub</a> •
  <a href="https://www.npmjs.com/package/@codewithrajat/universal-player">View on npm</a> •
  <a href="https://github.com/malikrajat/universal-player/issues">Report Issue</a> •
  <a href="./examples/README.md">Explore Examples</a>
</p>

<p align="center">
  Made with dedication by <a href="https://rajatmalik.dev">Rajat Malik</a>
</p>
