# mide-ext-typescript

TypeScript: coloring, the language server and format. A [mide](https://github.com/briar-systems/mide) extension.

It may start: typescript-language-server, prettier. mide names these when it asks before installing.

## Installing

From the Extensions panel in mide (`Extensions: Show`).

## Checking

`test/` holds coloring samples. Beside each sample, its `.paint` file puts a letter under every byte for the class it is colored as. `mide ext paint . test/<sample>` must print the same.

## License

MIT, see `LICENSE`.
