Welcome to the burger_war @ team ohirugohan wiki!

## サンプルコード
  ランダム走行するサンプルコード([randomRun.py](https://github.com/seigot/burger_war/blob/master/burger_war/scripts/randomRun.py))

```
cd ~/catkin_ws/src/burger_war/burger_war
cat scripts/randomRun.py
```

1ms周期でランダムにcmd_velをpublishしているようです。

## 自作コードを起動したい場合（python編）
１．自作コードMyRun.pyを作成

```
cd ~/catkin_ws/src/burger_war/burger_war
emacs scripts/MyRun.py
```

２．launchファイル名を変更

```
cd ~/catkin_ws/src/burger_war/burger_war/
emacs launch/your_burger.launch
　→node type=MyRun.py に変更する
```

３．launchする

```
cd ~/catkin_ws/src/burger_war
bash scripts/start.sh
```

## 利用可能なライブラリ
openCV <br>
※逐一追加予定 <br>
※その他一般的なライブラリもインストール手順が明確であれば利用可能と思います。

## burger_warルール
Burger War ルール：[burgerwar ルール](https://github.com/seigot/burger_war/blob/master/rulebook.md) <br>
Burger War フィールド図：[doc/burger_war_field.pdf](https://github.com/seigot/burger_war/blob/master/doc/burger_war_field.pdf) <br>
Burger War スペック：[doc/burger_spec.pdf](https://github.com/seigot/burger_war/blob/master/doc/burger_spec.pdf) <br>
運営側のFAQ：[運営側のFAQ](https://github.com/OneNightROBOCON/burger_war/blob/master/QA.md)

## トラブルシューティング
### ROS環境設定
sudo resdep init を実行時に "ImportError: No module named 'rosdep2'"が出る場合は
rosdep のインストールで解決
 sudo pip install -U rosdep

### シミュレータ起動
1. bash scripts/sim_with_judge.sh を実行時に、"ImportError: No module named 'defusedxml'" が出る場合は、<br>
defusedxmlのインストールで解決 <br>
  sudo pip install defusedxml <br>

2. bash scripts/sim_with_judge.sh を実行時に、下記エラーが出る場合は・・・・現在対応中
---------------------------------------------------------------------------------------------------
+ bash judge/test_scripts/init_single_play.sh judge/marker_set/sim.csv localhost:5000 you enemy <br>
=================RESET====================== <br>
curl: (7) Failed to connect to localhost port 5000: 接続を拒否されました <br>
---------------------------------------------------------------------------------------------------
