# パチ太郎 釘ナビ

## パチ太郎への連携コード
- 仕様: パチ太郎 2026-12-10 版に合わせた
- 形: {"type":"pachitaro-sessions","v":1,"from":"kuginavi","sessions":[…]}("v":1 は据え置き)
- 各記録: xid / kind("pachi") / date / store / modelName / cash / stock / win / rotations / rotStart / rotEnd / payoutBalls / cashAsStock / hitCount / kakuhenCount / renchanCount / jitanCount / chargeCount / maxRenchan / senbare / senbareHit / holdAvg / holdN / overCount / sectionN / stroke / specialDay / dayFlags / stageIn / stageRot / stageLabel / rushTheory / rushN / rushRounds / rushActual / rushLoss / rushSpins
- 数値の項目は数値で出す。値が無い項目は null か、項目ごと出さない。
- stageIn / stageRot / stageLabel は、ステージ(プラススタート等)を数えた記録にだけ付ける。
- 右打ちの項目(rush…)は rushTheory がある記録にだけ付ける。
- workMinutes(稼働時間)は釘ナビでは記録していないため出さない。
- holdOut / holdOutRot(保留切れ)も出している(パチ太郎で使わなければ無視される)。

## 機種コード
釘ナビは機種コードを読み込むだけで、書き出しはしない。読める形: KNAV-M1: / KN2: (KN2S: はスロット用なので読み飛ばす)。文章の中に混ざっていても読める。
