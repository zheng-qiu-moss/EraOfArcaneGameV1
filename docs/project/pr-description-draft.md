# PR 描述草稿

## 背景

本 PR 将基础包规则和卡牌实现推进到新版规则文本对应的可测试状态。运行时仍以 Go 行为代码为准，不从卡牌描述文本解析效果。

## 主要改动

- 更新基础包卡牌数据链路：从 `data/all_card_infos.json` 提取 `version_name == "基础包"` 到 `data/supported_card_infos.json`，再生成 Go 编译定义。
- 新增卡牌文本元数据字段 `effect_categories` / `effect_optionality`，用于审计和前端展示，不驱动运行时效果。
- 补充 `extract-supported-cards`、`check-card-metadata`、`generate-card-definitions` 等数据工具说明。
- 修正开局流程相关规则：人物入场与游戏开始时触发在起始抽牌前结算，并新增 `game_setup` 事件表达该时点。
- 修正先手第一回合抽牌、人物负载减半和多属性负载选择。
- 修正技能替换、装备替换、装备攻击、直接攻击命中语义、死亡延后检查、平局判定、元素清空时机等框架规则。
- 补齐或修正多张高风险基础包卡牌行为，包括解咒、闪电符文、百川归海、冰封消解、虹吸、光之庇护、神之眷子 爱里默、巫毒娃娃等。
- 前端补齐多种 pending action/支付/选择 UI，包括先手人物多属性负载选择、反制定向响应、反制透支支付、装备替换、效果分类展示、平局终局显示。

## 验证

已运行：

```powershell
cd server
go run ./cmd/extract-supported-cards
go run ./cmd/generate-card-definitions
go test ./...
go test ./api -run TestWebSocket -count=1 -v
go test ./game -run "Test.*Counter|TestGetStateForPlayer|TestPendingAction" -count=1
```

前端脚本检查：

```powershell
node -e "const fs=require('fs'); const html=fs.readFileSync('web/game.html','utf8'); const scripts=[...html.matchAll(/<script(?![^>]*\bsrc=)[^>]*>([\s\S]*?)<\/script>/gi)].map(m=>m[1]); scripts.forEach(s=>new Function(s)); console.log('game.html scripts ok')"
```

服务级检查：

- `GET /game.html` 返回 200。
- `GET /api/cards` 返回 379 张卡。
- `data/supported_card_infos.json` 和 `server/cards/definitions_gen.go` 均包含 379 张基础包卡。

## 已知风险

- 当前环境没有 Playwright，也没有 npm 前端测试配置；合并前建议用真实浏览器完成一次双客户端 sanity。
- `check-card-metadata` 当前会报告大量缺少 `effect_categories` / `effect_optionality` 的卡牌，这是表格字段尚未补齐导致的数据审计项，不影响运行时测试。
- 统一触发队列仍是后续大改项；当前已完成死亡触发基础分组，但所有条件效果尚未并入统一队列。
