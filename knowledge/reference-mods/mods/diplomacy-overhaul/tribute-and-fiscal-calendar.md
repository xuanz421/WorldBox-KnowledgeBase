---
title: 外交大修 0.14.0 贡赋、军饷与分国年结
---

# 贡赋、军饷与分国年结

证据为本机 `Mods/DiplomacyOverhaul/` 的 0.14.0 源码。

## 贡赋落账

1. `Treasury.PayTribute` 从城主 loot 计算应贡。未上缴的部分约一半放城市仓库、余量入城主钱包。国王存在时取应贡的 20% 作为国王 loot，其余进入国库路径，随后分类记录 `Tax` 和 `King`（`Code/Economy/Treasury.cs:15-21,264-281`）。
2. `Treasury.Income` 先给直属宗主抽取一笔，再记本国净额。宗主分成对整数以下部分作概率取整，调用 `Add` 直接入宗主库并记 `Tribute`，附庸侧另记 `Overlord`。此入口的国库分成只走一层。余额存 `vd_treasury`，城市上缴与分类账分别写 City/Kingdom 的 custom data（`Code/Economy/Treasury.cs:15,46-75`、`Code/Economy/Ledger.cs:24-47`）。
3. 普通行为入口通过 `payTributeToKing` Prefix，年度 `CollectAll` 也会直接调用 `PayTribute`，并允许在王位空悬时以空国王参数结算。已扣清 loot 的城主会被后一入口跳过（`Code/Economy/Treasury.cs:266-312`）。

## 年度是每国自己的结算区间

`WarManager.update` 的 Postfix 在月度 gate 后运行 `SettleDue`。国家 ID 取模确定当年结算月，`vd_year_settled` 持久化已处理年份。若追到落后超过一个年度的国家，本月执行一次当前年结。常规过程把批次设为当前单一国家后依次处理各系统，最后恢复先前批次（`Code/Core/Clock.cs:22-58,63-95,120-131`）。

财政顺序为收贡、付饷、`Ledger.CloseYear`、军械、建筑与营建。年账复制和清除本期分类金额，并跟随该国同步城税。因此结账之后同次调度发生的军械或营建记到下一账期的 `ThisYear`。甲国和乙国的 `LastYear` 也可能在不同月份滚动，跨国合计需要保留观察时间与所属账期（`Code/Core/Clock.cs:74-89`、`Code/Economy/Ledger.cs:33-38,56-97`、`Code/Military/Armory.cs:94-104`、`Code/Economy/Works.cs:330`）。

## 军饷是未来招募的输入

地方兵扣城市 gold，禁军由 `Guard.Pay` 扣国库。应付包括旧欠款，实际未付形成涣散值，进而影响逃散与属性，并作为下次招募 gate 的输入。招募检查禁军和地方军两条额度与支付路径，卫戍 Postfix 负责给已转为 Warrior 的 Actor 分类（`Code/Economy/Treasury.cs:185-214,228-258,317-330`、`Code/Military/Guard.cs:126-154,458-477,645-654`）。

## 可复用做法与验证边界

按实体稳定 ID 错峰、把结算区间与明确的滚动点绑定，以及把欠饷作为后续入伍条件，均有独立参考价值。`Clock.Run` 捕获并上报各阶段异常，普通的阶段失败仍可能让外层写本年已结标记。复用此设计时要区分缺失记录、完成标记和实际余额。本次未运行故障注入或联用测试（`Code/Core/Clock.cs:53-57,111-117`）。
