# 投票功能

实际效果: https://bgm.tv/group/topic/350665#post_1615577

## 创建投票:

在主楼中插入图片`[IMG]https://api.bgm38.com/bgm.tv/v1/vote/{topic_id}[/IMG]`

添加一个代码块，以`[code]vote: true`开始。**`vote: true`必需跟`[code]`**在同一行，并且中间**没有空格**

这个代码块中的内容会被作为yaml来解析


`multi`: 是否多选，目前仅支持单选。

`filter.user_group`一个`int[]`，计入投票的用户组 详情见[官方文档](https://github.com/bangumi/api/blob/master/docs-raw/Define.md#user-group)

`options`: 投票选项，`string[]`。

## 进行投票

回复 `[code]$1$[/code]` ，将1替换为实际的投票选项


