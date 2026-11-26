# 共享配置的编辑合并与多环境交付

每个配置项 id 在移动路径时保持不变。rev 指全局内容修订；环境 view 来自确定的 rev。config 的 attributes 可使用 protocol 和 target 等引用属性。

## 输入消息

每个 JSONL 文件是一段独立输入记录。每行包括整数秒点 at、消息名称 kind 与对象 record。at 代表中间件收到消息的时刻，同一秒内按行序提交。业务时间和对应回执引用写在 record 中。

- **seed**　rev 及 items；items 由 id/path/attributes 组成。
- **env**　name 与 protocols 列出可采用值。
- **edit**　id/base/ops，为修改提案；ops 包括 set、move、delete。
- **accept**　id 尝试合入提案并形成 new_rev。 new_rev 是本地试算所用修订标签，只有成功合入才登记。
- **resolve**　id、against（参与冲突的提案）、rev（所见头）、item/field/value。
- **offer**　env/rev 提供可采用视图。
- **applied**　env/rev/from_rev 回报实际切换或拒绝。
- **revert**　source_id 撤下一次变更，目的是在保留其他变更的情况下形成 new_rev。
- **inspect**　查看 env 或 id。
- **restart**　配置中心重启。

## 示例

- compatible-edits-and-cross-item-conflict.jsonl
- partial-deployment-and-targeted-revert.jsonl

## 读取演练资料

运行环境为 Python 3.11，只使用标准库。在根目录运行以下命令可核对文件格式及读取接口。

    python3 scenario_reader.py examples
    python3 -m unittest discover -v

资料读取器会按文件统计各类参与方消息的数量。演练记录只描述各参与方交给系统的输入。
