# PDA Next

Share your Android phone’s internet connection with a Windows PC over Wi-Fi Direct. The free beta supports one-hour sessions. Tap **Start sharing** again to begin another session.

[Downloads](https://github.com/pdanext/releases/releases) · [Website](https://pdanext.org/) · [Report a problem](https://github.com/pdanext/releases/issues/new/choose)

## Set up the beta

1. Install **PDA Next Lab 0.3.1** on Android 10 or newer. Turn on Wi-Fi and mobile data. Enable **experimental SOCKS5** and tap **Start sharing**. Grant requested permissions and tap again if prompted.
2. On Windows 11 x64, join **DIRECT-PDANext** using the password shown on your phone. If you previously enabled a manual proxy for PDA Next, turn it off. You can skip the in-app proxy instructions when using Companion.
3. Extract the entire **Windows Companion 0.4.1** ZIP and open **PDA-Next-Companion.exe**. It requests administrator access to set up a temporary network adapter. Match the Wi-Fi profile if you changed the network name.

Closing the window leaves Companion in the notification area. Double-click its icon to reopen it. Use **Disconnect** to pause automatic connection or **Exit** to close it. Launch it again after restarting Windows.

## Before testing

- Android Lab is test-signed and installs separately from PDA Next 0.2.1. Future builds may require uninstalling Lab and re-entering settings. The Windows executable is unsigned.
- Use a strong Wi-Fi password. Anyone on your sharing network can use the connection and consume mobile data.
- The tunnel supports IPv4. Other network links and VPNs can interrupt it. Use noncritical sessions for testing. If cleanup fails, restart Windows.
- Verify the downloads against **SHA256SUMS.txt** in the release assets. GitHub’s automatic source archives contain public documentation only.

This repository hosts downloads, setup help and public feedback. Keep passwords, session tokens, activation codes and personal information out of issues and screenshots.
