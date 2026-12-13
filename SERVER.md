# Linux 配套程序与命令行

新建 Linux 服务器时，先用普通任务账户安装公开评分器，再从 Windows 客户端通过 SSH 连接。基础评分依赖首次下载 21.16 MB，VoroIF-GNN、ABAG-Rank 和 DeepRank-Ab 均可之后单独添加。安装命令和从源码构建的方法见[中文安装手册](https://github.com/w2386411651-lang/KYNO/blob/linux-score-v0.4.1-1/linux/README.md)。[下载 Linux 安装程序](https://github.com/w2386411651-lang/KYNO/releases/tag/linux-score-v0.4.1-1)

已连接现有服务器的用户可直接跳到“给已完成的任务评分”。如需提交结构预测，由管理员另行配置相应预测引擎和提交网关。

## 程序和数据放在哪里

以下为标准安装前缀 `/opt/ai/kyno`。`current` 是指向当前程序版本的符号链接，桌面端和命令行都通过它访问程序。

| 组件 | 位置和作用 |
| --- | --- |
| 统一命令 | `/opt/ai/kyno/current/bin/kyno` 提供环境检查、评分和桌面通信。`current/bin/kyno-score` 是评分命令。 |
| 提交和读取 | `current/rpc/` 供 Windows 客户端查询任务与评分。另行部署完整预测服务时，`current/gateway/` 对接预测入口。 |
| 评分与自动派单 | `current/scorer/app/` 执行评分。`current/scheduler/` 检查配置的任务目录，在识别到支持的预测任务完成后提交 pDockQ2。 |
| 依赖与配置 | `envs/` 存放评分用 Python 环境，`tools/` 存放外部工具及权重。`config/server.json` 配置各路径和自动发现范围。 |
| 后台状态 | `state/auto-pdockq2/watch.sqlite` 保存自动派单记录。`state/interface-metrics/` 保存运行状态和锁。 |
| 任务评分 | 每个任务各有一份 `<任务根>/analysis/interface_metrics/scores.sqlite`，由评分器写入。 |

## 给已完成的任务评分

登录服务器，在 MobaXterm 或其他 SSH 终端中执行。将第一行换成**这一批预测的根目录**，路径中应包含本批的输入和输出。

```bash
TASK="/data/projects/example/task_001"
KYNO=/opt/ai/kyno/current/bin/kyno
"$KYNO" doctor
"$KYNO" score "$TASK" pdockq2 clis
"$KYNO" score "$TASK" pdockq2 clis --status
```

第四行提交两个指标，第五行查询本轮手动提交的记录。已将 `kyno-score` 加入 PATH 的用户也可写 `kyno-score "$TASK" pdockq2 clis`。首次提交要求程序能识别一个已完成的任务组。服务器接单后可以断开 SSH；重新连接后用同一任务、指标和轮次查询或重试，已登记的提交会返回原回执。默认轮次为 1。

| 要算的指标 | 命令中填写 |
| --- | --- |
| pDockQ2、cLIS、ipSAE | `pdockq2`、`clis`、`ipsae` |
| ipSAE2，d₀ 下限 2 Å / 1 Å | `ipsae2_current` / `ipsae2` |
| VoroIF-GNN v2、ABAG-Rank、DeepRank-Ab | `voroif`、`abag_rank`、`deeprank_ab` |

多个指标用空格分开。后三项分别需要相应的第三方工具、模型或容器，DeepRank-Ab 需要 Docker。预测引擎的原生 ipTM 可直接在桌面任务页读取。

**查结果**。打开 MobaXterm 左侧文件面板，进入任务根目录下的 `analysis/interface_metrics/` 即可找到 `scores.sqlite`。手动命令的 `--status` 只查询该命令在指定轮次提交的记录，自动派单写入的分数同样保存在任务评分库。要生成方便阅读的表格，在 Windows 里打开对应任务，点 **评分 → 导出 → 正式评分表**。

## 任务和评分兼容性

Windows 0.6.62 使用统一任务入口查询已配置的预测引擎。提交、查进度、取结果和取消共用任务接口。暂停和继续取决于执行器、任务类型和用户权限。追加候选还需要服务器支持批次登记。旧版独立评分器不提供这些预测管理功能。

配套新版服务器会把同一任务多指标的并发设置作为共享上限，同时受服务器可用资源约束。兼容的评分项可同时运行，外部工具或不兼容的请求会等待。提交时已核实的模型决定本次评分范围。新增批次单独提交评分。客户端断线后先核对服务器回执，避免重复提交。

## 管理员已有完整离线发行目录时

配套离线包适用于 **Ubuntu 24.04 x86-64、CPython 3.12**，需要 Python venv、GNU tar 和 zstd。管理员应从自己的分发渠道取得同一版的程序归档、`program.json`、`dependencies.json`、`install.py`、`prepare_runtimes.py` 和完整的 `offline/`。Windows 下载页提供桌面端；部署 AF3、Boltz-2 等预测引擎还需要各自的运行环境、授权权重和所用 MSA 数据库。

1. 由管理员准备 `/opt/ai/kyno` 并授予运行账户写权限。用该账户进入 **Linux 发行目录**，执行以下命令恢复依赖、核验程序并生成配置。

```bash
prefix=/opt/ai/kyno
archive=$(python3 -c 'import json; print(json.load(open("program.json"))["archive"])')
pin=$(python3 -c 'import json; print(json.load(open("program.json"))["sha256"])')
python3 -IB prepare_runtimes.py "$prefix" "$PWD/offline"
python3 -IB install.py stage "$prefix" "$archive" --sha256 "$pin"
```

2. 打开 `/opt/ai/kyno/config/server.json`，将 `scheduler.locations` 设置成这台服务器实际存放预测任务的目录和匹配规则，核对评分环境路径。在同一终端激活并检查。

```bash
python3 -IB install.py activate "$prefix" "$archive" --sha256 "$pin"
"$prefix/current/bin/kyno" doctor
"$prefix/current/bin/kyno-score" --help
```

3. 如需 DeepRank-Ab，按 `dependencies.json` 校验 `offline/deeprank-image.tar`，用有 Docker 权限的账户运行 `docker image load -i offline/deeprank-image.tar`，核对镜像身份。仅需手动提交评分时，部署到此即可。

4. 如需在预测完成后自动评分，用运行 KYNO 的账户启用随包的用户服务，并检查状态。

```bash
mkdir -p "$HOME/.config/systemd/user"
ln -s "$prefix/current/systemd/kyno-auto-pdockq2.service" "$HOME/.config/systemd/user/kyno-auto-pdockq2.service"
systemctl --user daemon-reload
systemctl --user enable --now kyno-auto-pdockq2.service
systemctl --user is-active kyno-auto-pdockq2.service
```

最后在 Windows 的 **连接设置** 中填入新服务器的地址和账户。需要在用户退出后持续自动评分时，由管理员为该账户配置 systemd 用户服务的 linger。接替旧服务器时，应先停旧机派单，在一致的时间点备份队列库和任务评分库，保留任务根路径，再在新机启用自动服务。
