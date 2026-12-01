![Alteria — Another life. Another story.](readme-en-1200x400.png)

[Русский](README.md) | **English**

# Alteria

**An AI-powered roleplaying sandbox inspired by Status AI, built around a Twitter-style social network.**

**Status:** Pre-Alpha · In active development  
**Language:** Russian · English localization is planned

**[Join the Alteria community on Telegram (currently Russian-speaking)](https://t.me/Alteria_AI)**

## About the project

Miss Status AI? The chaotic discussions in your feed, unexpected plot twists, hilarious random commenters, and the chance to become part of your favorite fictional universe?

Alteria is an independent, non-commercial project that aims to build on the familiar Status AI experience: improve long-term memory, give players more control over the writing and roleplay, let them choose their own AI models, and make the cost of playing transparent.

Alteria is designed to bring three modes of play into one shared story: a Twitter-style social network, private messages, and freeform narrative roleplay. The social feed, story events, and editable long-term memory are already working; the other modes are still being developed.

## Key features

*The screenshots below show actual gameplay in a Honkai: Star Rail fan setting from the current pre-alpha build. The interface and gameplay text are in Russian. The UI is not final.*

### 💬 Your own Twitter in your favorite universe

- Posts, likes, comment threads, profiles, avatars, and @mentions.
- Independent posts from AI characters and conversations between them.
- A lively cast of randomly generated accounts tailored to the setting and current location. Familiar commenters can return and continue interacting under the same usernames.
- News and gossip accounts that react to events and spread rumors.
- Temporarily disable characters from automatic generation without losing their history.

Create original worlds or play in your favorite fandoms. Characters can argue, scheme, and stir up trouble without your character being directly involved.

![Social feed: a post by Dan Heng and a rumor from the world gossip account](screenshots/feed.webp)

*An independent character post and a gossip account reacting to events in the world.*

![A discussion under Stelle's post, featuring Dan Heng, March 7, and Sampo](screenshots/discussion.png)

*Stelle finds a man in a snowdrift and decides to keep him. The AI characters reply to each other as well as to the player.*

![Sampo's post and comments from randomly generated accounts](screenshots/npc-post.png)

*An NPC's own post, with reactions from familiar characters and setting-specific random commenters.*

### 🧠 Long-term memory you can control

If the AI forgets an important event or gets it wrong, you don't have to keep reminding it in new messages. In Alteria, you can open the memory itself and correct it.

- Automatic summaries of older public events, with the original history preserved.
- Adjustable amount of recent history sent to the model.
- Create, edit, and pin memories manually.
- View original sources, distinguish facts from rumors, and specify who has access to information in the game.
- Exclude irrelevant information from future context without deleting the original records.

Memory management helps keep the story consistent and can reduce the cost of sending context to the AI. Manual memory editing uses no API tokens. Automatic public-history summaries are generated as part of regular gameplay requests, without an additional API call.

<p align="center">
  <a href="screenshots/memory.jpg"><img src="screenshots/memory.jpg" width="45%" alt="Long-term memory entries and available actions"></a>
  <a href="screenshots/memory-edit.jpg"><img src="screenshots/memory-edit.jpg" width="45%" alt="Editing a memory and its associated characters"></a>
</p>

*Left: saved memories and available actions. Right: editing another memory entry. Click an image to view it at full size.*

### ✍️ Full control over roleplay presets

Alteria lets you edit more than just character cards. You can customize the creative prompts that guide AI behavior in different gameplay situations.

Adjust the style of posts and comments, the behavior of random commenters, humor, conflict, news and gossip, story event generation, and the way long-term memories are written.

Edit the default presets, create your own, and use different settings for different worlds. You don't have to settle for a single roleplay style chosen by the developer.

<p align="center">
  <a href="screenshots/presets.jpg"><img src="screenshots/presets.jpg" width="45%" alt="List of customizable world prompts"></a>
  <a href="screenshots/presets-edit.jpg"><img src="screenshots/presets-edit.jpg" width="45%" alt="Editable prompts for comments and random accounts"></a>
</p>

*Individual prompt categories and editable instructions for comments and random accounts.*

### 💰 Pay for AI usage, not access to the game

Alteria is being developed as a free application with no mandatory subscription, advertising, in-game currency, or additional markup on AI generation.

- Bring your own API keys and choose your model and provider.
- Support for Google Gemini and OpenAI-compatible APIs.
- Basic input/output token tracking and request cost information where supplied by the provider.
- Control over context size and long-term memory.
- No background AI generation while you are not playing.

You pay for AI usage according to your chosen provider's rates. If a model isn't worth its price, you can switch without abandoning your story. You decide how much to spend and what level of roleplay quality you want. The spending interface and separate cost tracking for different gameplay modes are still being developed.

### 🎲 What if? — story event generator

The game offers five possible story events based on the current situation. Develop a premise you like, request new alternatives, ignore them all, or write your own event.

Unaccepted suggestions never become canon. Completed events become part of the world's history and can trigger reactions from characters, random accounts, and news or gossip accounts.

<p align="center">
  <a href="screenshots/event-proposal.jpg"><img src="screenshots/event-proposal.jpg" width="45%" alt="Proposed story event with player continuation and visibility settings"></a>
  <a href="screenshots/event-completed.jpg"><img src="screenshots/event-completed.jpg" width="45%" alt="Completed story event in the feed with the player's continuation"></a>
</p>

*Left: a proposed event that is not yet canon. Right: a different, completed event with the player's own continuation.*

[Another example of a story premise](screenshots/event-adventure.jpg)

### 💾 Save and transfer your stories

Game data is stored locally. Keep multiple independent playthroughs, preserve their history, and export or import worlds.

Alteria runs in a web browser. Local use has been tested on Windows. You can also play on a mobile device connected to the same home network while the server is running on your computer.

## In development

### 📱 Cost-efficient private messages (DMs)

Why use an expensive model and the context of an entire fictional world for a short conversation with one character?

Basic private chat already exists. The expanded messaging mode is being developed with:

- A separate AI connection: model, provider, and API key.
- A smaller, independently configurable conversation context.
- Full message history, manually created private memories, and on-demand summaries.
- Separate cost tracking for messages and summaries.

The goal is to let you use a more capable model for complex social and story interactions, and a cheaper or free model (where a suitable plan is available) for everyday messages.

### 📖 Freeform narrative roleplay

Full narrative scenes with one or more characters are planned, with editable dialogue, alternative responses, and preservation of the original text. Scene outcomes confirmed by the player will become part of the shared world history.

### 🔞 Mature roleplay and creative freedom

Support for mature content (NSFW) and expanded creative presets is planned, including erotica, dark fantasy, horror, violent conflicts, and other stories for adult audiences.

The content that can actually be generated depends on the selected model, its restrictions, and the API provider.

### Other plans

- Expanded relationship mechanics: dynamic relationship statuses, inner thoughts, and character reactions to player actions.
- Improved private memory and separation of character knowledge across gameplay modes.
- Online lookup of fandom canon and lore.
- Further optimization of costs and context for long playthroughs.
- UI improvements and English localization.

## When can I play?

Alteria is currently in pre-alpha. A working prototype is being tested in actual roleplaying sessions, but no public build is available yet.

The plan is to distribute the application for free and publish its source code on GitHub. External AI usage may incur provider charges. No date has been set for the first public release.

## Join the community!

Alteria is made by a text roleplay enthusiast, for text roleplay enthusiasts.

Have you played Status AI or used Character.AI, SillyTavern, or other roleplay applications? What features were you missing? What would you like to change?

You can help shape the project at this early stage. Our Telegram community is a place to follow development, discuss gameplay mechanics, and share ideas and experiences. No programming knowledge is required.

The community currently communicates in Russian. English localization is planned, and this English project page is provided for international readers.

**[Join the Alteria community on Telegram](https://t.me/Alteria_AI)**

If you are interested in the project, star this repository to bookmark it for later.

---

Alteria is an independent project inspired by Status AI. It is not an official sequel and is not affiliated with the developers of Status AI.

*Another life. Another story.*
