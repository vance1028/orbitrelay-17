# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

排班窗口已经结束，一条仍处于 queued 的地面站操作员排班却被 worker 改成 active，并送入当天的链路队列。请修复实际生产逻辑，只有时间上仍有效的排班才允许推进。边界场景的测试代码须原样保留；过期窗口验证不得跳过，对 queued 状态的断言也不能降低。

## 含 Bug 版本

- 仓库：vance1028/orbitrelay-17
- 仓库地址：https://github.com/vance1028/orbitrelay-17.git
- parent SHA：726c8fce1f6f11fec4528e1d7d18806248619173

## 复现步骤

```bash
git clone -- https://github.com/vance1028/orbitrelay-17.git bug-repro
cd bug-repro
git checkout --detach 726c8fce1f6f11fec4528e1d7d18806248619173
go test ./internal/integration -run ^TestAssignmentWorkerLeavesEndedAssignmentsQueued$ -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/integration -run ^TestAssignmentWorkerLeavesEndedAssignmentsQueued$ -count=1 -v
=== RUN   TestAssignmentWorkerLeavesEndedAssignmentsQueued
    assignment_worker_test.go:37: status=active
--- FAIL: TestAssignmentWorkerLeavesEndedAssignmentsQueued (0.62s)
FAIL
FAIL	satlink-command-center/internal/integration	0.623s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/integration -run ^TestAssignmentWorkerLeavesEndedAssignmentsQueued$ -count=1 -v
=== RUN   TestAssignmentWorkerLeavesEndedAssignmentsQueued
    assignment_worker_test.go:37: status=active
--- FAIL: TestAssignmentWorkerLeavesEndedAssignmentsQueued (0.50s)
FAIL
FAIL	satlink-command-center/internal/integration	0.681s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

过期窗口验证不得跳过，对 queued 状态的断言也不能降低，并且这一结果要由 TestAssignmentWorkerLeavesEndedAssignmentsQueued 的原始断言直接证明。该命令在固定 main 上应为 red，在被测模型结果的独立 post_fix 会话中应为 green；相关生产路径继续可用，现有测试内容保持原样。
