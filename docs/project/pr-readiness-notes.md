# PR 准备说明

本文记录当前重建分支在提交 PR 前的状态、已验证项目和剩余风险。

## 当前状态

- 基础包运行卡池为 379 张。
- `data/all_card_infos.json` 可作为表格导出的总数据源。
- `server/cmd/extract-supported-cards` 可从总数据源提取 `version_name == "基础包"` 到 `data/supported_card_infos.json`。
- `server/cmd/generate-card-definitions` 可从 `data/supported_card_infos.json` 生成编译卡牌定义。
- `server/cmd/check-card-metadata` 可审计 `effect_categories` / `effect_optionality`，但当前表格尚未补齐这些字段，因此会返回非零并列出缺失项。
- 后端开局事件已拆分：`game_setup` 表示人物入场和游戏开始时触发已在起始抽牌前结算；`game_start` 保留为重抽后的正式对局开始事件。
- 反制道具盖放占用装备区。装备区已满时前端会阻止盖放并给出提示；揭示结算后进入弃牌堆。
- 定向 `pending_action` 会带有 `player_id` 并只向需要响应的玩家展示选择面板；其他玩家在等待阶段看到等待提示，避免反制窗口卡死。

## 已完成验证

```powershell
cd server
go run ./cmd/extract-supported-cards
go run ./cmd/generate-card-definitions
go test ./...
go test ./api -run TestWebSocket -count=1 -v
go test ./game -run "Test.*Counter|TestGetStateForPlayer|TestPendingAction" -count=1
```

前端静态检查：

```powershell
node -e "const fs=require('fs'); const html=fs.readFileSync('web/game.html','utf8'); const scripts=[...html.matchAll(/<script(?![^>]*\bsrc=)[^>]*>([\s\S]*?)<\/script>/gi)].map(m=>m[1]); scripts.forEach((s,i)=>{ new Function(s); }); console.log('game.html scripts ok')"
```

服务级检查：

- `GET /game.html` 返回 200。
- `GET /api/cards` 返回 379 张卡。
- `data/supported_card_infos.json` 与 `server/cards/definitions_gen.go` 均为 379 张基础包卡。

## PR 前仍建议做的手动检查

当前环境没有 Playwright，也没有 npm 前端测试配置。合 PR 前仍建议用真实浏览器完成一次双客户端 sanity：

1. 创建房间并让两名玩家加入。
2. 双方保留起手牌。
3. 学习技能。
4. 消耗卡牌获得元素，包含先手第一回合多属性人物负载选择。
5. 施放攻击法术并完成防御窗口。
6. 触发至少一个反制道具窗口。
7. 完成弃牌 pending action。
8. 进入游戏结束或测试房间强制验证终局显示，包含平局显示。

## 已知非阻塞项

- 统一触发队列仍未完成；当前已完成死亡触发基础分组，但尚未把所有条件效果并入统一队列。
- 多个同一时点死亡触发目前仍按代码顺序/当前回合玩家优先处理，尚未提供玩家手动排序。
- `check-card-metadata` 当前会报告大量缺少 `effect_categories` / `effect_optionality` 的卡牌。这是表格字段尚未补齐导致的数据审计项，不影响运行时测试。
