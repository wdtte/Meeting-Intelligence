# v0.3.3 — Import meetings from the CLI / 命令行导入会议

## Changes / 更新

- `meeting import <path>` adds WAV, M4A and MP3 files to the local library and returns the new meeting UUID. Open the meeting in the app to play the audio or start transcription.
- The same command restores embedded audio, subtitles, speakers and summaries from Meeting Intelligence HTML or HTM exports. Transcript-only exports are supported.
- 新增 `meeting import <path>`，可离线导入 WAV、M4A、MP3，或恢复本应用导出的 HTML／HTM 中的内嵌音频、字幕、发言人和摘要。导入返回新会议 UUID，音频导入后可在 App 播放并按需转写。

```sh
meeting import './recording.m4a'
meeting import './exported-meeting.html'
meeting schema import
```

## Compatibility / 兼容性

Quit the app before importing into its library. Imports create fresh disk v2 meetings and preserve the original files and existing meetings. The CLI response schema is v2 and reads disk v1/v2.

向 App 资料库导入前先退出 App。导入创建新的磁盘 v2 会议，保留原始文件和已有会议。CLI 响应使用 v2，支持读取磁盘 v1/v2。

Standard builds target macOS 26 and later. The Whisper edition supports macOS 15 and later. Intel and Apple Silicon have separate downloads. Both editions use ad-hoc signatures.

标准版支持 macOS 26 及以上，Whisper 兼容版支持 macOS 15 及以上。请按 Intel 或 Apple Silicon 选择对应下载。两个版本均采用 ad-hoc 签名。
