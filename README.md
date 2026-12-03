# Tavern Key

Collect the key and escape a seven-by-seven dungeon. Play in a standalone browser, then use the Gno realm to verify a route on the Onyx testnet.

## Play

Open index.html in a modern browser. Use arrow keys, WASD, or the on-screen buttons. The key unlocks the gate. A wall or locked gate blocks your move. Reset starts a fresh run. After winning, copy the route using the button beside the board.

## Verify

The browser runs offline. The realm independently replays uppercase U, D, L and R moves, up to 48 per route. Complete accepts a route only if it reaches the exit with the key on the last move. Each accepted call increases the counter once. Replaying an accepted route counts again. Playing locally does not change the on-chain counter.

Onyx deployment and read-only counter:
https://onyx.testnets.gno.land/r/g1ehfze6ylx42cpyu33haqcq04xfejn82xj9szu9/tavernkey

The realm sources and tests are in realm/. With a compatible Gno toolchain, run gno test . from that directory.

## Try both outcomes

- RRDDDDRRU approaches the exit without the key. The browser blocks the final U. The realm rejects this route.
- RRDDDDLLRRRRU collects the key and exits in 13 moves. The copy button becomes available.

Both browser outcomes were tested in Microsoft Edge on Windows. The Onyx deployment report records the rejected run at block 1564357 and the accepted run at block 1564363. The public page showed one verified run on December 2, 2026.
