所有请求中都需要带上参数key=设置的密钥
全使用get请求

把你的插件注册到FBDSRT:
地址/pluginReg
参数:
name 你的插件名称
hwnd 一个编辑框的句柄

执行命令:
地址/runcmd
参数：
cmd 你要执行的指令
返回true或false


注册事件:
地址/eventReg_onPlayerJoin
玩家进入游戏时向编辑框发送json

地址/eventReg_onPlayerChat
玩家发送聊天时向编辑框发送json

地址/eventReg_onPlayerAttack
玩家攻击实体时向编辑框发送json