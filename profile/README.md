# Ghoti.io (it's pronounced "[Fish](https://en.wikipedia.org/wiki/Ghoti)")

Dependency-light, cross-platform C libraries. C17, **LGPL-3.0-only**.

## Welcome

This is the org page for the Ghoti.io suite of libraries.  They are my own collection of libraries that exist simply because I wanted to build them.  They are primarily for my own projects, but you can use them, too... they are LGPL-3.

## Start here

**[`suite`](https://github.com/Ghoti-io/suite)** clones every library, builds them in dependency order, and renders the combined manual.

### Very Quick Start

```bash
mkdir ghoti.io && cd ghoti.io
git clone https://github.com/Ghoti-io/suite.git
cd suite && ./clone.sh && ./install.sh && ./docs.sh
```

`./install.sh` and `./docs.sh` run in a container. Podman is used when it is installed, otherwise Docker, and one of the two is required. `./install.sh --no-container` and `./docs.sh --no-container` use the compiler and the documentation tools already on the host. The suite README names the packages a host build needs.

## The libraries

Each library has its own repository and does one job. Take only the ones you need: `suite` knows what each one depends on.

**Nothing has been released yet**, so any interface can still change. Two labels mark the libraries that are furthest from ready:

- 🚧 **In progress**: it does real work today, but large parts are missing.
- 📝 **Planned**: the repository exists, but the feature does not.

A library without a label is not necessarily finished. Its own README says what works and what doesn't.

**Jump to:** [Basics](#basics) · [Text and documents](#text-and-documents) · [Files and compression](#files-and-compression) · [Images, sound and 3D](#images-sound-and-3d) · [Drawing, fonts and page layout](#drawing-fonts-and-page-layout) · [Security](#security) · [Networking](#networking) · [Programming languages](#programming-languages) · [Defiant](#defiant) · [Experiments](#experiments)

### Basics

| Library | What it does |
| --- | --- |
| [`cutil`](https://github.com/Ghoti-io/cutil) | The foundation for almost everything else: memory, containers, threads, files and sockets |
| [`math`](https://github.com/Ghoti-io/math) | Math functions such as sine, logarithm and power, built to give the same answer on every machine |
| [`chron`](https://github.com/Ghoti-io/chron) | Dates, times, calendars, durations and time zones |
| [`unicode`](https://github.com/Ghoti-io/unicode) | Working with text in any script: character properties, upper and lower case, normalization, and where characters, words and sentences begin and end |
| [`locale`](https://github.com/Ghoti-io/locale) | 🚧 How different languages and regions write dates, numbers and lists. Only the language-neutral defaults are in so far |

### Text and documents

| Library | What it does |
| --- | --- |
| [`text`](https://github.com/Ghoti-io/text) | Reads and writes JSON, YAML, TOML, CSV and INI |
| [`markup`](https://github.com/Ghoti-io/markup) | Reads and writes HTML and XML, and works out which CSS styles apply to a document |
| [`pdf`](https://github.com/Ghoti-io/pdf) | 📝 Reads, repairs and writes PDF files |
| [`regex`](https://github.com/Ghoti-io/regex) | Regular expressions in the dialect you already know, including JavaScript, PCRE2, Perl, Python, POSIX, RE2 and Rust |

### Files and compression

| Library | What it does |
| --- | --- |
| [`compress`](https://github.com/Ghoti-io/compress) | Compresses and decompresses data: gzip, zstd, Brotli, xz, bzip2, LZ4 and more |
| [`archive`](https://github.com/Ghoti-io/archive) | Reads and writes tar, zip, 7z, ar and cpio archives. It never touches your disk unless you ask it to |

### Images, sound and 3D

| Library | What it does |
| --- | --- |
| [`image`](https://github.com/Ghoti-io/image) | Reads and writes PNG, JPEG, WebP, GIF, TIFF, BMP and icon files, animations included |
| [`color`](https://github.com/Ghoti-io/color) | Converts colors accurately between color spaces, including ICC profiles, CMYK and HDR |
| [`audio`](https://github.com/Ghoti-io/audio) | 🚧 Reads and writes WAV, AIFF, FLAC and MP3, and reads Ogg Vorbis and Opus |
| [`model`](https://github.com/Ghoti-io/model) | Reads 3D models in the OBJ, STL and OFF formats, and writes OBJ and STL |

### Drawing, fonts and page layout

These build on one another, from a single curve up to a whole styled page.

| Library | What it does |
| --- | --- |
| [`shape-geometry`](https://github.com/Ghoti-io/shape-geometry) | The geometry of 2D drawing: lines, curves, paths and transforms |
| [`shape-scene`](https://github.com/Ghoti-io/shape-scene) | Describes a drawing once, so that any of the renderers can draw it |
| [`shape-cpu`](https://github.com/Ghoti-io/shape-cpu) | Turns a drawing into pixels, with no graphics card needed |
| [`shape-dxf`](https://github.com/Ghoti-io/shape-dxf) | Saves a drawing as a DXF file for CAD programs |
| [`vector`](https://github.com/Ghoti-io/vector) | 🚧 Loads SVG files and turns them into drawings |
| [`font`](https://github.com/Ghoti-io/font) | Reads and writes font files, and turns text into correctly placed glyphs. Handles TrueType, OpenType, WOFF, variable fonts and older bitmap formats |
| [`layout-inline`](https://github.com/Ghoti-io/layout-inline) | Sets text in lines and paragraphs: wrapping, justification, right-to-left and vertical writing |
| [`layout`](https://github.com/Ghoti-io/layout) | 🚧 Works out where everything on a page goes, by the CSS rules: blocks, flexbox, grid, tables and columns |
| [`layout-paint`](https://github.com/Ghoti-io/layout-paint) | 🚧 Turns a page from `layout` into a drawing |

### Security

| Library | What it does |
| --- | --- |
| [`security`](https://github.com/Ghoti-io/security) | The cryptographic building blocks: hashing, encryption, signatures, key exchange and password hashing |
| [`certificate`](https://github.com/Ghoti-io/certificate) | Reads, creates and checks the certificates and keys that prove who you are talking to |
| [`tls`](https://github.com/Ghoti-io/tls) | Secure connections with TLS 1.2 and 1.3, as a client or a server |
| [`certificate-fetch`](https://github.com/Ghoti-io/certificate-fetch) | 📝 Goes online to find out whether a certificate has been revoked, so a secure connection can refuse it |

### Networking

| Library | What it does |
| --- | --- |
| [`net`](https://github.com/Ghoti-io/net) | 🚧 Opens and accepts network connections, with timeouts, limits and TLS taken care of |
| [`http`](https://github.com/Ghoti-io/http) | Understands HTTP/1.1, HTTP/2 and WebSocket messages, and leaves the actual networking to you |
| [`http-server`](https://github.com/Ghoti-io/http-server) | A web server to build into your program: HTTP/1.1, HTTP/2 and WebSocket, with or without TLS |
| [`http-client`](https://github.com/Ghoti-io/http-client) | 📝 Makes HTTP requests |
| [`dns`](https://github.com/Ghoti-io/dns) | 📝 Reads and writes DNS messages |
| [`dns-client`](https://github.com/Ghoti-io/dns-client) | 📝 Looks up DNS records, such as a domain's mail servers |

### Programming languages

Languages you can embed in your own program. They share one runtime, so features such as memory management and debugging are built once.

| Language | What it does |
| --- | --- |
| [`lang-tang`](https://github.com/Ghoti-io/lang-tang) | Tang, my own language for templates and scripts |
| [`lang-ecmascript`](https://github.com/Ghoti-io/lang-ecmascript) | 🚧 JavaScript. The language itself runs, but the standard library is still being built and there is no public way to run a script yet |
| [`lang-wasm`](https://github.com/Ghoti-io/lang-wasm) | 🚧 Runs WebAssembly modules |
| [`bridge-tang-wasm`](https://github.com/Ghoti-io/bridge-tang-wasm) | Lets Tang programs use types and functions written in WebAssembly |
| [`ctang`](https://github.com/Ghoti-io/ctang) | The original Tang. **Deprecated: use `lang-tang`** |

<details>
<summary>The shared runtime underneath (for people building a language)</summary>

| Library | What it does |
| --- | --- |
| [`runtime-core`](https://github.com/Ghoti-io/runtime-core) | Runs programs within limits on time, memory and what they may do |
| [`runtime-heap`](https://github.com/Ghoti-io/runtime-heap) | Garbage collection |
| [`runtime-jit`](https://github.com/Ghoti-io/runtime-jit) | Compiles programs to machine code as they run, on x86-64 and arm64 |
| [`runtime-debug`](https://github.com/Ghoti-io/runtime-debug) | Breakpoints and stepping, from editors such as VS Code |

</details>

### Defiant

Defiant is a self-hosted application framework built on the libraries above. Web is the first of several planned front ends. It is meant to keep working across upgrades, to lock no one in, and to be operable by AI.

**Early development; do not use.**

| Library | What it does |
| --- | --- |
| [`defiant-core`](https://github.com/Ghoti-io/defiant-core) | The heart of the framework: accounts, permissions, content, templates and modules |
| [`defiant-web`](https://github.com/Ghoti-io/defiant-web) | Serves a Defiant site over the web, including its admin pages |

<details>
<summary>Storage and testing</summary>

| Library | What it does |
| --- | --- |
| [`defiant-storage`](https://github.com/Ghoti-io/defiant-storage) | How Defiant stores content and its history, whichever database is behind it |
| [`defiant-storage-memory`](https://github.com/Ghoti-io/defiant-storage-memory) | Keeps everything in memory |
| [`defiant-storage-sqlite`](https://github.com/Ghoti-io/defiant-storage-sqlite) | Stores it in SQLite |
| [`defiant-storage-postgres`](https://github.com/Ghoti-io/defiant-storage-postgres) | Stores it in PostgreSQL |
| [`defiant-storage-sql`](https://github.com/Ghoti-io/defiant-storage-sql) | The part the SQL databases have in common |
| [`defiant-test`](https://github.com/Ghoti-io/defiant-test) | Checks that Defiant keeps its promises, such as keeping one site's data away from another's |
| [`vendor-sqlite`](https://github.com/Ghoti-io/vendor-sqlite) | SQLite itself, packaged to build with the rest. Not written by this project |

</details>

### Experiments

**Proof of concept. Do not use it for anything yet.**

| Library | What it does |
| --- | --- |
| [`cjelly`](https://github.com/Ghoti-io/cjelly) | A GUI library that draws its own windows with Vulkan. The demo runs on Linux |

## Puns

- "Ghoti" is pronounced "[Fish](https://en.wikipedia.org/wiki/Ghoti)".
  - I thought it was funny.
  - It takes the basics of English phonetics and uses them for its own purposes.  This project is written in C... you can definitely do unexpected things!
- ".io" (the suffix)
  - It has come to represent technology (input/output), but it actually stands for [Indian Ocean](https://en.wikipedia.org/wiki/.io).
  - "Fish" and "Indian Ocean"... "Ghoti.io".
- **C**, the programming language.
  - "C"... "sea"... the joke writes itself.
- Most libraries in this collection are named practically, but some fall victim to the silliness:
  - **Tang** (the scripting language in this project that I wanted to use for templating)
    - A common name for a type of [fish](https://en.wikipedia.org/w/index.php?title=Tang_(fish)&redirect=no).
    - "Tang"... "T - ang"... **T**-emplate l-**ANG**-uage.  It's a stretch, but it works.
    - `ctang` is the name of the library, naming the implementor (C) and the implementee (Tang).  Like "cpython".
  - **CJelly** A GUI library (the demo runs on Linux, with X11 and Vulkan)
    - A GUI ("gooey") Ghoti ("fish") in the .io ("Indian Ocean").  It's obviously a jellyfish.
    - `cjelly`... "[sea jelly](https://en.wikipedia.org/wiki/Jellyfish)"
    - I think I'm hilarious.

## License

Every library written here is LGPL-3.0-only. Each of those repositories carries `COPYING` (GPL-3.0) and `COPYING.LESSER` (LGPL-3.0), because LGPLv3 is written as a set of additional permissions on top of GPLv3. `vendor-sqlite` keeps SQLite's public-domain header.

**Contributions are not being accepted at this time.** That may change in the future.
