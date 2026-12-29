# XIU 工作室全景图 · AI 团队工作台

一个红黑霓虹的 AI 团队全景驾驶舱：wolfzhang 坐在主权者位置，Muse 是主脑，
视频制作 / 天生利产品 / 内容运营三个部门和 CodeBuddy、WorkBuddy、剪映、
GPT、反重力五个工具各就其位，中央地球缓缓自转，
所有选框外沿有能量光流动。你在页面里派一个任务，Muse 自动接单开工，
做完把成果挂回任务详情——不用再跑去聊天里喊「执行」。

> A red-and-black neon AI-team command deck for Muse: dispatch a task
> in the dashboard and your Muse picks it up automatically, does the work,
> and attaches the result back to the task. No more shouting "execute".

## 效果说明

- **桌面端**：一屏指挥屏。中央点阵地球缓慢自转，轨道粒子环绕；顶部
  金色主权者卡（wolfzhang），皇冠骑在卡片上外沿；部门卡环绕，左侧
  任务流，右侧数据面板，底部工具行（CodeBuddy / WorkBuddy / 剪映 /
  GPT / 反重力 + 云电脑）；所有边框有能量光沿周长流动。
- **手机端**：一屏四层——主权者红卡（wolfzhang）、智能中枢四卡、工具
  引擎五卡（CodeBuddy / WorkBuddy / 剪映 / GPT / 反重力）、云电脑宽卡、
  紧凑任务流、底部红色派任务大按钮。刷新缓存秒开，不跳加载。
- **真实数据**：在岗人数、等拍板件数、已交付进度全部来自真实任务数据，
  没有进度就写「进度未报」，绝不编造指标。

最新实拍截图（2026-12-29，主权者 wolfzhang，在线 7/11；只保留桌面和
手机两张。GitHub 上以同图 SVG 显示，JPG 原图在本地 docs/desktop-latest.jpg
与 docs/mobile-latest.jpg，二进制文件无法经当前通道上传到 GitHub）：


![桌面端指挥屏最新版](docs/desktop.svg)

![手机端四层布局最新版](docs/mobile.svg)

## 安装使用

1. 下载本项目（GitHub 页面 Code → Download ZIP，或 `git clone`）。
2. 把 `SKILL.md` 发给你的 Muse（或放进你的 custom-skills 目录）。
3. 对它说：**「按这个 skill 给我建工作台」**。
4. 它会先问你部门怎么分、工具清单、有没有 IP 头像，然后建 Space +
   自动执行巡检，沙箱自测通过后交付。
5. 验收：在工作台里派一个任务，看它 1 分钟内自动接单、做完把成果
   挂回任务详情。

## 功能列表

- 四层架构全景（主权者 → 智能中枢 → 工具引擎 → 云电脑），成员 IP 头像
  按角色装备区分
- 任务流五状态：待执行 / 进行中 / 等你拍板 / 已完成 / 暂停
- 派任务自动执行：1 分钟巡检 + 原子接单锁防重复 + 成果挂载到任务详情
- 拍板闭环：等拍板任务直接批准 / 驳回 / 稍后，理由记日志
- 任务编辑、暂停（可阻止接单）、归档、删除撤销、搜索筛选
- 活动日志：派任务、接单、拍板、状态变更全记录
- 效果设置：全开 / 省电 / 静态
- 状态防翻回：已完成任务不会被巡检误改回进行中
- 不可逆动作（花钱/外发/删除/上架）自动停下等你确认

## 项目结构

```
SKILL.md                  # 给 Muse 的完整搭建指令（核心文件）
README.md                 # 本文件
docs/design-spec.md       # 设计规范：配色/布局/动效/性能
docs/auto-dispatch.md     # 自动执行机制：巡检/接单锁/成果挂载
docs/help.md              # 图文操作教程
docs/desktop.svg          # 桌面端最新截图（GitHub 显示版）
docs/mobile.svg           # 手机端最新截图（GitHub 显示版）
docs/desktop-latest.jpg   # 桌面端最新截图 JPG 原图（本地文件）
docs/mobile-latest.jpg    # 手机端最新截图 JPG 原图（本地文件）
LICENSE                   # MIT
```

## 许可证

MIT © Xiu / momoday。随便用、随便改，保留署名即可。

## 帮助

[📖 图文操作教程（桌面/手机/派任务/拍板）](docs/help.md)
