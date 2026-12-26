# DeskPair support

View your Mac from an iPhone or iPad. Choose direct touch or slide a finger across the screen to move the pointer.

[Get help or report a bug](https://github.com/DeskPair/deskpair-support/issues/new) · [Browse issues](https://github.com/DeskPair/deskpair-support/issues) · [Privacy policy](PRIVACY.md)

## Connect your devices

1. Open DeskPair on your Mac and on your iPhone or iPad. Use macOS 26 and iOS or iPadOS 26 or later. Connect both devices to the same private Wi-Fi network and allow Local Network access.
2. On the Mac choose **Create pairing code**. On the other device choose **Pair with a Mac** or tap **+** in **My Macs**. Scan the code in DeskPair or paste the invitation. It expires after two minutes.
3. Check the confirmation codes in person. Choose **Pair device** on the Mac only if they match.
4. Choose **Start sharing** on your Mac. Allow screen recording in System Settings. Enable keyboard and mouse control only if you want your other device to act as you on the Mac. You may need to reopen DeskPair after changing permissions.
5. Keep the Mac awake, unlocked and signed in. Tap the Mac in **My Macs** and confirm your identity. Choose **Try the controls** for offline practice.

## My Macs

Each iPhone or iPad can remember multiple Macs. A Mac pairs with one mobile device at a time. Tap a Mac to connect or use its info button to rename it, choose Wi-Fi or Tailscale, or forget it. The pairing ID distinguishes computers with the same name. You can match this ID on the Mac. Changing one Mac’s settings leaves the others alone.

## Using DeskPair

- **Direct touch** lets you tap where you want to click.
- **Trackpad** lets you move the pointer by sliding anywhere over the picture. Tap to click where the pointer is. Hold and slide to drag. Switch modes with the hand or pointer button.
- Pinch to zoom. Slide two fingers to pan when zoomed in or scroll when fitted. Tap with two fingers to right-click.
- Choose the laptop button for a separate trackpad or keyboard. Swipe the shortcut row for more keys.
- Turn off **Show in Dock** to leave DeskPair in the menu bar. Closing the window keeps sharing active. Use the menu bar to stop sharing or quit.

## Troubleshooting

**Can’t find the Mac?** Check that sharing is on, both devices are on the same private Wi-Fi and local network access is allowed. Guest networks can prevent devices from connecting. Restart sharing after changing networks. DeskPair requires its Mac companion and cannot use a generic VNC server.

**Can see the screen but can’t click?** Stop sharing on the Mac, enable keyboard and mouse control, then start sharing again. Check input permission in Privacy & Security.

**Away from home?** Pair locally first. Connect both devices to the same private Tailscale network, enable Tailscale in DeskPair and enter each device’s VPN IPv4 address on the other device. Do not forward a public port. Check your network access rules and keep the Mac awake.

**Lost a device?** Stop sharing and forget it on the Mac immediately. Remove its VPN access separately. To replace your pairing, forget it on both devices before starting again.

## Contact and feedback

Use [GitHub Issues](https://github.com/DeskPair/deskpair-support/issues/new) for support, feature requests and general privacy questions. Include your operating system versions, the DeskPair version, the connection type and what you expected to happen. Posting requires a GitHub account. Reports and replies are public. Never include invitations, network addresses, names, passwords or screenshots of a private desktop.
