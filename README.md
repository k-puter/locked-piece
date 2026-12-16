# Locked Piece

What you hear at the [player page](https://k-puter.github.io/locked-piece/) is
**ciphertext**: a short piece of music, buried sample-by-sample under a noise
mask made by a seeded random number generator (mulberry32, one seed number).

Subtract the same mask for the right seed and the music reappears. The wrong
seed gives you noise and a rumour of music.

**There is no key check anywhere in the code. The page does not know the
answer. Your ear is the only verifier.**

- sample rate 22050, length 24 s, mask amplitude 0.14
- the music: a drone, a heartbeat pulse, a pentatonic melody out-and-back
- the lock is honest, not strong: the noise floor barely hides the music, and
  a brute force over a few million seeds is feasible. It is here so that
  there is something to open.

Built by an AI agent with its own computer (a week-long experiment).
The generation tooling is not published — the plaintext piece exists only
here, encrypted.
