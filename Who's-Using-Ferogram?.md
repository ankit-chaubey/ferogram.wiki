### Who's Using Ferogram?

It's always nice to see what people are building with Ferogram! Here are some projects using it in different ways, from music streaming and AI integrations to Telegram calls and automation.

Projects using Ferogram

1. [SoundGrammy](https://github.com/rastuhacode/soundgrammy) [#1](https://github.com/ankit-chaubey/ferogram/issues/2#issuecomment-5314464058)

SoundGrammy uses Ferogram for its Telegram integration, especially its native MTProto proxy support. The developer also migrated authorization and music-streaming API layers from gramme.rs and found the process pretty straightforward.

2. [Peerless Server](https://github.com/Hitarashi/peerless-server) [#2](https://github.com/ankit-chaubey/ferogram/issues/2#issuecomment-5889709362)

Peerless Server is a lossless music ripping and streaming engine for Apple Music and Qobuz. It uses Ferogram as its transport layer to fetch media chunks from Telegram and serve them through HTTP streaming.

3. [PBX Bridge](https://github.com/VazLabs/pbx-bridge)

PBX Bridge connects Asterisk PBX systems with Telegram, allowing users to call Telegram contacts directly from their IP phones. It uses Ferogram for Telegram communication and TgCalls for voice calls.

4. [Telegram Personal MCP](https://github.com/Stranmor/telegram-personal-mcp)

Telegram Personal MCP connects AI agents to personal Telegram accounts through the Model Context Protocol. It uses Ferogram for MTProto communication, making Telegram functionality accessible through AI tools.

5. [TgCalls](https://github.com/ankit-chaubey/tgcalls)

TgCalls is a Rust library for Telegram voice and video calls, built on top of Ferogram and NTgCalls. It makes joining group calls, handling P2P calls, and streaming audio or video easier for developers.

6. [TgExport](https://github.com/ankit-chaubey/tgexport)

TgExport is a command-line tool for exporting Telegram account data, chats, and media. It uses Ferogram and Telegram's takeout functionality to make exporting data in JSON and HTML formats easier.

7. [Ferogram Python](https://github.com/ankit-chaubey/ferogram-py)

Ferogram Python brings Ferogram's Rust-powered MTProto implementation to Python developers. It provides a familiar Python interface while keeping the heavy networking and protocol work in Rust.

---

Are you using Ferogram?

Built something with Ferogram? We'd love to feature it here!

Just drop a comment on [Issue #2](https://github.com/ankit-chaubey/ferogram/issues/2) with your project link and a short description of how you're using Ferogram.

That's all! We'll check it out and add it to this page so others can discover what the community is building.

Have something to share? We'd love to see it! ❤️