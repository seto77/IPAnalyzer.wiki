### 複数のファイルを選択し、それらを一次元プロファイルに変換し保存する
```python
#まずファイルの名前(複数可)を取得
filelist = IPA.File.GetFileNames()
#filelistをfor文で回す
for filename in filelist:
  #拡張子がstlの場合
  if filename.endswith('.stl'):
    #ファイルを読み込む
    IPA.File.ReadImage(filename) 
    #GetProfile前に中心検索したい場合はTrueに。したくない場合はFalseに。
    IPA.Profile.FindCenterBeforeGetProfile = True
    #GetProfile前にスポット検索したい場合はTrueに。したくない場合はFalseに。
    IPA.Profile.FindSpotsBeforeGetProfile = True
    #GetProfile後にプロファイルをファイル保存したい場合はTrueに。したくない場合はFalseに。
    IPA.Profile.SaveProfileAfterGetProfile = True
    #CSV形式で保存したい場合はTrueに。他には、SaveProfileAsTSV, SaveProfileAsPDIがある。
    IPA.Profile.SaveProfileAsCSV =True
    #GetProfileを実行し、指定したファイル名でにプロファイルをファイル保存。
    IPA.Profile.GetProfile(filename)
```
1. 