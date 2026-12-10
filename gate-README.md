# Gate — VPN Gate 家宽节点自动筛选

自动从 VPN Gate 公开中继列表里筛出**真正可用的家庭宽带（住宅）SSTP 节点**，定时检测、定时更新。

VPN Gate 的节点都是志愿者家里的宽带，但公开列表里机房 IP 和家宽 IP 混在一起，而且很多节点已经掉线、连不上。这个项目做两件事：**先实测每个节点通不通，再判断它是不是家宽**，只把通过的家宽节点留下来。

## 它是怎么工作的

```
VPN Gate 官方列表 (api/iphone CSV)
  → 只保留带 TCP 入口的节点（SSTP 可用，UDP-only 的直接丢掉）
  → 按 host + 端口 + 协议去重
  → 并发调用 Cloudflare Worker 实测每个节点（Worker 把 VLESS 转成 SSTP）
  → 只保留检测通过（success=true）的节点
  → 判断是不是家宽：Worker 的 is_datacenter 标记 → 运营商组织名关键词 → host 前缀启发
  → 生成 hosts.txt / chains.txt / sub.txt / data.json + 展示页
```

GitHub Actions 每 30 分钟跑一轮（实际执行间隔受 GitHub 调度影响），全程无人值守。

## 输出文件

| 文件 | 内容 |
| --- | --- |
| `hosts.txt` | 通过检测的家宽节点，按国家分组，`入口域名#名字$sstp://…` 格式，可直接用作优选 IP 列表 |
| `chains.txt` | 节点链（SSTP 链路信息） |
| `sub.txt` | 订阅格式的节点列表 |
| `data.json` | 结构化检测结果（节点、国家、状态、统计） |
| `index.html` | 展示页，读取 `data.json` 显示 |

> 节点行里含 `sstp://` 但以 `#` 开头的 2 行是文件头注释，不是节点。

## 快速部署（Fork 即用）

1. Fork 本仓库。
2. 在仓库 **Settings → Secrets and variables → Actions** 里加 3 个 Secret：
   - `CHECK_PASSWORD`：检测 Worker 后台的登录密码。
   - `GATE_DEPLOY_KEY`：发布目标服务器的 SSH 私钥（只拥有目标目录的低权限账号）。
   - `GATE_PATH`：私有发布路径的随机 token（不要写进仓库，只放 Secret 里）。
3. 确认 **Actions** 已启用，工作流 `VPN Gate Node Check` 会按 `schedule` 自动跑；也可以点 **Run workflow** 手动跑一次。

工作流在 `.github/workflows/check.yml`，跑在 `ubuntu-latest`，Python 3.11，只依赖 `requests`。

## 配置（环境变量）

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `VPNGATE_API` | `http://www.vpngate.net/api/iphone/` | VPN Gate 官方节点接口 |
| `VPNGATE_MIRROR` | GitHub 上的预解析 JSON 镜像 | 官方接口挂了时的回退数据源 |
| `CHECK_WORKER` | 你的 Worker 检测接口地址 | 形如 `https://<你的 Worker 域名>/admin/check?sstp=vpn:vpn@` |
| `CHECK_PASSWORD` | （Secret 注入） | Worker 后台登录密码 |
| `CHECK_CONCURRENCY` | `32` | 并发检测数 |
| `CHECK_TIMEOUT` | `90` | 单节点检测超时（秒） |
| `MAX_CHECK_NODES` | `0`（不限） | 本地测试可设小值 |
| `HOSTS_URL` / `CHAIN_URL` / `SUB_URL` | 你的发布地址 | 三个输出文件的发布 URL |
| `PUBLIC_DIR` | 仓库内 `public` | 输出目录 |

> 为什么需要 Worker：v2rayN / Xray 不能直接说 SSTP，Worker 负责把 VLESS 翻译成 SSTP 再去拨节点，拨通了才算可用。光是 HTTP 能连上不算数，以 Worker 返回 JSON 的 `success` 字段为准。

## 本地运行

```bash
pip install -r requirements.txt
CHECK_WORKER="https://<你的 Worker 域名>/admin/check?sstp=vpn:vpn@" \
CHECK_PASSWORD="你的密码" \
python vpngate.py
```

退出码：`0` = 正常完成（允许部分节点检测失败）；`1` = 硬性失败（数据源全挂 / 解析不出 SSTP 节点 / Worker 完全不可达 / 程序异常），这种情况下绝不输出“假成功”的结果。

## 注意事项

- **节点是志愿者家宽，本身就不稳定**：名单每半小时一变，同一个 IP 下次不一定还在，延迟、掉线都是常态，适合注册那几分钟内用，不适合当主力长期用。
- **家宽判断是启发式估算**：按 Worker 标记、运营商组织名、host 前缀综合判断，页面上会标注为估算，不是 100% 准确。
- **请合法使用**：只检测你有权使用的目标，遵守当地法律法规。不要拿它去扫别人、做未授权的事。
- 部署失败时不要点 **Re-run failed jobs**（会重复上传 artifact 导致部署拒绝），重新触发一次新的 workflow run 即可。
