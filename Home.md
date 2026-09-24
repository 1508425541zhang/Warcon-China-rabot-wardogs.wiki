
<body>
<!--StartFragment-->
参数 | 当前真实状态
-- | --
kpmBands 180秒 KPM 档位 | ✅ 真接通
uniqueVictimBands 独立受害者 | ✅ 真接通
reportBands 独立举报人数 | ✅ 真接通
repeatWindowMinutes | ✅ 真接通
repeatSecond / repeatThird | ✅ 真接通
repeatBoth5 / repeatBoth6 | ✅ 真接通
repeatKo 再次达到 AUTO_KO 加分 | ❌ 没接，因为 repeatAutoKo 永远传 false
headshotMinKills | ❌ 没接
headshotMinPct | ❌ 没接
headshotMax | ❌ 没接
penetrationMinKills | ❌ 没接
penetrationMinPct | ❌ 没接
penetrationMax | ❌ 没接
burstMax 短时爆发 | ❌ 没接
steamPriorCap | ❌ 没接
recentVac / oldVac | ❌ 没接
recentGameBan / oldGameBan | ❌ 没接
lowPlaytimeHours | ❌ 没接
lowPlaytimeKpm | ❌ 没接实际游戏时间输入
lowPlaytimePoints | ❌ 没接
passiveWatchThreshold | 🟡 接了，但只决定风险等级名称
activeWatchThreshold | 🟡 接了，但只决定风险等级名称
koThreshold | 🟡 接了，会创建 CASE、保存证据、Discord 提醒；不会踢人
quarantineThreshold | 🟡 只产生 AUTO_QUARANTINE_ELIGIBLE 等级，不会隔离
quarantineDays | ❌ 现在基本没有实际作用，因为隔离动作根本没实现
mode | 🟡 有代码，但只能是 dry_run；设置成 enforce 会直接报错

<!--EndFragment-->
</body>
</html>