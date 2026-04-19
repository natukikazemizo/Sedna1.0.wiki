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
### 各機能の挙動
* ParticleSystem  
EmissionのFrame Start/End の指定がLink先で編集できないので、Linkしない方が良さそう。

### 全般
* ParticleのEmissionのFrame Start/EndはLink下での指定が必要