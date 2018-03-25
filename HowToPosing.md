# ※大幅修正予定 ポージングの仕方
## 基本的な使い方
* Jody_Armature を Pose Mode で操作することにより，ポージングをします。
* ボーンの位置を元に戻すには，ポージングモードで，ボーンを選択して Alt + G を押下。
* コントロールボーンの色  
緑色のボーンは右半身のコントロール用です。  
赤色のボーンは左半身のコントロール用です。
緑赤のボーンは正中線のコントロール用です。  
黄色のボーンは正中線上のオブジェクトのコントロール用です。  
![CtrlBoneColors](../blob/master/picts/6000_manual/0010_posing/0010_basic/CtrlBoneColors.PNG?raw=true)
## Armature Layer
* layers[0]
<table>
<tr>
<td>○</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

前髪のコントロールボーンです。  
![frontHair](../blob/master/picts/6000_manual/0010_posing/0020_Layers/frontHair.PNG?raw=true)

* layers[1]
<table>
<tr>
<td></td><td>○</td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

側面の髪のコントロールボーンです。  
現在未使用です。  
![sideHair](../blob/master/picts/6000_manual/0010_posing/0020_Layers/sideHair.PNG?raw=true)


* layers[2]
<table>
<tr>
<td></td><td></td><td>○</td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

後ろ髪のコントロールボーンです。
![backHair](../blob/master/picts/6000_manual/0010_posing/0020_Layers/backHair.PNG?raw=true)


* layers[3]
<table>
<tr>
<td></td><td></td><td></td><td>○</td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

アホ毛のコントロールボーンです。  
現在未使用です。  
![topHair](../blob/master/picts/6000_manual/0010_posing/0020_Layers/topHair.PNG?raw=true)


* layers[4]
<table>
<tr>
<td></td><td></td><td></td><td></td><td>○</td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

髪と顎のボーンです。  
ポージングでは使用しません。  
![headBones](../blob/master/picts/6000_manual/0010_posing/0020_Layers/headBones.PNG?raw=true)


* layers[5]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td>○</td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

未使用です。

* layers[6]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td>○</td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

未使用です。

* layers[7]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>○</td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

未使用です。

* layers[8]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td>○</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

スカート用のボーンです。  
現在未使用です。
![SkirtBones](../blob/master/picts/6000_manual/0010_posing/0020_Layers/SkirtBones.PNG?raw=true)


* layers[9]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td>○</td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

地面の方向のコントロール用ボーンです。  
![HorizonControl](../blob/master/picts/6000_manual/0010_posing/0020_Layers/HorizonControl.PNG?raw=true)

* layers[10]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td>○</td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

上半身のコントロール用ボーンです。  
![upperBody](../blob/master/picts/6000_manual/0010_posing/0020_Layers/upperBody.PNG?raw=true)


* layers[11]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td>○</td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

両腕のコントロール用ボーンです。  
![ctrlArms](../blob/master/picts/6000_manual/0010_posing/0020_Layers/ctrlArms.PNG?raw=true)


* layers[12]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td>○</td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

両手で物を持つ場合に，左手で右手をコントロールするためのボーンです。  
![ctrlAnotherHand_L](../blob/master/picts/6000_manual/0010_posing/0020_Layers/ctrlAnotherHand_L.PNG?raw=true)


* layers[13]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td>○</td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

両手で物を持つ場合に，右手で左手をコントロールするためのボーンです。
未実装です。
![ctrlAnotherHand_R](../blob/master/picts/6000_manual/0010_posing/0020_Layers/ctrlAnotherHand_R.PNG?raw=true)


* layers[14]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td>○</td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

現在未使用です。  

* layers[15]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>○</td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

現在未使用です。


* layers[16]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td>○</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

顔のコントロールボーンです。  
![ctrlFace](../blob/master/picts/6000_manual/0010_posing/0020_Layers/ctrlFace.PNG?raw=true)


* layers[17]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td>○</td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

舌のコントロールボーンです。  

![ctrlToung](../blob/master/picts/6000_manual/0010_posing/0020_Layers/ctrlToung.PNG?raw=true)


* layers[18]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td>○</td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

現在未使用です。  

* layers[19]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td>○</td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

顔のボーンです。  
ポージングでは使いません。  

![faceBones](../blob/master/picts/6000_manual/0010_posing/0020_Layers/faceBones.PNG?raw=true)


* layers[20]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td>○</td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

舌のボーンです。  
ポージングでは使用しません。  

![toungBone](../blob/master/picts/6000_manual/0010_posing/0020_Layers/toungBone.PNG?raw=true)


* layers[21]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td>○</td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

体のボーンです。  
ポージングでは使用しません。  
![bodyBones](../blob/master/picts/6000_manual/0010_posing/0020_Layers/bodyBones.PNG?raw=true)


* layers[22]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td>○</td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

現在未使用です。

* layers[23]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>○</td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

髪と服の波送りのコントロールボーンです。
現在調整中です。

![wave](../blob/master/picts/6000_manual/0010_posing/0020_Layers/wave.PNG?raw=true)


* layers[24]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td>○</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

現在未使用です。

* layers[25]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td>○</td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

現在未使用です。


* layers[26]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td>○</td><td></td><td></td><td></td><td></td><td></td>
</tr>
</table>

下半身のコントロールボーンです。  

![lowerBody](../blob/master/picts/6000_manual/0010_posing/0020_Layers/lowerBody.PNG?raw=true)


* layers[27]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td>○</td><td></td><td></td><td></td><td></td>
</tr>
</table>

現在未使用です。  


* layers[28]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td>○</td><td></td><td></td><td></td>
</tr>
</table>

現在未使用です。  


* layers[29]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td>○</td><td></td><td></td>
</tr>
</table>

現在未使用です。  



* layers[30]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td>○</td><td></td>
</tr>
</table>


現在未使用です。  



* layers[31]
<table>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan = "2">
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>○</td>
</tr>
</table>

手足の指のコントロールボーンとドライバのスイッチボーンです。

![switches](../blob/master/picts/6000_manual/0010_posing/0020_Layers/switches.PNG?raw=true)

