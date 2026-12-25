# The Gospel of Lilith and Eve: A Gnostic Gospel

The narrated audiobook site for the book by Katy Lynn Thomas of Avalon. It uses the same page, player and narrator voice as The Bonobo Code.

- [`book/chapters/`](book/chapters/): the book text, one file per chapter. This is the source for the site and the audio.
- [`docs/`](docs/): the site (`index.html`), cover and chapter audio (`audio/`).
- [`scripts/`](scripts/): the tools that build the site and the audio.

## Chapter files

Name them in order: `00-prologue.md`, `01-chapter-name.md`, up to `14-chapter-name.md`. The first line is the title, after a `#`. Verses start with their number:

```
# Chapter 1: Title

1. First verse.

2. Second verse.
```

Verse numbers show on the page and are not read aloud.

## Making the audio and publishing

1. The audio remakes itself when a chapter file changes. To run it by hand: **Actions → Remake chapter audio → Run workflow.** Leave the chapter box empty for the whole book, or enter one number to redo one chapter. This also rebuilds the page.
2. GitHub Pages publishes this repo by itself, so **every saved change goes live**, usually within a minute or two. The automatic audio run is the exception: if new audio doesn't appear, save any small change to publish it.

The site is at https://lezkt1811-maker.github.io/Gospel_Audiobook/

The narrator is the `af_heart` voice from [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) (Apache 2.0), at 0.93 speed.
