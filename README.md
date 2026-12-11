# Bias meets AI

One-minute videos on how cognitive biases shape the way we work with AI, with a longer write-up for each episode.

**Watch and read:** https://kgrd.github.io/bias_meets_ai/

| # | Episode | Topic | Page | Files |
|---|---|---|---|---|
| 1 | Why did the AI say yes? | Bias from three sides: the model, the user, the team | [Watch and read](https://kgrd.github.io/bias_meets_ai/episodes/01-cognitive-biases-and-ai/) | [folder](docs/episodes/01-cognitive-biases-and-ai/) |
| 2 | Automation bias | Commission and omission errors | Coming soon | |
| 3 | Confirmation bias | The prompt that only hears yes | Coming soon | |

## Repository layout

```
docs/                      GitHub Pages site (Jekyll)
  index.md                 series home page
  episodes/NN-slug/
    index.md               episode write-up (also the page on the site)
    video.mp4              the episode, 1080×1080, captions burned in
    poster.jpg             thumbnail
    script.md              narration and scene list
  _layouts/, assets/       site layout and styles
```

Each episode's write-up lives in one Markdown file. GitHub shows it in the repository, and GitHub Pages turns the same file into a page with the video player.

## Credits and license

Text and videos are licensed under [CC BY 4.0](LICENSE.md). Narration is synthetic (text-to-speech). Maya and the examples are illustrative; numbers shown on screen are not real data. Research cited in the write-ups belongs to its authors and is linked at its source.
