# アニメーションの作り方
## この項の内容  
一歩で8フレーム1周期で16フレームの走るアニメーションの作り方を説明します。

### Layout:Posingを選択します。
![Select Posing](images/Layout_Posing.PNG)


![Posing](images/Layout_Posiong_All.PNG)

### エクストリーム(Frame1)のポーズを作ります
[参考:CtrlBones](CtrlBones)

![Run Frame1](images/CreateRun_Frame1.PNG)

### エクストリーム(Frame9)にFrame1のポーズを反転コピーします  
Frame1のポーズをコピー→Frame9を選択して[Ctrl + Shift + V](左右反転コピー)
![Run Frame9](images/CreateRun_Frame9.PNG)

### パッシングポジション(Frame5)のポーズを作ります
![Run Frame5](images/CreateRun_Frame5.PNG)

### 中割りをします
![Run Frame4 take0](images/CreateRun_Frame4_before.PNG)  
![Run Frame4 take1](images/CreateRun_Frame4_after.PNG)  
![Run Frame4 take2](images/CreateRun_Frame4_after_02.PNG)  

### ポーズの左右反転コピーを実施します。  
flip_next_paste_pose.py で
START_FRAME = 1  
END_FRAME = 8  
を指定し，実行する。  
![flip_next_paset_pose](images/flip_nest_paste.PNG)

### 髪のカウンターアクションを設定します
![Hair Counter Action](images/Run_Hair_Pose.PNG)

### チェック・修正します
![Check Before](images/CreateRun_Check_0000.png)
![Check After](images/CreateRun_Check_0010.png)

### レンダリングします
![Check Before](images/Layout_Rendering.PNG)
![Check After](images/Layout_Rendering_All.PNG)


### 動画編集ソフトでアニメGifファイル化します
![png files](images/CreateRun_PNGS.PNG)

### 動画は完成
![run](animations/RunFury.gif)


