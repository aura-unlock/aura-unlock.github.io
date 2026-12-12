# AURA passkey page (moved)

The page that pairs and unlocks [AURA](https://github.com/aura-unlock) servers with a passkey
or a security key moved to <https://bootlat.ch/>, the project's own host, which fetches the page
of each signed release and checks it before serving it (AURA #106).

<https://aura-unlock.github.io/> now serves only a notice that says where the page went. The RP
ID of passkeys created here was `aura-unlock.github.io`, so they only work on this origin: they
have to be paired again on the new page. Nothing publishes to this repository any more.
