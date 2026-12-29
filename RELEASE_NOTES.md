# DIALCNDY release notes

> Sugar Rush Hour: a candy matching game in RIPscrip and ANSI for
> The Major BBS v10
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first; every version is listed here. Shipped in the package as
DIALCNDY\DIALCNDY.RLN.

## v0.2.0 (2026-12-28) Music and sound

> Five tunes and sixteen sound effects, in ANSI and in RIPscrip

- Music: a tune for the title, one for playing, a faster one for the last
  five moves, and one each for winning and losing.
- Effects: every link of a chain sounds higher than the one before.
  Stripes zap, bombs boom, rainbow drops ring all the way up.
- ANSI callers with DialComm or SyncTERM hear the full version, in stereo.
- RIPscrip callers hear it as ANSI music. DialComm plays that when its
  ANSI Music option is on; terminals that can't play it stay silent.
- N, or the SOUND button: everything, effects only, or off. Each caller's
  choice is kept for the next visit.
- New sysop settings, live: sound allowed, what new callers hear, music
  volume, effects volume.
- DIALCNDY.MSG has a new layout. Setup carries your edits over; with the
  zip, copy the new DIALCNDY.MSG too. Scores and settings are kept.

## v0.1.0 (2026-12-28) First playable test build

> Meant for a test board: does RIPscrip play well inside a v10 module?

- Swap candies, line up three or more, start a chain. Levels with a goal
  and a number of moves, a bonus for moves left over, top ten scores.
- Four in a line leaves a striped candy, an L or T a candy bomb, five in
  a line a rainbow drop.
- RIPscrip callers play with the mouse on a drawn board; ANSI callers
  play the same game with the arrow keys. The game asks the terminal
  which it is, and G on the title screen changes it.
- Hints (H), sysop settings inside the game (S), all live.
- Not in this version yet: sound, special level maps, playing
  against each other.
