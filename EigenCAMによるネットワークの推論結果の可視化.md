ここでは、EigenCAMによるネットワークの推論結果の可視化を行う方法について説明する。
# 可視化の例（動画）
[![IMAGE](http://img.youtube.com/vi/_qhcaWcHzng/mqdefault.jpg)](https://youtu.be/_qhcaWcHzng)
# インストール
まず、EigenCAMを使用するために以下をインストールする。  
`pip3 install grad-cam`  
[pytorch-grad-cam](https://github.com/jacobgil/pytorch-grad-cam): grad-camのGitHub   

# 関連するファイル
`visualization_by_eigencam`ブランチに上がっている以下２つのファイルを用いることで、可視化した動画を得られる。
* scripts/EigenCAM_nav_cloning_node.py
* scripts/EigenCAM_nav_cloning_pytorch.py

# 実行手順
※　あまり理にかなったやり方ではないと思うので、各自のやり方に修正してください。
### 既存のモデルを用いる場合
* scripts/EigenCAM_nav_cloning_node.py  
打ち切りたいステップ数を決め、以下の`self.episode == 2000`を変更する。(デフォルトは2000)
```!
if self.episode == 2000:
    self.dl.save_cam_video() ## ここでEigenCAMにより可視化された動画が保存される
    os.system('killall roslaunch')
    sys.exit()
```
以下のコマンドで実行  
`roslaunch nav_cloning nav_cloning_sim.launch script:=EigenCAM_nav_cloning_node.py`

### 学習時の様子を可視化したい場合
* scripts/EigenCAM_nav_cloning_node.py  
以下の２箇所をコメントアウトする。
```!
### コメントアウト ###
#if self.episode == 0:
#    self.learning = False
#    #self.dl.save(self.save_path)
#    self.dl.load(self.load_path)
### コメントアウト ###

if self.episode == 60000:
    self.learning = False
    self.dl.save(self.save_path)
    #self.dl.load(self.load_path)

#if self.episode == 2000: ### ←コメントアウト
    self.dl.save_cam_video()
    os.system('killall roslaunch')
    sys.exit()
```
以下のコマンドで実行  
`roslaunch nav_cloning nav_cloning_sim.launch script:=EigenCAM_nav_cloning_node.py`

# 動画と画像の保存場所
保存場所はそれぞれ以下の通りである。
* 画像の保存場所
`nav_cloning/eigen/normal_network_frames/{実行した時間}/~.png`
* 動画の保存場所
`nav_cloning/eigen/normal_network_videos/{実行した時間}/eigen_cam_video_normal_network.mp4`

