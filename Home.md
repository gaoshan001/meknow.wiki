Sakura Frp 帮助文档
重要提示
本文档中所有 必须参数 使用 <> 标出，所有 可选参数 使用 [] 标出，多个可选项使用 | 分开

***

在实际操作时 不需要 输入 <> 和 []，当碰到 | 分开的选项时只能选择其中 任意一个 输入

例如文档中写道:

force_https = <Int>
您准备将 force_https 选项设置为 302，则 应该 输入:

force_https = 302
而 不应该 输入:

force_https = <302>
例如文档中写道:

执行 service frpc <restart|start>> > > > > > 
您准备执该命令，则 应该 使用:

service frpc restart
或
service frpc start
而 不应该 使用:

service frpc restart|start
***

***

***
