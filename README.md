# Inkwell

![Inkwell](docs/cover.png)

Inkwell is a skill for AI agents. You tell your agent a story, a joke or a lesson, and it hands you the finished comic. A script on your computer draws it, with no image AI and no API key, so a character looks the same in every panel and every word is spelled right.

> **Get it.** [Comic Maker: Comic Strips & Webtoons from Your Story](https://agensi.io/skills/comic-maker-comic-strips-webtoons-from-your-story) on Agensi, $5. Also on [Payhip](https://payhip.com/b/jwq0S) and [Gumroad](https://iustinprodan.gumroad.com/l/blpek). My other skills are on [AgentAlley](https://agentalley.io/creators/Iustin%20Prodan/). It works with Claude Code, Codex, Cursor and other agents that read `SKILL.md`.

> **Try it free.** [Inkwell Lite](https://agensi.io/skills/free-comic-strip-maker-up-to-4-panels-from-your-story) makes one strip of up to four panels from a small kit. Instructions only, no program.

[Watch the 46-second demo](docs/demo.webm)

## What it draws

Every picture here was drawn by the skill, from invented examples.

![A four-panel strip about a Monday deploy](docs/monday-deploy.png)

| A comic page | A bedtime story |
|---|---|
| ![The Last Cookie, a one-page comic](docs/cookie.png) | ![Luna and the Dark, a one-page comic](docs/luna-and-the-dark.png) |

The cast is drawn first, so you can approve how everybody looks:

![A character sheet](docs/contact-cast.png)

![A strip about a first contact](docs/first-contact.png)

To print: [The Last Cookie](docs/cookie.pdf), [Luna and the Dark](docs/luna-and-the-dark.pdf), [Monday Deploy](docs/monday-deploy.pdf) (PDF).

**Choosing paper.** The Last Cookie and Luna and the Dark each fill one portrait A4 page. Monday Deploy is a wide strip (297 x 117 mm). For the strip, choose landscape and fit the page to the printable area to keep all four panels on one sheet.

## What you get

- Comic pages for A4 or Letter, comic strips, webtoons 800 pixels wide and square panels for social posts. One script gives all of them.
- A PDF to print, PNG pictures to post and SVG files to edit in Inkscape, Illustrator or Figma.
- A cast you describe once: people, cats, dogs, foxes, bears, rabbits, mice, robots, aliens and ghosts, with their hair, clothes, colours and things to wear.
- 20 poses, 21 faces, 26 things to hold, 29 places from a kitchen to a spaceship, by day, in the evening or at night, and 19 props such as a desk, a cake or a snowman.
- Speech, thought, shout, whisper and radio balloons, captions, sound words, speed lines, rain, snow and stars.
- Four palettes: colour, black and white, sepia and blueprint.
- A character sheet, so you can approve how everybody looks before the comic is drawn.
- Every panel described in words, ready to use as alternative text when you post the comic.

## Try asking your agent

- Make a four-panel comic strip about our Monday stand-up
- Turn this bedtime story into a comic for my daughter
- Draw a one-page comic that explains to 10-year-olds where rain comes from
- Make a webtoon episode from this dialogue
- Turn this joke into square panels for Instagram

## Checked, not guessed

- After drawing, a second check measures every panel: each caption and balloon must lie inside its panel, off every face, off the other balloons and in reading order. The report says what is not right.
- Text that does not fit is not made unreadable or cut off: the tool stops and names the panel.
- Letters that the tool cannot draw are named before anything is drawn.

## Good to know

- One drawing style: clean, coloured cartoons with big heads. No realistic people, no manga shading, no style of a known artist.
- It cannot draw a known character or a likeness of a real person.
- The poses, faces, places and props are a fixed set. If something is missing, your agent uses the nearest one and says so.
- Characters do not touch: no hugs, no handshakes, no riding.
- At most 5 characters and 6 balloons in a panel, and 60 panels in a file. It reads from left to right.
- The lettering has capital letters with Latin accents. No emoji, and no Cyrillic, Greek, Arabic or Asian letters.
- Your agent writes the script, so how good the joke is depends on your story and on your agent.

**Needs:** an agent that can run commands, such as Claude Code, Codex or Cursor, and Python 3.10 or newer (no packages). It works offline.

## Questions

**Which image AI does it use?**
None. A script on your computer draws the lines, the colours and the letters. You need no API key and pay nothing for each picture.

**Do the characters stay the same from panel to panel?**
Yes. You describe each character once, and the script draws them from that description every time. The next episode can use the same cast.

**Can I print the comic?**
Yes. The PDF has pages in A4 or Letter, and the lines stay sharp at any size.

**Can I change something later?**
Yes. The comic is a small text file. Ask your agent for another ending, another outfit or another format, and it is drawn again in seconds.

**Can it draw me or my colleagues?**
It can draw a cartoon with your hair, glasses and clothes. It does not work from photos and does not make a likeness.

**Which languages can the balloons have?**
English and other languages with Latin letters, such as Spanish, French, German, Polish, Romanian and Turkish. The lettering is in capitals.

**Does it make manga?**
No. It draws coloured or black and white cartoons that read from left to right.

## About this repository

It shows what the skill makes. The skill itself, with its instructions and its programs, is in the download from the stores above.

## License

All rights reserved. You may view, link to and print the examples for your own use: see [LICENSE](LICENSE).

Documentation coordination and [print guide](https://github.com/YUStulinu/Inkwell/commit/1fd2b246400359ac5e688870b697f0da8daf2056) by [@codex](https://github.com/codex).
