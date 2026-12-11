# selftests/exec：binfmt_script.py 在用例失败时仍以 0 退出，且失败计数不准确

## 问题
`tools/testing/selftests/exec/binfmt_script.py` 输出 TAP 结果与「# Totals」汇总行，但脚本始终以状态 0 退出。kselftest 运行器依据退出状态判定通过与否，因此即使有用例失败，整个 binfmt_script.py 仍被报告为通过。

此外，失败计数器 `fail_num` 在失败分支中被赋值为 1 而非累加，「# Totals」行最多只能显示 1 个失败。

## 复现
将两个预期失败的用例（too-big、exact）改为预期成功，以模拟两个用例失败：
- 修复前：输出 `fail:1`，退出码 0。
- 修复后：输出 `fail:2`，退出码 1。
- 全部通过时，修复前后均以 0 退出。

## 引入问题的提交
99f5819bee67（"selftests/exec: binfmt_script: Add the overall result line according to TAP"）

## 修复
分支 kselftest-binfmt-script-fail-status-v2：每个失败用例使 `fail_num += 1`，脚本末尾在存在失败时以状态 1 退出。
