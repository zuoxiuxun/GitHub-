选择文件夹  放入AGENTS.md

```
## Git 自动化工作流

1. 每次新的开发任务开始时，检查当前 Git 状态。
2. 如果当前在 main 分支，自动创建独立开发分支。分支名称使用：`codex/任务名称-日期`。
3. 所有修改只允许在开发分支进行。
4. 每次完成开发任务后：
   - 检查修改文件。
   - 检查 git diff。
   - 排除无关文件和敏感信息。
   - 运行适用的测试。
   - 自动执行 git add。
   - 自动执行 git commit。
   - 自动执行 git push。
5. Push 成功后，创建指向 main 的 Pull Request。
6. 禁止自动合并 Pull Request。
7. 如果提交或推送失败，必须报告真实错误。
8. 每次完成任务后，用中文报告：
   - 分支名称
   - 修改文件
   - Commit ID
   - Push 状态
   - PR 地址

## 安全要求

- 不允许直接提交到 main。
- 不允许删除原始项目文件。
- 不允许上传密码、Token 和密钥。
- 不允许擅自覆盖用户文件。
- 不确定是否应该提交的文件，必须先询问用户。
```

## 安装github desktop，连接仓库

下载地址:<https://central.github.com/deployments/desktop/desktop/latest/win32>

file   ->  Add local repository ->选择文件夹路径

<img src="assets/image-1798180529127.png" style="zoom:50%;" />

点击create a repository   -> create  repository

<img src="assets/image-1798180578292.png" style="zoom:50%;" />        <img src="assets/image-1798180663437.png" style="zoom:25%;" />

点击发布到仓库   publish repository

<img src="assets/image-1798180835013.png" style="zoom:25%;" />

codex下新建项目选择放入AGENTS.md的文件夹，开始项目下新聊天

（注意是local本地计算机，main主支）

![](assets/image-1798181307102.png)
