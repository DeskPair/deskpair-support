# DeskPair support

View your Mac from an iPhone or iPad. Choose direct touch or slide a finger across the screen to move the pointer.

[Get help or report a bug](https://github.com/DeskPair/deskpair-support/issues/new) · [Browse issues](https://github.com/DeskPair/deskpair-support/issues) · [Privacy policy](PRIVACY.md)

## Connect your devices

You need DeskPair on a Mac with macOS 26 or later and an iPhone or iPad with iOS or iPadOS 26 or later. No DeskPair account or subscription is needed.

1. Open DeskPair on both devices on the same private network. Use Wi-Fi on your phone or tablet. Your Mac can use Wi-Fi or Ethernet. Allow Local Network access.
2. Choose **Pair with a Mac** or **+** in **My Macs**. Scan the QR code on the Mac or paste the private invitation. The code expires after two minutes. Choose **Create pairing code** if you need a new one.
3. Compare the confirmation codes in person. If they match, choose **Pair and allow control** on your Mac. For view-only access, choose **Pair only**, leave keyboard and mouse control off, then choose **Start sharing**.
4. Allow screen recording on your Mac. Control also requires permission for keyboard and mouse input. If macOS asks you to quit, reopen DeskPair and choose **Start sharing**.
5. Tap **Connect** in **My Macs** and authenticate with your device. Both devices remember the pairing. Keep the Mac signed in, awake and unlocked while you need access.

Each Mac pairs with one viewer at a time. Your viewer can remember several Macs. Tap ⓘ to rename one, check availability, change its connection settings or forget it. A successful availability check shows the verified route for one minute. **Status unknown** means there is no recent check.

## Choose a connection

**Auto** tries the local network, a configured active Tailscale route, then an unexpired internet address approved on your Mac. To use only one route, select it in ⓘ and save. When the app is open, a dropped session can retry twice on the same route within 15 seconds. Disconnecting or putting the viewer in the background ends the session.

### Direct internet access

This optional feature requires both apps to be updated, a router you manage that supports automatic port mapping, and a public IPv4 address. Some routers, firewalls and internet providers prevent direct connections.

1. At home, start local sharing on the Mac. Under **Away from home**, choose a duration and select **Enable remote access**. The default is eight hours. Review the warning before approving. The router opens a temporary internet port. Anyone can attempt to connect, but DeskPair requires the paired device’s credentials.
2. Connect locally from the viewer once to save the current address. Disconnect. On an iPhone with cellular service, choose ⓘ → **Test on mobile data**.
3. Open **Ready to leave home?** on the Mac to check permissions, power, sharing, the router and the recent test. A successful test only confirms access at that time.
4. Away from home, tap **Connect**. Select **Auto** or **Internet** for this route. If the address changes or you enable a new session, connect locally again first.

**Stop remote access** closes the internet listener and ends the port request. The router may take time to remove its mapping. Expiry, quitting, stopping sharing and losing the local network also end direct internet access. It never resumes automatically. Use ⓘ → **Remove remote address** → **Save** to remove the saved address. Never manually forward DeskPair’s normal sharing or pairing ports.

### Tailscale

Connect both devices to the same Tailscale network. With sharing off on the Mac, expand **Connection** and choose **Both** or **Tailscale**. Tap ⓘ on the viewer and select **Tailscale**. Enter the Mac’s Tailscale IPv4 address on the viewer and the viewer’s address on the Mac. Save and start sharing. To check the route away from home, turn off Wi-Fi on your phone, connect Tailscale and choose **Test Tailscale**.

If you use an older build, create the pairing code and start sharing manually. Wi-Fi and Tailscale remain available. Update both devices to use connection checks, direct internet access, display switching and clipboard transfers.

## Using DeskPair

### Video on build 11 and later

Hardware HEVC is on by default in build 11. Choose **Video** on the viewer’s home screen or in the Mac window to turn it off for the next connection. Both devices must have it enabled. During sustained movement, compatible devices can use hardware video compression to reduce data use. In **Session controls**, check **Video codec** to see whether the most recent picture used HEVC or JPEG. A still picture returns to JPEG for fine text. If video playback looks blurry or delayed, disable HEVC and reconnect. Older builds keep using JPEG.

### Hardware and sound on build 10 and later

- In Settings, leave **Hardware mode** on Auto to use a connected keyboard, mouse or trackpad. Choose On if detection misses an accessory. Choose Off for the touch layout. Use the handle at the top to bring the toolbar back. Some shortcuts and gestures stay with iOS or iPadOS. On iPhone, [AssistiveTouch](https://support.apple.com/111775) can provide pointer control.
- To hear your Mac, disconnect the viewer, enable **Allow Mac system audio** under **Additional access** on the Mac and reconnect. In **Session controls**, turn on **Listen to Mac audio**. Other apps and alerts can be heard too. The microphone stays off. Audio uses up to 96 KB/s plus network overhead. After leaving the app, enable listening again if needed.
- **Session controls** shows the session duration, frame updates, round-trip time and data usage. The overlay is optional. A still desktop can show zero updates per second. Byte counts cover DeskPair messages and may differ from your provider’s totals.
- You can switch pointer and keyboard haptics on or off separately. Vibration depends on your device and system settings.

### Touch controls and sharing

- **Direct touch** lets you tap where you want to click.
- **Trackpad** lets you move the pointer by sliding anywhere over the picture. Tap to click where the pointer is. Hold and slide to drag. Switch modes with the hand or pointer button.
- Pinch to zoom. Slide two fingers to pan when zoomed in or scroll when fitted. Tap with two fingers to right-click.
- Choose the laptop button for a separate trackpad or keyboard. Swipe the shortcut row for more keys.
- Turn off **Show in Dock** to leave DeskPair in the menu bar. Closing the window keeps sharing active. Use the menu bar to stop sharing or quit.
- For practice, choose **Try the controls** on the setup screen or in Settings.
- Under **Additional access** on the Mac, allow switching displays or transferring text while no viewer is connected. Both settings reset when sharing stops. In **Session controls** on the viewer, pick a display or explicitly copy up to 4 KB of plain text in either direction. Clipboard access also requires control. Each copy replaces the destination clipboard.
- **Keep Mac awake** prevents idle sleep while sharing. It cannot override screen lock, a closed lid or power loss. **Open at login** starts the app. **Resume sharing** separately allows local or Tailscale sharing to restart with the saved pairing.
- The Mac shows a banner when a viewer connects. Use the clock button to review or clear **Connection history**. Choose **Disconnect and revoke** in the menu bar to end sharing and remove the pairing immediately.

## Troubleshooting

**Can’t find the Mac?** Check that sharing is on, both devices are on the same private network and Local Network access is allowed. Guest networks can block discovery. Enter the Mac’s address from **Wi-Fi details** or **Ethernet details** in ⓘ on the viewer. Clear it for automatic discovery. Restart sharing after changing networks. DeskPair requires its Mac companion and cannot use a generic VNC server.

**Can see the screen but can’t click?** Stop sharing on the Mac, enable keyboard and mouse control and start sharing again. Check input permission in Privacy & Security.

**Lost a device?** Choose **Disconnect and revoke** on the Mac immediately. Remove its VPN access separately. To replace your pairing, forget it on both devices before starting again.

## Contact and feedback

Use [GitHub Issues](https://github.com/DeskPair/deskpair-support/issues/new) for support, feature requests and general privacy questions. Include your operating system versions, the DeskPair version, the connection type and what you expected to happen. Posting requires a GitHub account. Reports and replies are public. Never include invitations, network addresses, names, passwords or screenshots of a private desktop.
