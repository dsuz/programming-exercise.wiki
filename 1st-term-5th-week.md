# 今回のテーマ

1. トラブルシューティング

# 教材をセットアップする
1. 前回のプロジェクトがあるなら [5th_week_exercise.unitypackage](https://github.com/dsuz/programming-exercise-2022/raw/master/Unity%20Packages/5th_week_exercise.unitypackage) をダウンロードし、インポートする
   - なければ新しいプロジェクトを作ってダウンロード・インポートする
2. Project ウィンドウからシーン Assets/5-TroubleShooting/Bird を探し、ダブルクリックして開く

# 課題

Bird シーンを開くと、画面上（Game ウインドウ上）に「どのようなものを作ったつもりか」が書いてあります。ただし、このシーンは実行しても画面上に書いてあるようには動きません。バグがあります。これらのバグを修正して、期待通りに動くように修正するのが今回の課題です。

## 課題1（5点）

シーンを実行し、上昇させるためにスペースキーを押しても上昇せず NullReferenceException がログに出力される。スペースキーを押したら上昇するように修正せよ。

## 課題2（5点）

実行中に、以下のエラーが時々出力される。このエラーが出力されないように修正せよ。


```
IndexOutOfRangeException: Index was outside the bounds of the array.
WallGenerator.Update ()
```

## 課題3（5点）

壁にぶつかるとゲームオーバーになり、画面に Game Over と表示されるように作っているはずが、壁にぶつかってもゲームオーバーにならない。
壁にぶつかったら画面に Game Over と表示されるように修正せよ。なお、その処理は BirdFlapController に書かれている。

## 課題4（5点）

ゲームオーバーになったら画面右上のカウンターに止まって欲しいのだが、止まらない。ゲームオーバーになったら画面右上のカウンターが止まるように修正せよ。
注意: Time.timeScale = 0; でも止められるが、その方法ではなく「カウンターのみ」を止めるようにすること。