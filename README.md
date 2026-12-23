# Mach Canyon

A 3D jet racing game that runs in the browser. Play at https://andrew3201.github.io/mach-canyon/

**Race friends:** type your name, press **Create match**, and share the 5-digit code or the invite link. Friends type the code and press **Join**. The host picks the track and starts each race. The match stays open between races.

**Missiles:** you get a new one every 15 seconds and can save up to three. **Space** fires it. By default only a leader far ahead of everyone can be locked; set **Missile use** to **Any time** to go for the nearest jet. If one is chasing you, **right-click** drops flares, which fool it if it is close. You can hold three, and one comes back every 15 seconds. With none left, shake it with a hard, well-timed turn. Hold **C** to look behind.

Players connect directly to each other with [PeerJS](https://peerjs.com) (MIT). Graphics use [three.js](https://threejs.org) (MIT).
