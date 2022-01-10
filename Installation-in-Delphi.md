To build and install WebView4Delphi in Delphi you need to follow these steps :

* Download the latest version of WebView4Delphi from [GitHub](https://github.com/salvadordf/WebView4Delphi).
* Decompress WebView4Delphi into a directory and make sure your user has write privileges in that directory.
* Run Delphi.
* Add the WebView4Delphi's source directory to the Library path in Delphi inside the _Tools→Options_ menu. The Options window will show up and there you have to click on Environment _Options→Delphi Options→Library_, select the right platform (32 or 64 bits) and add directory in Library path.
* Open the file _packages\WebView4Delphi_group.groupproj_.
* Select the _Projects→Build all projects_ menu option.
* Right click on _WebView4Delphi_designtime.bpl_ in the Projects section and select the Install option.