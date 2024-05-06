# Blender関連知識（仮）

## Blender導入時ノウハウ
[Blender 4.0.0](Blender_004_00_00)

## Link関連動作メモ 
### Linkしてproxy作成したArmatureの挙動
〇反映される  
×反映されない  
| 項目 | 反映 | 備考
|-- | -- | -- |
| モディファイア | × |  
| ボーンのレイヤー | 〇 |  
| ボーンのIK設定 | × |  
| CollectionのIndirect Only指定 | × |  
### 全般
* ParticleのEmissionのFrame Start/EndはLink下での指定が必要