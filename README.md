# Barkada Fighter

Street-fighter style fighting game with 10 barkada characters, each with a unique skill and ultimate.

Play: https://10thwave-lab.github.io/barkada-fighter/

Fighters: MATRES, CANTAGO, KYLE, CHESTER, XYRON, JUDE, JOHNDAVE, GRO, DAVE, STEVENE.
VS CPU (Easy/Normal/Hard) or 2 players on one device. Best of 3 rounds, 7 anime-style stages: Ormoc Sign, Ormoc Plaza, Stone Bridge and Monument (same places, anime redrawn), Sunset City, Beach Night and Neon Arena — all with pixelated stone battleground floor and fighter shadows.

Mobile: big thumb clusters (move/jump/block left, punch/heavy/skill/ult right), landscape overlay controls, fullscreen + rotate hint, vibration on hits.
Hotspot/online multiplayer: MULTIPLAYER -> HOST GAME gives a 5-letter code (copy/share join link), friend connects to the host hotspot or same Wi-Fi, opens the game and JOINs with the code. Lobby: each picks a fighter, host picks stage, both READY. Host-authoritative PeerJS (vendored in assets/peerjs.min.js); both phones still need internet/data for PeerJS signaling — hotspot alone without data is not enough. Same-device 2P still available.
