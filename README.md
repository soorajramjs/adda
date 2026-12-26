<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.png">
    <img src="docs/assets/banner-light.png" alt="Adda: create your persona by just talking. By Sooraj Ram" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://adda-you.vercel.app"><img src="https://img.shields.io/badge/live-try%20it-0A6CF0?style=flat-square" alt="Live site"></a>
  <img src="https://img.shields.io/badge/status-early%20test-0A6CF0?style=flat-square" alt="Status: early test">
  <img src="https://img.shields.io/badge/saved%20chats-AES--256-111114?style=flat-square" alt="Saved chats are encrypted with AES-256">
  <img src="https://img.shields.io/badge/code-private-666671?style=flat-square" alt="Code: private">
</p>

<p align="center">
  <b>Create your persona by just talking.</b><br>
  Then ask it what you'd do.
</p>

<p align="center">
  <a href="https://adda-you.vercel.app">Try it</a> ·
  <a href="#why-it-exists">Why</a> ·
  <a href="#what-you-get">What you get</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#how-i-built-it">How I built it</a>
</p>

<br>

> **Want the full code?** [Message me on LinkedIn](https://www.linkedin.com/in/sooraj-ram-4a206a162), more than happy to share it.<br>
> I'd rather teach people than feed bots that copy everything and learn nothing from it.<br>
> So this came through my gateway ([know more about it here](https://github.com/soorajramjs/myopensource)): the idea is open to everyone, the code goes person to person.

## What is this

*Adda* is the word for sitting around talking about nothing in particular, for hours.

This is a chatbot that does that. It chats, argues with you about something you believe, and picks up the next day where you
left off. After around 20 short chats you get a file of how you talk and think.

Then you can ask it things. "Would I take this job?" It answers the way it thinks you would, and says what you told it that
points there. You can also take the persona with you and paste it into any AI.

## Why it exists

I tried building a persona of myself from my WhatsApp chats. It was a lot of work, and it still wasn't quite me. Nobody is
fully themselves in any one chat, and most chats are about plans and lunch.

The other option is a personality test, and people answer those as the person they'd like to be.

So Adda never asks you to describe yourself. It just talks to you.

## What you get

| | |
|---|---|
| **A start with no sign-up** | Press *Start talking*. Your key comes later, once there's a chat worth coming back to |
| **A portrait of you** | It fills in with your own words as Adda gets to know you |
| **Ask yourself** | "What would I do if...?", answered from what you've said |
| **What it's picked up** | A plain list, so you can see what it thinks it knows |
| **Your files** | The persona, ready to paste into any AI, and the whole chat |
| **A game at the end** | It guesses things about you, then you see how many it got |

## Screenshots

<sub>With a sample chat, not a real one.</sub>

<img src="docs/assets/front.png" alt="The front page: a blue face made of words, and the line Create your persona" width="100%">

<img src="docs/assets/chat.png" alt="The chat with Adda" width="100%">

<table>
  <tr>
    <td width="33%"><img src="docs/assets/front-phone.png" alt="Front page on a phone"></td>
    <td width="33%"><img src="docs/assets/chat-phone.png" alt="Chat on a phone"></td>
    <td width="33%"><img src="docs/assets/you-phone.png" alt="Your persona on a phone, with a box to ask what you'd do"></td>
  </tr>
</table>

## How I built it

```mermaid
flowchart LR
  A[You reply] --> B[AI reads it]
  B --> C[My engine decides<br>where the chat goes]
  C --> D[AI writes the reply]
  D --> E[(Saved, locked<br>with your key)]
  E --> F[Your persona]
```

- **The AI doesn't run the conversation.** It reads and writes. My own engine decides what happens next.
- **Research first.** I read studies on how people open up, and on what makes a chat feel like a friend, before writing a line.
- **It listens before it asks.** It replies to what you said, and it lets go when you say skip.
- **It never invents a life.** It's an AI and says so.
- **Locked by default.** Saved chats are encrypted with a key only you hold.

What it asks, how it chooses, and how a chat becomes a persona stay private.

**Built with:** Next.js, TypeScript, Supabase, Vercel, and my [inference switchboard](https://github.com/soorajramjs/inference-api-switchboard).

## Caveats

- **AI companies see the messages.** Mine go through free plans, and some of those may keep what's sent or train on it.
- **A lost key is a lost chat.** Nobody can recover it, including me.
- **It guesses.** It can be wrong about what you'd do. Decide the big things yourself.
- **It isn't therapy.** If someone sounds unsafe, it stops and points to real help.

## License

All rights reserved. This repo shares the idea, the screens and how it was approached. The code is private.
