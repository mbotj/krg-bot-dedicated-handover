# KRG BOT 专群机器人｜专群交接台账

同一个业务组关联了多个专群，改完欢迎语，下一班怎么知道哪些群已经检查过？用一行记录一个群里的一件事，接班人复核后再确认。表格可以离线填写，不会修改群资料。

**[下载 Excel 表格](https://github.com/mbotj/krg-bot-dedicated-handover/raw/refs/heads/main/handover.xlsx)**　[查看专群机器人功能与套餐](https://krgbot.com/yiitd?utm_source=github&utm_medium=referral&utm_campaign=krg_toolkits&utm_content=handover)　[打开操作指南](https://krgbot.com/yiitd/guide)

## 交班前先分清影响范围

1. 在专群机器人的「业务组设置」里核对关联范围。涉及共享设置时，先在独立测试业务组验证。
2. 在台账的 A 至 G 列填写事项。业务组可以重复，事项编号要唯一。同一变更影响两个专群时，拆为两行。
3. 接班人打开对应群，检查实际显示内容。仍需处理的事项选「退回」，在交接事项里补上下一步。确认后选「已确认」。

## 一次交接怎么记

| 事项编号 | 业务组 | 专群代号 | 交接事项 | 移交人 | 接班人 | 确认结果 |
| --- | --- | --- | --- | --- | --- | --- |
| S-01 | 春季组 | 甲群 | 新成员能看到更新后的欢迎语 | 甲 | 乙 | 已确认 |
| S-02 | 春季组 | 乙群 | 等待测试成员加入后复核 | 甲 | 乙 | 待确认 |

在 H 列筛选「待确认」即可找到第二项。试着清空接班人，提示会变为「缺接班人」。如果两行都填 S-01，先解决编号重复，再判断完成情况。

## 群名也要交接时

把旧群名、新群名、操作群和复核人写在同一条记录里。需要改名时，管理员在目标群把下面两行作为**一条消息**发出，第二行换成实际新群名。这条指令会改变群资料。

~~~
设置群名称
春季协作群
~~~

发出后重新打开群资料核对。需要恢复时按相同格式填回原名称。台账仅记录结果，不能授予权限或代替交易确认。

表内预留 60 行。使用群代号和岗位代号，填好后只在内部流转。

## 专群地址图交接示例

同一业务组的甲群和乙群都换了地址图，两个群的负责人却不同。按群拆成两条记录，接班人就能单独退回有问题的一条。

| 编号 | 群代号 | 应核对的内容 | 接班结论 |
| --- | --- | --- | --- |
| A-01 | 甲群 | 普通图和带星号图均为本次版本 | 已确认 |
| A-02 | 乙群 | 普通图已更新，带星号图仍待核实 | 待确认 |

乙群未确认时，先核对业务组归属、图片版本和触发方式。不要为一条待办重复覆盖共享图片。台账只记版本代号，真实地址和截图留在内部。

[打开 KRG BOT 专群机器人上线自查](https://krgbot.com/yiitd/guide#self-check)

## 结合 KRG BOT 操作指南复核

[核对业务组归属](https://krgbot.com/yiitd/guide#business-group)　·　[复查消息配置](https://krgbot.com/yiitd/guide#yiitd-messages)

## 相关入口

[在 KRG BOT 开始创建专群机器人](https://krgbot.com/yiitd?utm_source=github&utm_medium=referral&utm_campaign=krg_toolkits&utm_content=handover#clone)　[16 种语言的产品手册](https://github.com/mbotj/telegram-dedicated-group-bot-guide)
