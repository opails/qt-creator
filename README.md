# 本分支改动说明

本分支基于 Qt Creator，主要改动如下：

- **Project Explorer 启动设置**：新增编译器自动检测开关，以及恢复 MSVC 工具链时重新运行 `vcvarsall.bat` 的开关。两项默认开启，保持原有行为；关闭后可减少启动时的编译器扫描和 MSVC 环境刷新。
- **Windows 定向构建**：新增手动触发的 GitHub Actions 工作流，在 Windows 2022 上安装 Qt 6.10.3，仅构建 `ProjectExplorer` 并上传生成的 DLL。
- **调整通用构建工作流**：将原 CMake 构建工作流改为手动触发，关闭 push 自动触发。
- **构建产物**：ProjectExplorer.dll，应放到 qtcreator-19.0.0\lib\qtcreator\plugins\
