# 音乐播放器（C 语言线性表作业）

数据结构作业 1：基于 C 语言线性表（单链表、链式队列、链式栈）实现的简易音乐播放器歌曲管理程序。

## 项目结构

```text
music-player-c/
└── music-play/
    └── music_player.c
```

## 核心功能

- **歌曲管理（单向链表 `ListNode`）**：添加、删除、修改、查询、显示所有歌曲、按名称冒泡排序、获取列表长度、随机选歌。
- **播放队列管理（链式队列 `Queue`）**：入队、出队播放、显示队列、清空队列、Fisher-Yates 洗牌打乱队列。
- **播放历史（链式栈 `Stack`）**：入栈记录播放历史、出栈、查看历史记录、清空历史。

## 编译与运行

```bash
cd music-play
# Windows (MinGW / Dev-C++):
gcc music_player.c -o music_player.exe -fexec-charset=GBK
./music_player.exe

# Linux / macOS / WSL:
gcc -Wall -Wextra -std=c11 music_player.c -o music_player
./music_player
```
