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
2. **Actions → Deploy static content to Pages → Run workflow.** This is what puts the site live. The first time, set **Settings → Pages → Source** to **GitHub Actions**.

Saving changes to this repo does not publish the site, but the repo is public, so anyone can read files saved here.

The narrator is the `af_heart` voice from [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) (Apache 2.0), at 0.93 speed.
