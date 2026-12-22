# Khan-Dema
c++ top down space shooter, requiring the irrlict engine

## Play in your web browser

You need Python 3.7 or newer, git, GNU make and [Emscripten](https://emscripten.org/docs/getting_started/downloads.html) (the port was made with 5.0.7, on Linux). Set `EMSDK` if emsdk is not in your home folder. The browser changes are in `web_build/browser.patch`, and are applied to a copy. The first build downloads the Irrlicht and TinyXML source from GitHub, so it needs an internet connection.

```sh
python3 play_local.py
```

Your browser opens the game. Press Ctrl+C in the terminal to stop it. The first run builds the browser version into `web/`. Later runs start straight away.

**Controls:** N starts. WASD or arrow keys move. Z or left-click shoots. R toggles asteroids. B changes the background.

To build the browser version again, run `make web`. `make play` does the same as `play_local.py`. To use another port, add `--port 9000`.
