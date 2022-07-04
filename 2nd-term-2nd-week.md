# 今回のテーマ

- シーンをまたいで値を渡す
- ゲームデータを保存する
- JSON という形式について知る

# 教材をセットアップする
1. 前回のプロジェクトがあるなら [2nd_term_2nd_week_exercise.unitypackage](https://github.com/dsuz/programming-exercise-2022/raw/master/Unity%20Packages/2nd_term_2nd_week_exercise.unitypackage) をダウンロードし、インポートする
   - なければ新しいプロジェクトを作ってダウンロード・インポートする
2. File メニュー → Build Settings... を選び、Scenes In Build に "/Assets/2-2 Data in Scenes/1 static pattern/" の中にある 2 つのシーンを追加する

# 解説

シーンをまたいで値を渡すには、以下の方法がある。

1. static 変数に入れて保存し、別のシーンでそれを取り出す
2. Unity の DontDestroyOnLoad 関数を使うと値の入った GameObject をシーン切り替え時に破棄させないようにすることができる。これを利用して別のシーンでそこから値を取り出す
3. Unity の PlayerPrefs クラスを使って、データをストレージに保存する

これらの方法をひとつずつ試してみましょう。

## static 変数を使う方法

"static 1" シーンを開いて、名前を入れて Start ボタンを押すとシーンが切り替わる。この時、切り替わった先のシーンで「前のシーンで入力した名前」が表示される。これはシーンをまたいでデータを渡していることになる。

### 課題 1（5点）

"static 1" シーン上に Bird という GameObject がある。static 2 シーン上にも同じ名前の GameObject がある。シーンが static 1 から static 2 に切り替わった時、Bird が同じ位置にいるように修正せよ。ただし、シーン上の GameObject の位置を合わせるようにシーンを編集するのではなく、座標情報がシーンをまたぐようにプログラミングすること。

## DontDestroyOnLoad() 関数を使う方法

"/Assets/2-2 Data in Scenes/2 DontDestroyOnLoad pattern/" の中にある２つのシーンを Scenes In Build に追加し、"DDOL 1" シーンを開いて、先と同じように名前を入れて Start ボタンを押し、動作を確認せよ。

static 変数を使う方法と比べると、以下のような違い（メリット・デメリット）がある。

1. GameObject がシーンをまたぐので、コンポーネントのメンバ変数を全て保持することができる
2. GameObject がシーンをまたぐので、[SerializeField] でシーン内のオブジェクトを参照するやり方が使いにくい
3. 各シーンに DontDestroyOnLoad() するオブジェクトを置いておくことにより、各シーンに対する設定をそれぞれの GameObject に設定することができる。これを工夫すると開発効率が上がるでしょう。
4. 各シーンに DontDestroyOnLoad() するオブジェクトを置いておくならば、そのオブジェクトが重複しないように「Start() または Awake() の中で、『既にある場合は自分自身を破棄する』といった処理をする」など工夫する必要がある

### 課題2（5点）

課題 1 と同じように、DDOL 1 に Bird プレハブを置き、シーンが切り替わっても同じ位置に Bird がいるようにせよ。ただし、「最も簡単な方法」を探すよう努めること。

## PlayerPrefs クラスを使う方法

"/Assets/2-2 Data in Scenes/3 PlayerPrefs pattern/" の中にある２つのシーンを Scenes In Build に追加し、"PlayerPrefs 1" シーンを開いて、先と同じように名前を入れて Start ボタンを押し、動作を確認せよ。

先の 2 つの方法に比べると、以下の違いがある。

1. ストレージ（Windows の場合はディスク）に保存されるので、アプリケーションを終了してもデータは保存される
2. プログラムは非常に簡単であり、PlayerPrefs.SetXX 関数でキーを指定して値を保存し、PlayerPrefs.GetXX 関数でキーを指定して保存した値を読み込むだけである
3. 保存できるデータ型が限定されている (string, float, int のみ)
4. たくさんのデータを保存・読み込みしたい時には SetXX 関数と GetXX 関数をたくさん呼ばなければならない

### 参照

リファレンス - [PlayerPrefs クラス](https://docs.unity3d.com/ja/current/ScriptReference/PlayerPrefs.html)

### 保存場所

リファレンスに書かれているように、Windows 上ではレジストリに保存されている。レジストリを操作するにはレジストリ エディタを使うが、レジストリのデータを誤って書き変えたり削除したりすると Windows の動作に重大な影響を与えることがあるので、レジストリの操作は十分に注意すること。

他のプラットフォームではそれぞれ別の保存方法をとっているので、各プラットフォームごとに保存場所の調べ方を知っておく必要がある。

## JSON を使う方法

PlayerPrefs クラスを使った方法では、限られた型の値を一つずつしか保存・読み込みできないという問題がある。しかし、ゲームや Web でよく使われる JSON というフォーマットで「クラスのデータを文字列に変換（シリアライズ）する」ことができる。これを利用すると、クラスのデータを丸ごと文字列にして、PlayerPrefs を使って簡単に文字列として保存することができる。

JSON そのものについては非常にポピュラーなので、特に参照先は指定しない。[C# to JSON Converter](https://csharp2json.io/) などオンラインの変換アプリもたくさんある。

Unity で JSON <--> クラスのインスタンス のシリアル化・逆シリアル化をするには [JsonUtility クラス](https://docs.unity3d.com/ja/current/ScriptReference/JsonUtility.html)を使う。FromJson, ToJson という static 関数が用意されているので、これらを呼び出すだけである。

ただし、[JsonUtility.FromJson 関数](https://docs.unity3d.com/ja/current/ScriptReference/JsonUtility.FromJson.html)の説明にあるように、シリアル化をするクラスには以下のような条件がある。

1. クラスの属性が [Serializable] であること
2. シリアル化するメンバ変数は public または [SerializeField] 属性であること
3. あまり複雑な型は扱えない
   - メンバ変数が Vector3 程度なら問題ない
   - 配列、Dictionary、List はシリアル化できない（ToJson() で変換しようとすると空データが返される）

このように Unity に組み込まれている JsonUtility は簡易なものなので、より複雑なデータをシリアル化したい場合は以下のような別のライブラリ（アセット）を使うこともできる。

- [Json & MessagePack Serialization](https://assetstore.unity.com/packages/tools/network/json-messagepack-serialization-59918)
- [MessagePack for C#](https://github.com/neuecc/MessagePack-CSharp/releases)

# 課題 3（20点）

自分で作っているゲーム プロジェクトで「シーンをまたいだ値の受け渡し」または「データの保存」の機能を追加せよ。
