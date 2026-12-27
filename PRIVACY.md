# DeskPair privacy policy

Effective 27 December 2026

DeskPair is a remote desktop for your own Macs. Each Mac pairs with one iPhone or iPad at a time. DeskPair has no developer-operated server, account system, advertising, analytics or tracking. The developer does not collect your screen, keystrokes, camera images, device identifiers or other personal information through the app.

## What your devices exchange

After you approve a pairing, the Mac shares its computer name directly with the paired device. During pairing, you can scan a code on your Mac or paste an invitation. The camera is used locally to read the code. Camera images are not saved or uploaded. Copying an invitation uses the system clipboard, which can be accessible to other devices and clipboard managers. Keep the code private. Device authentication is handled by the operating system. DeskPair receives the result and never sees your biometric data or passcode.

During a session, DeskPair sends one display and its pointer to the paired device over an encrypted connection. The main display is shared by default. The Mac owner can allow switching to other displays. With control enabled, the viewer sends keyboard and pointer events back. The Mac requests screen recording permission to stream the display. DeskPair does not save screen images or audio. The desktop may show sensitive information.

On versions with remote audio, the Mac owner must first allow system audio in **Additional access**. This allows DeskPair to capture system sound during an authenticated session with a compatible viewer. Sound can include other apps and alerts, regardless of the selected display. Audio travels over the same encrypted connection only when the viewer turns on **Listen to Mac audio**. DeskPair does not capture the microphone. Muting stops audio transfer. Stopping sharing or quitting DeskPair on the Mac clears the audio permission.

With control and clipboard access enabled on the Mac, your paired device can read and replace clipboard text. Use **Session controls** to copy up to 4 KB of plain text in either direction. DeskPair does not continuously sync the clipboard. Copied text may be accessible to other apps, clipboard managers or system clipboard services. Turning off sharing resets the display-switching and clipboard permissions. It does not erase text already copied.

## What stays on your devices

Each pairing has a key in the device-only Keychain. App preferences can include Mac names, network addresses, route preferences, a remote address and expiry, and saved sharing choices. The viewer calculates frame rate, connection timing and data usage in memory for the current session. These measurements stay on the device. The Mac keeps up to 50 recent desktop connections locally, including a short device identifier, session times, route, encryption mode and whether control was allowed. Reconnecting or changing displays creates a separate entry. History excludes screen content, keyboard input, clipboard text, passwords and network addresses. Clear it using **Connection history** on the Mac.

Use ⓘ on your viewer to remove a remote address or forget a Mac. **Stop sharing** on the Mac ends access and clears any saved sharing grant. **Disconnect and revoke** also removes the pairing on the Mac. Use it immediately if a device is lost. Forget the pairing on both devices to remove both copies of the pairing key. Clear history separately if you want to remove past connection details.

## Network choices

DeskPair uses the local network for discovery, pairing and direct connections over Wi-Fi or Ethernet. It may look up the Mac’s local name. Network operators can observe addresses and traffic timing. An optional separately configured network such as Tailscale may process metadata or relay encrypted traffic under [its own privacy policy](https://tailscale.com/privacy-policy).

Direct internet access is off by default. If you approve it, DeskPair asks your router to open a temporary port. Anyone can attempt a connection. The Mac requires a key for the paired device and the current remote session. During an authenticated local connection, the viewer saves the router’s public address, port, session identifier and any expiry. **Stop remote access** ends the listener and mapping request. The router may take time to remove the mapping. You can remove the saved address in ⓘ.

**Auto** can use configured remote routes if local access fails during a connection or availability check. Choose **Local** to restrict ordinary connections to your private network. Explicit remote tests use the route you select. Availability checks do not capture the display or send input. The Mac keeps the time of a successful mobile data or tunnel test in memory for its readiness checklist. After a brief interruption, the viewer may retry a desktop connection on the same route while the app remains open.

## Support

GitHub hosts this support page and the issue tracker under [GitHub’s privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). Support posts are public and can remain accessible until removed. Submit only general product questions and non-sensitive technical details.

## Contact

For questions about this policy, [open a support issue](https://github.com/DeskPair/deskpair-support/issues/new). Do not include personal data, network addresses, pairing codes or private screen content.
