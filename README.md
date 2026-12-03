# Love2D Demo

A small program written in Lua for [LÖVE](https://love2d.org): the title
"Teletype Games" in the middle of the window. It is the demo of the WarpEngine `love`
platform, and it is in the catalog as `love2ddemo`.

## Build

```sh
love .          # runs it, with LÖVE installed
make love       # the .love package into dist/
make web        # the browser build (love.js) into dist/web/
```

`make binaries VERSION=x.y.z` packs the Windows, macOS and Linux builds. The CI
(`.woodpecker.yaml`, `platform: love`) builds them; a version tag releases them.

## License

MIT, see `LICENSE`.
