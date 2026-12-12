# Spin-the-wheel dress-up

A storybook dress-up game for one player on a computer. Two girls need better clothes, and a pink-and-blue wheel with a spinning arrow decides the color of each girl's hair, gown top, gown skirt and high heels before they go to a royal ball.

The story and every design decision came from a seven-year-old, who typed them into Claude Code herself; Claude wrote the code. The blog post [My seven-year-old designed a video game, misspellings and all](https://andrewbrook.dev/writing/spin-the-wheel-dress-up/) tells how it was made.

Play it at https://spin-dress-up-game.web.app (unlisted: anyone with the link can play, and search engines are asked not to list it).

The game is one static page, `public/index.html`, with no build step, no accounts, no AI, no saved data and no network calls. Open it in a browser to play locally.

## Deploy

Firebase Hosting only, on the project `spin-dress-up-game` (no billing, no database). Only the `public/` folder is served, so the journal and docs stay off the web. Run the deploy from this folder:

```bash
cd ~/dev/spin-dress-up && firebase deploy --only hosting --project spin-dress-up-game
```

Then check that `https://spin-dress-up-game.web.app/` serves the new page and that `/favicon.svg` returns 200.

The story and the decisions behind it are in [docs/idea.md](docs/idea.md), and the work log is in [JOURNAL.md](JOURNAL.md).

## License

The code is licensed under the [Apache License 2.0](LICENSE). The story, pictures and documentation are licensed under [CC BY 4.0](LICENSE-CC-BY-4.0).
