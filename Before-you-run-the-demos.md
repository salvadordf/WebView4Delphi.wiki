The WebView4Delphi demos are configured to use the [Evergreen Standalone Installer](https://developer.microsoft.com/en-us/microsoft-edge/webview2/#download-section) and you need to install it in your development computer if you want to run them.

The _WebView2Loader.dll_ library is already in the _bin32_ and _bin64_ directories of the repository and it'll be updated whenever WebView4Delphi is upgraded to use a new version of the [Microsoft.Web.WebView2 NuGet package](https://www.nuget.org/packages/Microsoft.Web.WebView2/). 

All the demos create the EXE in the _bin32_ and _bin64_ directories so you don't need to worry about downloading the NuGet package.