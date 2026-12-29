# 自动执行机制

目标：用户在工作台里点「发射任务」，Muse 自己开工。用户不需要再去
聊天里说「执行」——说了也不知道指哪一个，那是断头流程。

## 全流程

```
用户派任务 ──► addtask 落库 status=queued（待 Muse 执行）
                    │
        巡检 cron 每 1 分钟 getdashboard
                    │
            发现 queued 新任务？
              ├─ 否 ─► 静默结束，什么都不发
              └─ 是 ─► claimtask 原子接单
                          ├─ claimed=false ─► 跳过（别人/上一轮已接）
                          └─ claimed=true ─► status=running，记「Muse 已接单」
                                                │
                                            执行任务
                                      ┌─────────┼──────────┐
                                   完成      需拍板      不可逆动作
                                      │         │            │
                          settaskresult    status=waiting  停下等确认
                          挂成果+done      主聊天说明卡点   （同 waiting）
                                      │
                              主聊天汇报结果
```

## 巡检（cron）

- 频率：每 1 分钟（5 分钟用户会觉得「派了没人理」；1 分钟体感接近即时）。
- 时区：用户时区。
- 每轮先 `getdashboard`，找 queued 且 activity 无接单记录的任务。
- 无新任务必须静默：不发消息、不汇报「巡检完成」。打扰用户是 bug。

## 原子接单锁（claimtask）

1 分钟巡检必然出现两轮重叠，同一任务可能被两个巡检同时看到。没有锁
就会重复执行、状态来回翻（done→running→done）。所以：

- 接单必须是原子操作：只有 queued 能被接，且全局只能成功一次。
- 成功：status→running，activity 记「Muse 已接单」，返回 claimed=true。
- 失败（已被接/已完成/暂停/等拍板）：返回 claimed=false + 原因，
  巡检直接跳过，不许改任何状态。
- `updatetaskstatus` 的 queued→running 也必须走同一把锁，
  不许绕过 claimtask 直接改。

## 状态防翻回

- 非手动操作不许把 done / waiting / paused 改回 running，返回失败。
- 只有用户在页面 UI 手动操作（带 manual 标记）才能往回改。
- 巡检绝不重复执行已接单/已完成任务。

## 成果挂载（settaskresult）

- 完成时把成果文件本体存进 Space（图片/文档），不是只写一串本地路径
  ——路径在手机上点不开，等于没交付。
- result_text 写成果说明；可与标记 done 同一步完成。
- 任务详情「成果」区：图片直接预览，文档可打开，说明可编辑。
- 主聊天汇报时同样把成果发出来，页面和聊天两边都能看到。

## 安全闸

- **不可逆动作不自动执行**：花钱、对外发送消息/邮件、删除、提交上架、
  改账号设置等，一律转 waiting 并在主聊天说明，等用户确认。
- **暂停即拦截**：用户把 queued 任务暂停，巡检不许接单。
- 缺信息/需决策：转 waiting（等你拍板），说清卡在哪，不许瞎猜硬做。
- 派任务弹窗文案要明说自动执行（「你一句话，Muse 自动开工」），
  发射后提示不用再喊。文案与机制必须一致。

## 自测（交付前必跑，沙箱里）

1. 派任务 → status=queued，activity 有「待 Muse 自动执行」。
2. claimtask 第一次 claimed=true → running + 接单日志。
3. claimtask 第二次 claimed=false。
4. settaskresult 挂图片+说明+done → 详情成果区可见、图片可预览。
5. done 后 updatetaskstatus 改 running → 被拒；claimtask → claimed=false。
6. 无新任务时巡检一轮 → 无任何消息发出。
