# Taiwan Banqi · game-chinese-chess

[繁體中文](README.md)

**Open [index.html](index.html) in a browser.** No installation, network connection, server or build step is required. To share the game, copy just this file. If downloading from a code hosting site, save the raw HTML first. The interface is in Traditional Chinese.

## Play

1. Choose 單人 (solo) against 初學 (Beginner), 普通 (Normal) or 高手 (Expert), or 雙人 to take turns on one device. In solo mode you go first.
2. Tap any face-down piece. Its color belongs to the first player. Each turn, reveal one piece or select a friendly face-up piece and tap a marked destination.
3. Move one square horizontally or vertically. Pieces capture equal or lower ranks: general, advisor, elephant, chariot, horse, cannon, soldier. Soldiers can capture generals, but not vice versa. Cannons capture only by jumping exactly one piece, face up or down, in a straight line to any revealed enemy. See 玩法 for the Chinese piece names.
4. Win by taking all opposing pieces or leaving the opponent unable to act. Sixty consecutive turns without a reveal or capture end in a draw.

**悔棋 (Undo)** reverses one move in two-player mode. In solo mode it restores your previous turn, including undoing or cancelling the AI reply. Undo repeatedly if needed. After a game, select 查看棋盤 (View board) to undo. Starting a new game clears the history.

## Customize

Open 設定 (Settings). Pick the ink landscape, anime-style cherry blossoms or outer space (星際宇宙) first, then customize the board, piece backs and both sides’ lettering. Press 儲存設定 to save. The speaker toggles sound. Black pieces also have a dashed inner ring.

Reopen the same file in the same browser profile. Preferences are stored locally, not in the HTML. Games do not resume. Private windows, clearing storage, moving the file or restrictions on `file://` storage may prevent preferences from carrying over. On mobile, use a browser that executes local HTML, not a file previewer.

## Development notes (Traditional Chinese)

[Plan](docs/plan.md) · [Design](docs/design.md) · [AI and skills](docs/ai.md) · [End-to-end verification](docs/e2e.md)
