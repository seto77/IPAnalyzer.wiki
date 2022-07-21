Brute forceモードでは、各パラメータを絨毯爆撃的に変動させて、なるべく
・ピークが鋭く（=半値幅が小さい）
・d値のずれが小さい
ような最適値を探索します。

# 手順
## Step 1: 
画像データとパラメータを読み込ませて、「パラメータ校正（brute force）」をクリック

<img src="https://user-images.githubusercontent.com/44538886/180194930-bcefbf4f-7b61-4068-96d1-18bb29109411.png" width="400">
<img src="https://user-images.githubusercontent.com/44538886/180195396-1cd02fca-c45f-42e3-a506-6c11b64f21e0.png" width="600">

## Step 2: 
標準試料を選択。選択肢にない場合は、「Others」を選択し、手動入力してください。
## Step 3: 
Get profileでプロファイルを表示させる。
## Step 4: 
最適化に使いたくないピーク線はダブルクリックすると除外できます。
## Step 5: 
オプションを選択・設定して、Optimizeボタンを押すと、最適化が開始

# オプション
<img src="https://user-images.githubusercontent.com/44538886/180196763-e707ea11-5594-4cfe-876b-6d7d28b775e8.png" width="400">

各パラメータは、指定したステップ(Initial step)で、指定した範囲(Search range)を動きます。
例えば カメラ長の初期値が100mm、Initial stepが0.05mm、Search rangeが4の場合、99.80, 99.85, 99.90, 99.95, 100.00, 100.05, 100.10, 100.15, 100.20 mm の9(=Search range × 2 + 1)通りのカメラ長を試行します。

各パラメータの試行回数が N1, N2, N3 …の時、1サイクルの総試行回数は N1 × N2 × N3 ×… となります。上の例では、(4×2+1)×(4×2+1)×(3×2+1) ×(6×2+1)=7371回です。
つまり、 7371通りのパラメータ群を試して、最もピークが鋭くd値のずれが小さいパラメータ群を探します。
Search rangeの値を大きくすると、試行回数が多くなり1サイクルの時間が長くなるのでご注意ください。



