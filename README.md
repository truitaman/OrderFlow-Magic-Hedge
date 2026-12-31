# Wick Magic Hedge

**One coin, two positions at the same time: one that wins when the price goes up, and one that wins when it goes down.** The bot looks after both, as one single business.

For Gunbot, on **Bitget, Bybit, AsterDex, Binance Futures, Hyperliquid and dYdX v4**. Current version: **v1.3.34**.

> 📖 **New here? Open the [step-by-step guide](https://github.com/truitaman/OrderFlow-Magic-Hedge/wiki).** It is written for people who have never used a trading bot. You do not need to know anything about charts or programming.

---

## What it does

Most bots choose one side: they bet the price will rise, or that it will fall. If they are wrong, they lose.

Wick Magic Hedge can hold both. The **LONG** earns when the price rises, the **SHORT** when it falls. Prices go up and down all day, and the bot tries to take a small profit from those movements on both sides.

What matters is the total. A LONG that loses 50 while the SHORT wins 80 is winning 30. The bot knows that, and manages both positions together.

## What is OrderFlow?

Most bots read **candles**: what the price has already done. OrderFlow reads what buyers and sellers are doing **right now**, from two sources at once:

- **The order book:** who is waiting to buy or sell, and how much.
- **The live trades:** who has really just bought or sold.

A big order in the book can be a bluff that disappears a second later. By comparing it with the real trades, the bot is not so easily fooled. It also learns by itself what a strong signal is for each coin.

As far as we know, the Wick Magic family is the only one for Gunbot that puts all of this together in one strategy. ➡️ [Read how it works](https://github.com/truitaman/OrderFlow-Magic-Hedge/wiki#what-is-orderflow)

## What makes it different

| Feature | What it means for you |
|---|---|
| 🧩 **You set up one pair** | The second one is created for you. |
| 🎛️ **Ready-made recipes** | Choose one of 9 presets. No need to understand 200 settings. |
| 💹 **It looks at the total** | You can close both sides when together they win, or lose, the amount you choose. |
| ⚖️ **It keeps the balance** | One side cannot run far ahead of the other if you do not want it to. |
| 🌊 **It reads the live market** | It looks at who is buying and selling now, not only at past prices, and learns the character of each coin. |
| 🛡️ **Several safety nets** | Emergency close before liquidation, stop loss in dollars, daily loss limit, protection against high funding fees. |

## Start in 5 steps

1. **Connect your exchange** to Gunbot.
2. **Add one pair**, for example `USDT-ETH-LONG`, with the strategy `wick-magic-hedge`.
3. **Choose the preset** `hedge_scalp`.
4. **Type your amounts:** how much money each side may use, the size of each order, and the loss at which everything must close.
5. **Save and start.** The bot creates the other side.

The guide has [every box with the value to type](https://github.com/truitaman/OrderFlow-Magic-Hedge/wiki#part-3-set-up-your-first-pair), for 500, 1,000, 2,000 or 5,000 dollars.

> 💡 In the first hours the bot only watches. It is studying the coin. This is normal.

## Which exchange?

| Exchange | What you need | Difficulty |
|---|---|---|
| **Bitget, Bybit, AsterDex** | One account | 🟢 Easy |
| **Binance Futures** | One account, with Multi-Assets Mode and Cross margin on | 🟡 Two extra switches |
| **Hyperliquid, dYdX v4** | Two wallets, both connected to Gunbot | 🟠 Some more preparation |

➡️ [Prepare your exchange](https://github.com/truitaman/OrderFlow-Magic-Hedge/wiki#part-2-prepare-your-exchange)

Gunbot guides to connect each one: [Bitget](https://www.gunbot.com/support/docs/exchange-setup/api-keys/bitget-api-key-creation/) · [Bybit](https://www.gunbot.com/support/docs/exchange-setup/api-keys/bybit-api-key-creation/) · [AsterDex](https://www.gunbot.com/support/docs/exchange-setup/api-keys/aster-api-configuration/) · [Binance Futures](https://www.gunbot.com/support/docs/exchange-setup/api-keys/binance-futures-api-key-creation/) · [Hyperliquid](https://www.gunbot.com/support/docs/exchange-setup/api-keys/hyperliquid-api-configuration/) · [dYdX v4](https://www.gunbot.com/support/docs/exchange-setup/api-keys/dydx-v4-api-configuration/)

## Which preset?

| You want | Choose |
|---|---|
| To start | **`hedge_scalp`** |
| Smaller profits, more often | `hedge_scalp_fast` |
| More entries | `hedge_scalp_aggressive` |
| Fewer trades, bigger goals | `hedge_institutional` |
| Something in between | `hedge_institutional_fast` |
| To lean with the trend | `hedge_scalp_hmb` or `hedge_scalp_fast_hmb` |
| One position at a time, no hedge | `orderflow_scalp_fast` or `orderflow_institutional_fast` |

➡️ [Compare the presets](https://github.com/truitaman/OrderFlow-Magic-Hedge/wiki#choosing-a-preset)

## The guide

| When | Read |
|---|---|
| **To get going** | [Before you start](https://github.com/truitaman/OrderFlow-Magic-Hedge/wiki#part-1-before-you-start) · [Your exchange](https://github.com/truitaman/OrderFlow-Magic-Hedge/wiki#part-2-prepare-your-exchange) · [Your first pair](https://github.com/truitaman/OrderFlow-Magic-Hedge/wiki#part-3-set-up-your-first-pair) · [Is it working?](https://github.com/truitaman/OrderFlow-Magic-Hedge/wiki#part-4-is-it-working) |
| **To understand it** | [How it works](https://github.com/truitaman/OrderFlow-Magic-Hedge/wiki#part-5-how-it-works) · [Reading the screen](https://github.com/truitaman/OrderFlow-Magic-Hedge/wiki#part-6-reading-the-screen) |
| **To get more out of it** | [Recipes: "I want to..."](https://github.com/truitaman/OrderFlow-Magic-Hedge/wiki#part-7-i-want-to) · [Every feature explained](https://github.com/truitaman/OrderFlow-Magic-Hedge/wiki#part-8-every-feature-explained) |
| **When you need help** | [Questions and problems](https://github.com/truitaman/OrderFlow-Magic-Hedge/wiki#part-9-questions-and-problems) · [All settings](https://github.com/truitaman/OrderFlow-Magic-Hedge/wiki#part-10-all-settings) · [What is new](https://github.com/truitaman/OrderFlow-Magic-Hedge/wiki#what-is-new-since-v1316) |

## Get it

You need a Gunbot license (Ultimate, Defi or Unlimited).

- 🛒 **[Buy Wick Magic Hedge](https://checkout.gunbot.com/crazymop/wmhedge)**
- 💬 **[Join the Telegram group](https://t.me/+xQtQ9Y4AOc9lZTNk)** for questions and news
- 🤖 No Gunbot yet? **[gunbot.com](https://www.gunbot.com/)**

---

> ⚠️ **Futures trading can lose money, sometimes quickly. Holding both sides reduces some risks, it does not remove them.** Start small, use low leverage, and never use money you need. This is not financial advice.
