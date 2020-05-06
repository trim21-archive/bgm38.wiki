# 投票功能

实际效果: https://bgm.tv/group/topic/350665

由于镜像站的缓存时长和网络原因，可能会有最长两小时的计票延迟

## 创建投票:

在主楼中插入图片`[IMG]https://api.bgm38.com/bgm.tv/v1/vote/{topic_id}[/IMG]`以展示计票结果

添加一个代码块，以`[code]vote: true`开始。**`vote: true`必需跟`[code]`**在同一行，并且中间**没有空格**

这个代码块中的内容会被作为yaml来解析

[yaml简介](https://www.ruanyifeng.com/blog/2016/07/yaml.html)


`multi`: 是否多选，目前仅支持单选，所以该字段暂时会被忽略。

`filter.user_group` 可选项。`int[]`，计入投票的用户组，留空则为所有用户组。详情见[官方文档](https://github.com/bangumi/api/blob/master/docs-raw/Define.md#user-group)

`options`: 投票选项，必选，`string[]`。

### Quick Start

替换`{topic_id}`为实际的讨论贴id

```bbcode
[IMG]https://api.bgm38.com/bgm.tv/v1/vote/{topic_id}[/IMG]

[code]vote: true
multi: false
filter:
  user_group: [1,2,3,8,9,10,11]
options:
  - hello
  - world
  - yes
[/code]
```

## 进行投票

回复 `[code]$1$[/code]` ，将1替换为实际的投票选项

## 计票规则

一个用户的多次有效投票只有出现在网页最下面的那次会被计入

比如，同一个用户在`#1-2`和和`#3-1`均进行了投票，只有`#3-1`的回复会被计入投票
