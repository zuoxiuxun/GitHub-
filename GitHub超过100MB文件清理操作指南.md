# GitHub 超过 100MB 文件清理操作指南

适用环境：Windows、PowerShell、Git、GitHub Desktop\
目标文件：`GitHubDesktopSetup-x64.exe`\
仓库目录：`C:\Users\lenovo\Desktop\GitHub使用说明`\
远程仓库：`https://github.com/zuoxiuxun/GitHub-.git`\
当前分支：`main`

## 1. 当前已确认的情况

根据此前的 PowerShell 输出：

-   当前分支为 `main`。
-   本地分支曾比 `origin/main` 多 3 个提交。
-   远程地址为 `https://github.com/zuoxiuxun/GitHub-.git`。
-   `GitHubDesktopSetup-x64.exe` 曾出现在 Git 历史中两次。
-   当前目录曾显示该 EXE 为未跟踪文件（Untracked）。
-   `git-filter-repo` 2.47.0 已安装。
-   Python 命令可使用 `python`；`py` 启动器不可用。
-   `git-filter-repo.exe` 安装位置为：
    `%APPDATA%\Python\Python38\Scripts\git-filter-repo.exe`

**重要：** 本指南中的命令应逐条执行。每一步确认成功后再继续。不要同时在
GitHub Desktop 中推送。

## 2. 打开 PowerShell 并进入仓库

在文件资源管理器中打开仓库文件夹，在地址栏输入 `powershell` 并回车。

确认当前目录：

``` powershell
Get-Location
```

预期目录：

``` text
C:\Users\lenovo\Desktop\GitHub使用说明
```

如果不在该目录，执行：

``` powershell
Set-Location "C:\Users\lenovo\Desktop\GitHub使用说明"
```

## 3. 检查仓库状态和远程地址

依次执行：

``` powershell
git status
git branch
git remote -v
```

确认当前分支为 `main`，远程仓库为：

``` text
https://github.com/zuoxiuxun/GitHub-.git
```

如果工作区有重要的未提交修改，先妥善保存并提交或备份，不要直接继续历史改写。

## 4. 删除工作区中的 EXE 文件

先检查文件是否存在：

``` powershell
Test-Path -LiteralPath ".\GitHubDesktopSetup-x64.exe"
```

如果结果为 `True`，执行：

``` powershell
Remove-Item -LiteralPath ".\GitHubDesktopSetup-x64.exe" -Force
```

再次检查：

``` powershell
Test-Path -LiteralPath ".\GitHubDesktopSetup-x64.exe"
```

预期结果为：

``` text
False
```

如果文件实际不在仓库根目录，先查明真实路径，不要猜测路径后删除。

## 5. 检查 git-filter-repo

执行：

``` powershell
& "$env:APPDATA\Python\Python38\Scripts\git-filter-repo.exe" --version
```

应显示版本号。此前安装成功的版本为 `2.47.0`。

如果提示找不到程序，先检查文件是否存在：

``` powershell
Test-Path "$env:APPDATA\Python\Python38\Scripts\git-filter-repo.exe"
```

不要因为 PATH 警告就重复安装。

## 6. 备份 Git 历史

在仓库目录中执行：

``` powershell
git bundle create ..\GitHub-使用说明-before-cleanup.bundle --all
```

验证备份：

``` powershell
git bundle verify ..\GitHub-使用说明-before-cleanup.bundle
```

确认验证成功后再继续。该备份位于仓库目录的上一级：

``` text
C:\Users\lenovo\Desktop\GitHub-使用说明-before-cleanup.bundle
```

另外，建议把整个仓库目录复制一份到其他位置，作为文件级备份。

## 7. 从 Git 历史中删除目标文件

如果此前确认文件在仓库根目录，执行：

``` powershell
& "$env:APPDATA\Python\Python38\Scripts\git-filter-repo.exe" --path "GitHubDesktopSetup-x64.exe" --invert-paths --force
```

这会重写本地 Git 历史，从所有被处理的提交中移除该路径。提交哈希会改变。

