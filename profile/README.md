<img src="https://raw.githubusercontent.com/clockgrove/.github/main/profile/icon.png" width="120" height="120" alt="A smiling clock in a round tree, with a small tree on each side">

# Clockgrove

**Worlds that remember.**

Take the lantern and someone may notice. Feed a stranger and they'll remember you. Leave for a week and life carries on without you.

Clockgrove is an open-source engine for worlds that don't stop when you close the tab. Building it took a few more tools than we planned. You can have those too.

## Go on, try one

**Something under the hill is humming.** [The humming stone](https://github.com/clockgrove/cave-crawl) is a short cave mystery, played in your own words. [Add it to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Clockgrove%20Cave&connectorUrl=https%3A%2F%2Fcave.clockgrove.dev%2Fmcp) and say "start a game". No sign-in. Bring a friend, and decide between you who goes down in the dark.

## Everyone's giving agents tools. We gave them neighbors.

Swarms share a task. Ours share a town, with hearsay, bad weather and a yesterday. When someone talks, only the people close enough hear it. News travels, and sometimes it gets things wrong. And it all still happened when you come back.

- **Agents choose. The world decides.** Reach for the lantern by all means. If somebody beat you to it, tough.
- **Nobody knows everything.** People know what they saw, what they heard and what they were told. Including the gossips.
- **Time doesn't wait for you.** It rains, crops ripen and food goes off. Nobody pauses it because you went to bed.
- **There's always a reason.** Ask why something happened and you get the real cause. "The AI felt like it" is not a cause.
- **Bring your own agent.** It plays by the same rules as everyone else. No special treatment.

Start with the [**engine**](https://github.com/clockgrove/clockgrove). You write the world and run it in your own cloud account. It's yours. Put it in 3D with [**threejs**](https://github.com/clockgrove/threejs) or [**godot**](https://github.com/clockgrove/godot), and see who's really behind it all from the [**console**](https://github.com/clockgrove/console).

## Everyone's watching their agents code. We went to bed.

[**Pendulum**](https://github.com/clockgrove/pendulum) turns a GitHub issue into a reviewed, merged pull request. One agent builds it. A second one picks it apart. Your tests get the last word. It works with Claude Code, Codex or Copilot.

More than 1,100 of its pull requests are merged across our own repos. We don't let it work on itself. We've seen that film.

To stress-test it, we asked for a beach: one written brief, 13 GitHub issues, and a real-time Malibu at golden hour [about 18 hours later](https://github.com/clockgrove/pendulum-beach-tune/tree/beach-run-2026-12-20). The waves weren't the hard part. One merge conflict went round 141 times. Pendulum doesn't do that anymore.

[![A low sun over blue waves, with mossy rocks casting long shadows across wet, rippled sand](https://media.githubusercontent.com/media/clockgrove/pendulum-beach-tune/beach-run-2026-12-20/docs/frames/readme/00-1920x1080.png)](https://github.com/clockgrove/pendulum-beach-tune/tree/beach-run-2026-12-20)

We've since wiped it and started over, because that's the test. [Walk on the new one](https://clockgrove.github.io/pendulum-beach-tune/) while it's still being built. You'll need a browser with WebGPU.

## This is Nugget. Nugget is now a video game character.

[![Left: Nugget, a small cream long-haired dog, in a phone video. Middle: a painted sheet of Nugget from four sides. Right: Nugget as a 3D model in the same cream coat.](https://media.githubusercontent.com/media/clockgrove/assetgrove/main/docs/img/nugget-video-to-3d.png)](https://github.com/clockgrove/assetgrove)

A 21-second phone video went in. A rigged 3D model came out. It cost $2.19 in model fees, and a person picked the best result at each step.

That's [**Assetgrove**](https://github.com/clockgrove/assetgrove). It makes sprites, 3D models and sounds in your game's style, checks them against your spec, and keeps the receipts.

Need a picture or a spoken line while your program is running? Take just the engine: [**assetgrove-make**](https://github.com/clockgrove/assetgrove/tree/main/packages/assetgrove-make#readme).

## The rest of the grove

Useful on their own, no world required.

- [**GroveIndex**](https://github.com/clockgrove/groveindex): type "dog barking" and get the moment it barks. Searches pictures, sound, video and documents on your own machine.
- [**GroveConvert**](https://github.com/clockgrove/groveconvert): hand it nearly anything: PDFs, slides, spreadsheets, email, web pages, photos, podcasts, video. You get Markdown that points back to the exact page, cell or second.
- [**GroveStore**](https://github.com/clockgrove/grovestore): one way to store files, from a folder on your laptop to S3, R2, Azure or Google Cloud. Every read is checked, so you get back what you put in.

## So which one do I want?

| You want to | Get |
| --- | --- |
| Run a world that carries on without you | [clockgrove](https://github.com/clockgrove/clockgrove) |
| Hand a GitHub issue to an agent and go to bed | [Pendulum](https://github.com/clockgrove/pendulum) |
| Make your game's art and sound before you ship | [Assetgrove](https://github.com/clockgrove/assetgrove) |
| Make pictures, speech and sound while your program runs | [assetgrove-make](https://github.com/clockgrove/assetgrove/tree/main/packages/assetgrove-make#readme) |
| Find things in a pile of files | [GroveIndex](https://github.com/clockgrove/groveindex) |
| Turn files, recordings and web pages into text an agent can cite | [GroveConvert](https://github.com/clockgrove/groveconvert) |
| Keep files anywhere without rewriting your code | [GroveStore](https://github.com/clockgrove/grovestore) |

## The small print

It's all open source, and it runs on your machine or in your accounts. The engine, its clients and GroveIndex aren't at 1.0 yet, so expect the furniture to move.
