# 命名規則
## ボーン
| 法則 | 目的 | 使用例 |
| ------------- | ------------- | ------------- |
| .L | 左側 | 左目：Eye.L |
| .R | 右側 | 右目：Eye.R |
| .XY | XZ平面方向に動かす | 上唇の左側のXZ平面方向の変形用：LipTop_T.XZ.L |
| .Z | Y軸方向に動かす | 上唇の左側のY軸方向の変形用：LipTop_T.Y.L |
| _C | 親子関係をon/off | 左手と腕の親子関係をon/onn：Hand_C.L |
| _T | IKのTarget  | 頭蓋骨のTarget：Scull_T |
| _P  | IKのPoleTarget  | 頭蓋骨のPoleTarget：Scull_P |
| _Pos  | 位置指定用 | 頭蓋骨の移動用:Scull_Pos |
| Head  | 体の中心に近いボーン※1 | 左大腿骨の頭部:ThighHead.L |
| End  | 体の中心から遠いボーン※2 | 左側口の端:LipTop.End.L |
| Top  | 上側 | 上まぶた:EyelidTop |
| Bot  | 下側 | 下まぶた:EyelidBot |
| Size  | 拡大／縮小用 | 胸部を拡大／縮小するためのボーン:Rib_Size_T |
| CtrlRoot_  | コーントロールボーンの親ボーン用 |眉のコントロールボーンの親ボーン:CtrlRoot_Eyebow_T.L|
### 特記事項
※1 Headと「あたま」で名前が被るので，「あたま」のボーンには"Scull"と命名している。 
※2 獣人をモデリングしていく予定で，Tailと「尻尾」のボーンの名前が被るので，"End"の表現を使っている。