如果文件曾经位于其他目录，或历史中使用过不同文件名，必须把那些历史路径也纳入清理；仅清理根目录路径可能不够。

## 8. 检查清理结果

执行：

``` powershell
git log --all --name-only --pretty=format: | Select-String -SimpleMatch "GitHubDesktopSetup-x64.exe"
```

如果没有输出，表示当前可达的 Git 引用中没有匹配到这个文件名。

再检查工作区：

``` powershell
git status
```

并检查当前分支的提交记录：

``` powershell
git log --oneline --decorate -10
```

如仍能搜到目标文件名，先停止，不要推送；需要查明是否存在其他历史路径、分支或引用。

## 9. 检查并恢复远程地址

`git-filter-repo` 可能会移除 `origin`，这是它的安全保护行为。先检查：

``` powershell
git remote -v
```

如果没有任何输出，恢复远程地址：

``` powershell
git remote add origin https://github.com/zuoxiuxun/GitHub-.git
```

如果 `origin` 已存在，不要重复添加。若地址不正确，可执行：

``` powershell
git remote set-url origin https://github.com/zuoxiuxun/GitHub-.git
```

再次确认：

``` powershell
git remote -v
```

## 10. 推送清理后的 main 分支

**推送前请确认：**

-   Git 历史备份已验证成功。
-   清理命令已成功完成。
-   目标文件名在 Git 历史搜索中没有输出。
-   `origin` 地址正确。
-   你有权改写 GitHub 上的 `main` 分支历史。
-   没有其他协作者正在向该分支提交，或已与他们协调。

建议先使用带明确预期值的强制推送：

``` powershell
git fetch origin
git push --force-with-lease -u origin main
```

如果远程分支与本地历史不一致，`--force-with-lease`
可能拒绝推送。遇到拒绝时不要直接改用
`--force`；先检查远程变化并确认不会覆盖他人的提交。

推送成功后，在 GitHub 仓库网页刷新页面，确认 `main` 分支内容正常。

## 11. 防止以后提交安装包

在仓库根目录创建或编辑 `.gitignore`。如果要忽略所有 EXE 和 MSI
安装文件，可以执行：

``` powershell
Add-Content -Path .gitignore -Value "`n# Installer files`n*.exe`n*.msi"
```

检查内容：

``` powershell
Get-Content .gitignore
```

提交并推送：

``` powershell
git add .gitignore
git commit -m "Add installer files to gitignore"
git push origin main
```

注意：`.gitignore` 只阻止尚未被 Git
跟踪的匹配文件被意外添加；它不会自动取消已跟踪文件，也不会清除历史记录。

## 12. 常见问题

### `py` 无法识别

本机 `py` 启动器不可用，但此前 `python -m pip install git-filter-repo`
已成功。可继续使用完整路径调用 `git-filter-repo.exe`，不必依赖 `py`
命令。

### `git-filter-repo` 提示找不到命令

使用完整路径：

``` powershell
& "$env:APPDATA\Python\Python38\Scripts\git-filter-repo.exe" --version
```

### 执行清理后 `origin` 消失

按第 9 节检查并恢复远程地址。

### 推送被拒绝

不要连续尝试
`--force`。先保存完整错误信息，检查远程分支是否有其他人的新提交，再决定如何处理。

## 13. 最终核对清单

-   [ ] 已确认当前仓库路径和 `main` 分支。
-   [ ] 已删除工作区中的 `GitHubDesktopSetup-x64.exe`。
-   [ ] 已成功创建并验证 Git bundle 备份。
-   [ ] 已使用 `git-filter-repo` 清理历史中的目标文件。
-   [ ] 历史搜索不再出现目标文件名。
-   [ ] 已确认 `origin` 地址正确。
-   [ ] 已确认可以安全改写远程 `main` 历史。
-   [ ] 已成功推送清理后的分支。
-   [ ] 已配置 `.gitignore` 防止安装包再次被添加。

**操作原则：**
每一步执行后检查输出；任何一步出现与预期不符的错误，都先停止并保留错误信息，不要跳步或盲目强制推送。
