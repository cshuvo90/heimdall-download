# Parts made by others

Heimdall's own code uses no packages, and it brings no fonts: it uses Segoe UI, which is part of Windows. Its icon and shapes were drawn for it. It uses no company logos. Product names belong to their owners.

The installer contains the following.

## Installed on your computer

| Part | Licence | Full text |
|---|---|---|
| [Electron](https://www.electronjs.org) 45.8.2 | MIT | below, and `LICENSE.electron.txt` in the program folder |
| Chromium, Node.js, FFmpeg, SwiftShader, the Vulkan loader, the DirectX shader compiler, ICU and the other parts inside Electron | various, FFmpeg under the LGPL 2.1 | `LICENSES.chromium.html` in the program folder |
| `d3dcompiler_47.dll`, from Microsoft, shipped with Electron | Microsoft's terms for redistributable files | [Microsoft](https://learn.microsoft.com/en-us/legal/windows-sdk/redist) |
| [Elevate](https://github.com/jpassing/elevate) (`elevate.exe`), copyright (C) 2007 Johannes Passing, added by electron-builder | MIT | below |

The program folder is `C:\Users\<you>\AppData\Local\Programs\heimdall`.

## Used only while installing or removing

| Part | Licence |
|---|---|
| [NSIS](https://nsis.sourceforge.io), copyright (C) 1999-2018 Contributors | [zlib/libpng; its bzip2 and LZMA modules under the bzip2 licence and the Common Public License 1.0](https://nsis.sourceforge.io/License) |
| [Nsis7z](https://nsis.sourceforge.io/Nsis7z_plug-in), copyright (c) 1999-2016 Igor Pavlov, Nik Medved, Marek Mizanin, Stuart Welch | [that of 7-Zip, mainly LGPL 2.1](https://www.7-zip.org/license.txt) |
| [StdUtils](https://github.com/lordmulder/stdutils), copyright (C) 2004-2018 LoRd_MuldeR | [LGPL 2.1 or later](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html), used unchanged through its plug-in interface |
| [UAC](https://nsis.sourceforge.io/UAC_plug-in), by Anders | zlib |
| [WinShell](https://nsis.sourceforge.io/WinShell_plug-in), by Anders | "Freeware", says its page |
| [nsProcess](https://nsis.sourceforge.io/NsProcess_plugin), by Instructor | its page names none |
| [SpiderBanner](https://nsis.sourceforge.io/SpiderBanner_plug-in), by JasonFriday13 | its page names none |

[electron-builder](https://www.electron.build) (MIT) puts the installer together.

## Electron and Elevate: the MIT licence

Electron: Copyright (c) Electron contributors. Copyright (c) 2013-2020 GitHub Inc.
Elevate: Copyright (C) 2007 Johannes Passing.

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
