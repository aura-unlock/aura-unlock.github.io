# AURA passkey page

The page that pairs and unlocks [AURA](https://github.com/aura-unlock) servers with a passkey
or a security key (WebAuthn PRF / `hmac-secret`), served at <https://aura-unlock.github.io/>.

These files are the build of `web/` in the AURA repository (`npm run build`); every commit
names the AURA commit it was built from. Do not edit them here: changes go to AURA, and its
`pages` workflow publishes them.

The RP ID of passkeys created here is `aura-unlock.github.io`, so they only work on this
origin. Hosting the page yourself works the same way; see `docs/passkey.md` in AURA.
