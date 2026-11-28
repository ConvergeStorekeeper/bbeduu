> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# Group Chat Stock Market · AstrBot Plugin

**Prices don't come from dice rolls — they come from what your group members actually do.**

Check-ins, pets, mini-games, deposits, group gaming sessions… all of it feeds into six stocks and pushes them up or down. No LLM, no tokens, no external dependencies — drop it into AstrBot and it runs.

> The default theme is a SpongeBob joke (蟹堡王 / 堡贝银行 / 痞老板娱乐城 / 水母湾传媒 / 海之霸电器 / 小堡婚介), and every event line is a pun too. **It's all just an easter egg and can be swapped freely** — see [改题材](#改题材).

## How it differs from a "random walk" stock plugin

| | The usual approach | This plugin |
|---|---|---|
| Where price moves come from | A fresh random number every tick | Group activity (primary) + noise (small) + random events + black swans |
| Cause and effect visible | None | The bot announces "who fed which stock today", so people can see what they did |
| Dependencies | Often needs an LLM to read sentiment | No LLM, no tokens, pure local computation |
| Data source | Hardcoded | `SOURCES` adapters — one function per metric, so switching bots means touching only that part |

## Screenshots

**Quote card** — send `小堡股市：行情`

![行情卡](docs/images/quote.png)

**Linkage card** — send `小堡股市：联动`. Every number in the grid is a real count for that day, and a number turning green means someone is feeding that stock

![联动卡](docs/images/linkage.png)

> Cards are rendered by AstrBot's `html_render`. Without a Playwright environment they fall back to plain text automatically, with no loss of functionality.

## Quick start

**Option 1: Plugin marketplace** (AstrBot ≥ 4.5)
WebUI → Plugins → Install from repo, and enter `https://github.com/Percent-51/astrbot_plugin_stock_demo`

**Option 2: Manual**

```bash
cd <AstrBot 根目录>/data/plugins
git clone https://github.com/Percent-51/astrbot_plugin_stock_demo
```

Then reload from the WebUI plugins page, or restart AstrBot.

**Configure the group ID** (pick one):

- WebUI → Plugin config → put your group ID in `group_id` (recommended)
- Or edit `GROUP_ID = "123456789"` at the top of `main.py`

> ⚠️ **No group ID = the plugin stays completely silent.** `on_message` contains `if gid != self.group_id: return`, so private chats and other groups are never answered. Seeing `[StockDemo] 还没填群号！` in the startup log means this is the problem.

After restarting, send `小堡股市：规则` in the group — if it replies, you're up and running.

## Commands

| Command | What it does |
|---|---|
| `小堡股市：行情` | Quote card (6 stocks + change % + volatility profile + delisting progress) |
| `小堡股市：联动` | Linkage card (how much each activity fed which stock today, plus heat bars) |
| `小堡股市：资讯` | Replay of the last 5 random events |
| `小堡股市：买 XBK 200` | Buy |
| `小堡股市：卖 XBK 100` | Sell |
| `小堡股市：持仓` | Holdings breakdown + unrealized P/L |
| `小堡股市：排行` | Total assets leaderboard |
| `小堡股市：排行 今日` | Today's return leaderboard |
| `小堡股市：规则` | Rules |

The prefix is optional: `买 XBK 200` works too. To change it, edit `CMD_PREFIXES` in `main.py`.

A 0.3% fee applies in both directions and goes entirely into the treasury, which pays dividends to XBK holders every night at 22:05.

## ⚠️ Linkage is 0 right after install — that's expected

Prices move on their own from noise + random events + black swans, but **linkage is empty by default** — the plugin has no idea what activities your bot has or where the data lives. You wire that up yourself:

```python
# main.py 里搜 SOURCES = {
SOURCES = {
    "checkin":  lambda day, gid: _read_json(DATA / "checkin.json").get(day, 0),
    "game_soup": lambda day, gid: _read_json(DATA / "games.json")[gid]["day_counts"][day]["soup"],
    "bank_dep":  _zero,   # 没这个玩法就留空函数
    ...
}
```

- One function per metric
## 自测

改完代码跑一下，不需要装 AstrBot：

```bash
python tests/冒烟回归.py
# ==== 89 PASS / 0 FAIL ====
```

覆盖：结构残留 / 数据源适配器 / 货币接口 / 定价 20 tick / 交易与手续费 / 分红 / 退市 / 文本输出 / 路由。

## 已知限制

- **单群**：一个实例只服务一个群。多群需要把 `self.group_id` 改成集合判断，见移植指南 §6
- **联动源要自己接**：不接就只有噪声行情
- **卡片需要 Playwright**：没有就降级纯文字
- **运行时数据落在 `data/plugin_data/<插件名>/`**，不在插件目录，升级不会丢

## License

[MIT](LICENSE)


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
