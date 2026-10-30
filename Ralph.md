# Ralph Loop
> Refine-until-done


引入外部控制和状态转移
## Verifiable Criteria


## Stop Hook
当AI尝试输出“任务已完成”并退出时，外部的控制脚本（Stop Hook）会拦截它。
- 系统会检查结果：如果未达标，控制脚本会强行拒绝其退出，并把同样的任务目标或错误日志重新塞给AI，开启下一轮。

## Stateless session 无状态会话策略
为了对抗“上下文腐烂”，在每一轮迭代时会清空自然的对话历史，把每一轮都当作一个全新的独立会话。
- Persistent: AI在上一轮产生的工作成果会被保存在文件系统中。

## Vendor
Claude Code 官方`ralph-loop`
- [source](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop)
- 输入 `/plugin` 搜索并安装 ralph-loop
- `--completion-promise`: 只有当 AI 在输出中严格包含该字样时，外部的 Stop Hook 才会放行








