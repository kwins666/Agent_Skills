# Issue 账本（随交接，不另建数据库）

按任务从 `R-001` 分配未用过的编号。相同根因的复现、返工沿用 ID；重复项记 `同 R-…` 并继承主项结论，不删历史。已撤回/已验收项只因相关新证据或 q/S 变化重开，注明推翻了哪条依据。各阶段追加列而非覆盖；跳过或尚未到的列用 `—`，不伪造中间状态。

每项：`ID | q/S、契约与位置 | 触发→预期/实际、影响、证据 | 严重性/证据强度/是否阻塞 | 本阶段状态及理由`。P0 严重安全/数据损坏/核心不可用，P1 明确错误或关键回归，P2 边界/可靠性/实质验证缺口，P3 非阻塞建议；证据分 CONFIRMED（成立）、POTENTIAL（已有线索，触发或影响未证）、UNVERIFIED（缺核查材料）。严重性不是授权，缺证据不是反证。

| 列（写者） | 状态及约束 |
|---|---|
| 发现（任一方） | OPEN；说明发现阶段。新增实质问题先记录，不能自行升级为可实施裁决。 |
| 回应（A） | ACCEPTED / PARTIALLY ACCEPTED / REJECTED / PENDING VERIFICATION，均须依据。A 自报项在同一记录给自查意见即可。 |
| 裁决（B） | MUST FIX 始终阻塞；SHOULD FIX 默认做，允许延期时写明条件；OPTIONAL 默认不做；WITHDRAWN 保留反证。NEEDS VERIFICATION 是中间态，不授权改代码。 |
| 实施（A） | FIXED（有适用验证）/ UNVERIFIED（改但未证）/ BLOCKED；NOT REQUIRED 仅用于无需实施项，DEFERRED 仅限裁决允许的非强制项。 |
| 验收（B） | VERIFIED / FAILED / UNVERIFIED 须有依据；WITHDRAWN 或未选 OPTIONAL 可 NOT REQUIRED，获准延期的非强制项可 DEFERRED。MUST FIX 仅 B 在交付版本证实修复并记 VERIFIED 才关闭，A 的 FIXED 不算。 |

NEEDS VERIFICATION：B 在 decide 写清判别方法、预期分支、取证人。能测先测；否则暂停在 decide，收到证据后追加明确裁决。非阻塞残余风险如可接受，可说明为何按 OPTIONAL 等处置，不谎称已证伪。按 ID 随交接保存连续无新证据的论证次数（新依据归零）；第二次即交 B 以可靠证据裁决，否则 BLOCKED，列出解除条件，不再互相询问意见。重发旧日志或换一种说法不算新证据。
