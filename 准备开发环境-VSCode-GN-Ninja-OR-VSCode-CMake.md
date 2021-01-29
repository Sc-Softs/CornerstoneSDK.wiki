> **注意：**
>
> Cornerstone SDK 仅支持 GCC 7 及以上版本或 Clang 4 及以上版本。若要使用 Clang 请自行设置 `config/toolchain/BUILD.gn`。

## 安装 tdm-gcc (或使用CMake + MSVC)

> **提示：**
>
> 如果已经安装了合适版本的 GCC 或 Clang，请前往 [下一节（安装 Visual Studio Code）](#安装-Visual-Studio-Code)。

前往 [tdm-gcc 官网下载页面](https://jmeubank.github.io/tdm-gcc/download/) 下载并安装 tdm-gcc-x.x.x.exe。

> **注意：**
>
> 请下载文件名中**不带** `64` 的 tdm-gcc 版本，否则必须进行一些配置才能使用。

![](https://raw.githubusercontent.com/Sc-Softs/CornerstoneSDK/master/wiki/tdm-gcc-download.png)

安装时选择 `TDM-GCC Recommended, C/C++` 和 `Add to PATH`。

![](https://raw.githubusercontent.com/Sc-Softs/CornerstoneSDK/master/wiki/tdm-gcc-install.png)

## 安装 Visual Studio Code

> **提示：**
>
> 如果已经安装了 Visual Studio Code 和合适的插件，请前往[下一节（打开 Cornerstone SDK）](#打开-Cornerstone-SDK)。

前往 [Visual Studio Code 官网下载页面](https://code.visualstudio.com/Download) 下载 Visual Studio Code。

![](https://raw.githubusercontent.com/Sc-Softs/CornerstoneSDK/master/wiki/vsc-download.png)

安装完成后建议再安装以下插件：

- [Chinese (Simplified) Language Pack](https://marketplace.visualstudio.com/items?itemName=MS-CEINTL.vscode-language-pack-zh-hans)

- ~~[C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)~~ (被clangd超越，为了开发效率，建议clangd!)
- [clangd](https://marketplace.visualstudio.com/items?itemName=llvm-vs-code-extensions.vscode-clangd)
* 可选：[CMake Tools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools)

![](https://raw.githubusercontent.com/Sc-Softs/CornerstoneSDK/master/wiki/vsc-plugin.png)

## 打开 Cornerstone SDK

使用 Visual Studio Code 打开 Cornerstone SDK 所在的文件夹，在左侧资源管理器中打开 `CORNERSTONESDK->src->plugin.cc`。

![](https://raw.githubusercontent.com/Sc-Softs/CornerstoneSDK/master/wiki/vsc-plugin-cc.png)

然后请前往 [下一页（开发插件）](https://github.com/Sc-Softs/CornerstoneSDK/wiki/开发插件)。

