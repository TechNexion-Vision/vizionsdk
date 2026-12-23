# VizionSDK
VizionSDK is a cross-platform software development kit (SDK) for Windows and Linux, designed to support TechNexion AR Series Cameras across platforms such as Windows 10/11, Ubuntu, Yocto, NXP i.MX, and NVIDIA Jetson. It enables developers and companies to easily integrate, control, and build custom applications using these cameras.

## What is included in the repository
- `samples/` : C++ sample project source code.  
- `config/` : Configuration resources for TechNexion camera series, including:
  - **VxConfig**: A configuration file used by VizionSDK to recognize TechNexion camera series.
  - **VxExposure**: A YAML file defining the default minimum and maximum exposure time values for each sensor and resolution.
  - **VxBSLMode**: A YAML file defining platform-specific BSL (Bootstrap Loader) profiles for sensor firmware updates on Linux MIPI platforms. 
  - **route_config**: A folder containing media route YAML file templates.

## Supported Platforms

| Platform | Architecture | Supported Versions |
|-----------|---------------|--------------------|
| **Windows x64** | AMD64 | Windows 10 / 11 |
| **Linux x64** | AMD64 | Ubuntu Desktop 20.04 ~ 26.04, UP Squared Pro 7000 |
| **Linux ARM64** | ARM64 | NVIDIA Jetson (JetPack 6+)<br>NXP i.MX8MM / i.MX8MQ / i.MX8MP / i.MX93 / i.MX95<br>Raspberry Pi 4 / Raspberry Pi 5<br>TI TDA4VM / AM62X / AM62A-LP <br> BeagleBoard <br> Synaptics SL2610|

## Supported TechNexion Cameras

| Interface | Camera Series |
|-----------|---------------|
| MIPI CSI-2 | TEVS, TEVM |
| FPD-Link III | VLS-FPD3, VLM-FPD3 |
| GMSL2 | VLS-GM2, VLM-GM2 |
| UVC | VCI, VCS, VCM, UVC-VLS-FPD3, UVC-VLM-FPD3, UVC-VLS-GM2, UVC-VLM-GM2 |

Supported AR sensors for TEVS/TEVM-based series: AR0144, AR0145, AR0234, AR0235, AR0246, AR0521, AR0522, AR0544, AR0821, AR0822, AR0830, AR1335, AR2020.

## Supported Languages & Wrappers

| Language | Installation Guide | Sample Repository | Platform |
|-----------|--------------------|-------------------|-----------|
| **C++** | [Install VizionSDK-C++](https://developer.technexion.com/docs/vision-software/vizionsdk/cplusplus/vizionsdk-cpp-installation) | [samples (C++)](https://github.com/TechNexion-Vision/vizionsdk/tree/main/samples) | Windows / Linux |
| **C** | [Install VizionSDK-C](https://developer.technexion.com/docs/vision-software/vizionsdk/c/vizionsdk-c-installation) | [vizionsdk-c-sample](https://github.com/TechNexion-Vision/vizionsdk-c/tree/main/samples) | Windows / Linux |
| **Python** | [Install VizionSDK-Python](https://developer.technexion.com/docs/vision-software/vizionsdk/python/pyvizionsdk-installation) | [pyvizionsdk-samples](https://github.com/TechNexion-Vision/vizionsdk-python/tree/main/samples) | Windows / Linux |
| **C#** | [Install VizionSDK-C#](https://developer.technexion.com/docs/vision-software/vizionsdk/csharp/csvizionsdk-installation) | [vizionsdk-csharp-samples](https://github.com/TechNexion-Vision/vizionsdk-csharp/tree/main/samples) | Windows / Linux |


## Documentation
#### Developer Guides
- [VizionSDK Overview](https://developer.technexion.com/docs/vision-software/vizionsdk/)
- [VizionSDK API User Guide](https://developer.technexion.com/docs/category/vizionsdk-api)

#### Integration Samples
- [vizionsdk-opencv](https://github.com/TechNexion-Vision/vizionsdk-opencv) – Example project showing how to integrate VizionSDK with OpenCV.

## Built on VizionSDK

### vizion-ctl

**vizion-ctl** is a cross-platform command-line tool for controlling TechNexion cameras.

It supports camera parameter control, information retrieval, and firmware updates via terminal commands.

Two versions are available:
- **[vizion-ctl](https://developer.technexion.com/docs/vision-software/vizionsdk/vizion-ctl/)** – uses the C++ `VizionSDK`
- **[pyvizion-ctl](https://developer.technexion.com/docs/vision-software/vizionsdk/vizion-ctl/pyvizion-ctl)** – uses the Python `pyvizionsdk`
##### (Note: pyvizion-ctl currently does not support firmware updates.)

### VizionViewer™

[VizionViewer™](https://developer.technexion.com/docs/vision-software/vizionviewer/) is a cross-platform camera software for video streaming and image capturing from camera devices with user-friendly Graphical User Interface based on the **VizionSDK**.

![VizionViewer GUI interface](./doc/resources/VizionViewer™-screenshot-2048x1101.webp)

## License

The VizionSDK software and the samples in this repository are licensed under the [MIT License](LICENSE).

The following parts of the packages are **not** covered by the MIT License:
- **Third-party components**: each stays under its own license.
- **`VxFx3Cyusb3.dll`** (Windows packages): proprietary, licensed under `LICENSE-VxFx3Cyusb3.txt` in the package.
- **Camera firmware images**: for use with TechNexion cameras; they may be redistributed unmodified for that use.

See [NOTICE.md](NOTICE.md) for details, and `THIRD-PARTY-NOTICES` in each package for the full license texts.

## Related links
- [TechNexion Main Page](https://www.technexion.com/)
- [TechNexion Github](https://github.com/TechNexion)
