* Is it possible to support the new features found in the "_Prerelease_" NuGet packages in WebView4Delphi?
  * [Microsoft recommends that we should avoid using the prerelease features in production apps.](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/versioning#use-a-prerelease-version-of-the-sdk-along-with-a-preview-channel-of-microsoft-edge) They are considered experimental and they are subject to change. WebView4Delphi will support those features as soon as they are considered stable and they are included in the "_Release_" API.

* Is macOS or Linux supported?
  * Microsoft has decided to discontinue plans for a public release of WebView2 on [macOS](https://github.com/MicrosoftEdge/WebView2Feedback/issues/1314#issuecomment-2211683486) and [Linux](https://github.com/MicrosoftEdge/WebView2Feedback/issues/645#issuecomment-2211683674).

* Is Microsoft Edge WebView2 Runtime already installed in all devices?
  * The evergreen version of Microsoft Edge WebView2 Runtime is already included in Windows 11 and in [most of the Windows 10 devices](https://blogs.windows.com/msedgedev/2022/12/14/delivering-microsoft-edge-webview2-runtime-to-managed-windows-10-devices/).

* What was the last WebView4Delphi version that supported Windows 7?
  * The last WebView4Delphi that supported Windows 7 was [1.0.1587.40](https://github.com/salvadordf/WebView4Delphi/releases/tag/1.0.1587.40). You can download the [WebView2 runtime 109.0.1518.78 from here](https://www.catalog.update.microsoft.com/Search.aspx?q=runtime%20edge%20109.0.1518.140). The latest version of the WebView2 runtime doesn't support Windows 7 because [Google announced](https://support.google.com/chrome/thread/185534985/sunsetting-support-for-windows-7-8-1-in-early-2023?hl=en) that Chromium would not support Windows 7, 8.0 or 8.1 in 2022.

* Where can I download the latest WebView2 Runtime installer?
  * Visit the [official WebView2 Runtime downloads page](https://developer.microsoft.com/en-us/microsoft-edge/webview2/#download-section).

* Where can I download the old versions of the WebView2 Runtime installer?
  * Search for the URL of the official WebView2 Runtime downloads page in the [Wayback Machine](https://web.archive.org/)