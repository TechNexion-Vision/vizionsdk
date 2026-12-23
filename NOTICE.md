# VizionSDK – Third-Party Software Notice

Copyright (C) 2025 TechNexion Ltd.

The VizionSDK software (libraries, header files and command-line tools) is
licensed under the [MIT License](LICENSE). The packages also contain, or use,
the components below, which stay under their own terms.

This page describes VizionSDK **26.12.2 and later**. Every package carries its
own `THIRD-PARTY-NOTICES` file with the full license texts; for the package you
have, including earlier versions, that file applies.

---

## 1. Compiled into VizionSDK and vizion-ctl

| Component | License | Used in |
|---|---|---|
| pugixml 1.14 | [MIT](https://github.com/zeux/pugixml/blob/master/LICENSE.md) | SDK library |
| RapidJSON | [MIT](https://github.com/Tencent/rapidjson/blob/master/license.txt) | SDK library |
| spdlog 1.14.1 | [MIT](https://github.com/gabime/spdlog/blob/v1.x/LICENSE) | SDK library |
| fmt 10.2.1 (bundled with spdlog), 10.1.1 (vizion-ctl) | [MIT](https://github.com/fmtlib/fmt/blob/master/LICENSE) | SDK library, vizion-ctl |
| yaml-cpp 0.8.0 | [MIT](https://github.com/jbeder/yaml-cpp/blob/master/LICENSE) | SDK library |
| MD5 code from [TheAlgorithms](https://github.com/TheAlgorithms/C-Plus-Plus) | MIT | SDK library |
| Media Foundation sample code, Microsoft | [MIT](https://github.com/MicrosoftDocs/win32) | SDK library (Windows) |
| argparse | [MIT](https://github.com/p-ranav/argparse/blob/master/LICENSE) | vizion-ctl |
| curl 8.5.0 | [curl License](https://curl.se/docs/copyright.html) | vizion-ctl |
| OpenSSL 3.3.2 | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) | vizion-ctl (Linux) |
| zlib 1.2.11 | [zlib License](https://zlib.net/zlib_license.html) | vizion-ctl (Linux ARM64) |
| pybind11 | [BSD 3-Clause](https://github.com/pybind/pybind11/blob/master/LICENSE) | Python wheels |

No code under the GNU GPL or LGPL is compiled into VizionSDK or vizion-ctl.

## 2. Linux system libraries (not included in the packages)

GStreamer, GLib, libusb-1.0 and libudev are licensed under the GNU LGPL 2.1 or
later. VizionSDK links to them dynamically; they come from your Linux
distribution, and you can replace them with compatible versions.

## 3. VxFx3Cyusb3.dll (Windows) – not under the MIT License

Windows packages include `VxFx3Cyusb3.dll`, which VizionSDK uses only for FX3
devices bound to the Cypress CYUSB3 driver. It is proprietary, contains the
Cypress CyAPI library (Copyright Cypress Semiconductor Corporation, an Infineon
Technologies company), and is licensed under `LICENSE-VxFx3Cyusb3.txt` in the
package.

## 4. Camera firmware images – not under the MIT License

Packages that include vizion-ctl also carry camera firmware images
(`share/vizion-ctl/firmware` on Linux, `bin\firmware` on Windows). You may use
them with TechNexion cameras, and you may redistribute them unmodified for that
use, for example inside a system image or together with VizionSDK. No other
rights are granted. They are provided "as is", without warranty of any kind,
and contain third-party components that remain under their owners' licenses.
See section 4 of `THIRD-PARTY-NOTICES` in the package.

## 5. Microsoft Visual C++ runtime (Windows Python wheels)

The Windows Python wheels include `msvcp140.dll` and `msvcp140_atomic_wait.dll`,
distributed under the Microsoft Visual Studio license terms for redistributable
code.
