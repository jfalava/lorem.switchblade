# Lorem Ipsum for Switchblade

A [Switchblade](https://anoma.ly/switchblade/) plugin, written in [Blood](https://blood-lang.org), that generates placeholder text. Results go to the clipboard, except AI text, which opens in Switchblade first.

This is an experiment: Blood is pre-alpha, and so is this.

## Install

```sh
switchblade ext install github:jfalava/lorem.switchblade
```

## Usage

Search for `lorem` in Switchblade to see every command. Press Tab on a command to type an optional argument; without a number, you get one.

| Command | Argument | Result |
| --- | --- | --- |
| Generate Words | how many (optional, up to 1000) | random lowercase words |
| Generate Sentences | how many (optional, up to 500) | sentences of 4 to 16 words |
| Generate Paragraphs | how many (optional, up to 100) | paragraphs of 4 to 8 sentences |
| Generate HTML | | a short document with a heading, paragraphs, and sometimes lists and quotes |
| Generate Markdown | | the same kind of document in Markdown |
| Generate with AI | a topic (optional) | two to five paragraphs about that topic, to copy or paste |

Switchblade limits how much work a plugin can do at once, and the maximums stay inside that budget.

Generate with AI uses the same [OpenCode](https://opencode.ai/) 2 server as Switchblade's Ask AI; OpenCode 1 rejects the request. All other commands work offline.

## Build

You need git, the pinned [Blood](https://blood-lang.org) toolchain (see `scripts/plugin.sh`), Clang 16 or later, and `wasm-ld` (from LLD). Native tests on non-Windows AArch64 hosts need Clang 18 or later (Apple Clang 17 or later on macOS).

```sh
scripts/plugin.sh test
scripts/plugin.sh build
switchblade ext install .
```

The script downloads a pinned Switchblade checkout into `.build/` for its plugin library and build script, and defaults to the Blood toolchain pinned in `scripts/plugin.sh` under `~/.blood/toolchains/` unless `SWITCHBLADE_BLOOD` is set.

## License

[MIT](LICENSE).
