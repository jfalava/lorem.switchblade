# Lorem Ipsum for Switchblade

A [Switchblade](https://anoma.ly/switchblade/) plugin, written in [Blood](https://blood-lang.org/), that generates placeholder text. Search for `lorem` to see every command. Results go to the clipboard, except AI text, which opens in Switchblade first.

| Command | Type | Result |
| --- | --- | --- |
| Generate Words | how many (optional, up to 1000) | random lowercase words |
| Generate Sentences | how many (optional, up to 500) | sentences of 4 to 16 words |
| Generate Paragraphs | how many (optional, up to 100) | paragraphs of 4 to 8 sentences |
| Generate HTML | | a short document with a heading, paragraphs, and sometimes lists and quotes |
| Generate Markdown | | the same kind of document in Markdown |
| Generate with AI | a topic (optional) | two to five paragraphs about that topic, to copy or paste |

Press Tab on a command to type its argument. Without a number, you get one.

Switchblade limits how much work a plugin can do at once, and the maximums stay inside that budget.

Generate with AI uses the same [OpenCode](https://opencode.ai/) 2 server as Switchblade's Ask AI; OpenCode 1 rejects the request. The other commands work offline.

## Install

```sh
switchblade ext install github:jfalava/lorem.switchblade
```

## Build from source

You need git, Clang 16 or later, `wasm-ld` (from LLD) and [Blood](https://github.com/anomalyco/blood#get-started) 0.0.30. Blood requires Clang 18+ (or Apple Clang 17+) for non-Windows AArch64 targets, such as native tests on arm64 hosts; the wasm32 plugin build keeps the Clang 16 floor.

```sh
scripts/plugin.sh test
scripts/plugin.sh build
switchblade ext install .
```

The script downloads a pinned Switchblade checkout into `.build/` for its plugin library and build script.

## License

[MIT](LICENSE)
