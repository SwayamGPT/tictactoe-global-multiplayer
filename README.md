# Tic Tac Toe: Tournament Edition

Multiplayer Tic Tac Toe in C++17 with [SFML](https://www.sfml-dev.org/). Four players join a server, which pairs them up, checks every move and keeps score. The client also has offline modes.

## Structure

| Path | What it is |
|---|---|
| `TicTacToe_Client/` | The game: play the AI, play locally, or join a tournament |
| `TicTacToe_Server/` | The tournament server, which has no window |
| `server.cpp`, `CMakeLists.txt` | A second copy of the server |
| `tictactoe.cpp` | An older client. Use the one in `TicTacToe_Client/` |

## Requirements

A C++17 compiler and SFML 2.5 or 2.6. SFML 3 does not work. On Debian or Ubuntu:

```bash
sudo apt install g++ cmake libsfml-dev
```

## Run the server

```bash
cd TicTacToe_Server
cmake -B build -S .
cmake --build build
./build/Server
```

It listens on TCP port 53000. For players outside your network, open or forward that port.

## Run the client

**Linux.** Compile directly, because the client's `CMakeLists.txt` covers only Windows and macOS:

```bash
cd TicTacToe_Client
g++ -std=c++17 tictactoe.cpp -o tictactoe -lsfml-graphics -lsfml-window -lsfml-system -lsfml-network -lsfml-audio
./tictactoe
```

**Windows.** Set `SFML_DIR` to the folder that holds `SFMLConfig.cmake`:

```powershell
cd TicTacToe_Client
cmake -B build -S . -DSFML_DIR="C:\SFML\SFML-2.6.2\lib\cmake\SFML"
cmake --build build --config Release
```

Copy the SFML DLLs and `LiberationSans-Regular.ttf` next to the built `TicTacToe.exe`.

**macOS.** Install SFML 2, then run `cmake -B build -S .` and `cmake --build build` in `TicTacToe_Client`.

## How a tournament works

1. Each player chooses **Join Tournament**, then enters the server's IP address and a name.
2. When the fourth player joins, the server starts two matches: first against second, and third against fourth.
3. A win is worth 3 points and a draw 1.

## Current limits

- Only the first round is built. There is no final and no standings screen yet.
- The server takes no new players after the tournament starts. Restart it for another one.
- Connections are not encrypted, and players are not verified.

## Font

The game uses Liberation Sans, which has its own license in `LiberationSans-LICENSE.txt`.

## License

Copyright (c) Swayam Gupta. Source-available and free to use for any purpose. You may change your own copy and send pull requests, but you may not copy the code into another project or use it to build a clone. See [LICENSE](LICENSE) for the full terms.
