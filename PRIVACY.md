# Sidecast privacy policy

Last updated: December 10, 2026

This policy covers Sidecast for Mac, Sidecast for iPhone and iPad, and Sidecast Viewer for Mac.

**Sidecast does not collect, store or share your personal data.** It has no accounts, no analytics, no advertising and no servers of its own.

- **What it sends, and where.** Window video, optional Mac audio, and your taps, keystrokes, scrolling and clipboard text travel directly between your own paired devices, over your local network or a network route you choose (for example Tailscale or an address you type in). None of it passes through a server run by the developer.
- **Encryption.** Every connection is encrypted end to end with a fresh key exchange (X25519) and AES-GCM, using Apple CryptoKit.
- **What stays on your devices.** Pairing keys and the list of paired devices are stored on your devices, with keys in the Keychain. Removing a paired device deletes its key.
- **Passwords.** Clipboard text that password managers mark as concealed is never sent.
- **Permissions.** On the Mac, Sidecast asks for Screen Recording (to capture the windows you choose), Accessibility (to click, type and resize windows for you) and local network access. The iPhone, iPad and Viewer apps ask for local network access, to find and connect to your Mac. These are used only for those purposes.
- **TestFlight.** If you test Sidecast through Apple TestFlight, Apple may share crash reports and any feedback you choose to send with the developer, under Apple's own privacy policy.

Questions: joao.valente@outlook.com
