### README_zh.md

```markdown
# Chat Anti-Spam

[English](README.md) | 中文

一个适用于 Minecraft 1.21.11 的客户端 Fabric 模组，会把连续的重复聊天消息合并成一行，并追加类似 `[x5]` 的计数。打开聊天界面时，将鼠标悬停在某条聊天消息上，点击右侧的 `C` 按钮，即可把该玩家的完整消息复制到剪贴板。

## 构建

要求：

- Java 21

运行：

```sh
./gradlew build
```

编译好的模组位于 `build/libs/chat-anti-spam.jar`。

将 jar 放入客户端的 `mods` 文件夹，并确保已安装 Fabric Loader 和 Fabric API。该模组只修改本地聊天 HUD 的显示，不会改动服务器聊天，也不会向服务器发送任何消息。
