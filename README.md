# BadBeats · 网页练习版

[开始练习](https://okrabing.github.io/BadBeats/) · [跟谱示例](https://okrabing.github.io/BadBeats/#sheet/c64) · [版本与来源](https://okrabing.github.io/BadBeats/BadBeats-Guide.html#catalog)

本仓库只包含静态网站。GitHub Pages 使用 main 分支根目录。可在本地运行 `python3 -m http.server 8000 --bind 127.0.0.1`，然后打开 http://127.0.0.1:8000/ 。

- 内置 96 份公版曲谱，其中 25 份为独立的爵士旋律。未发布桌面版的社区和弦歌单。可导入自己有权使用的 MusicXML、MXL、MIDI、和弦文本和 iReal 导出文件。
- 使用吉他、钢琴或贝斯跟练。支持节拍、音轨静音、和弦指型、听音、麦克风和浏览器支持的文件导出。麦克风需要 HTTPS 或 localhost 及用户授权。
- 分轨练习可导入至少两条已有音轨。整曲自动分轨和模型多音转谱需要本机服务，本网站不提供模型后端。浏览器本地数据不与桌面版或其他设备同步。
- 曲谱版本和馆藏出处见使用说明。乐器单音来自 [Meta Open Sound](https://github.com/facebookincubator/Meta-open-sound/tree/a35af6ccc89efbb119778d41d12db03ecafb3889/systems/instruments) 的 CC0 乐器部分，另有项目自带的 Sound 采样。保留了 abcjs、Lucide、PDF.js、Tesseract 等依赖的许可说明。
