# 今回のテーマ

- ルートモーション (Root motion)
- Animator transition（遷移）

# 教材をセットアップする
1. 前回の続きです。前回の課題を使います。
2. [unity-chan.com](https://unity-chan.com/) から [DATA DOWNLOAD](https://unity-chan.com/contents/guideline/) → 2D へと進み、 [『コーゲンシティ・オールスターズ！』ユニティちゃんピクセルアートパック for アクションゲーム Vol.2](https://unity-chan.com/download/releaseNote.php?id=UnityChanPixelArtPackVol2) の最新バージョンをダウンロードしてインポートする
3. [2nd_term_4th_week_exercise.unitypackage](https://github.com/dsuz/programming-exercise-2022/raw/master/Unity%20Packages/2nd_term_4th_week_exercise.unitypackage) をダウンロードしてインポートする

# ルートモーション

## ルートモーションとは

まずは、「ルートモーションがないと何が困るのか」を見ていきましょう。

前回の課題２（スイッチを踏むとドアが開く）を例とします。Door オブジェクトを移動してみましょう。少し左に動かしてもよいし、次の画像のように、スイッチとドアを上の階に移動してもよいです。

![](https://user-images.githubusercontent.com/4126881/131504644-81f7c8c8-42a4-4f69-96ba-8c3d69820e51.png)

この状態で実行して、スイッチを踏んでください。ドアがとんでもない位置に現れたと思います。そうなっていない人は、こういう問題を考慮した作り方ができていた、ということです。

ドアが変な位置に移動したのは、「アニメーションに絶対座標が記録されていた」ためです。これではドアが移動できません。いろいろな場所にスイッチとドアを配置したくても、その度にアニメーションをつくらなければいけません。

本来であれば、ドアやスイッチをプレハブにしていろいろな場所に配置したいはずです。

実際は、それはできます。アニメーションを「相対的に移動させる」ように作ればよいです。どこから相対的に移動したいか？それはおそらく「アニメーションする前の位置」ですね。ただ、最初の位置を記録することはできません。ではどうすればよいでしょうか。

このような時に「ルートモーション」を使います。ルートモーションは「アニメーションのルート」からの相対位置にアニメーションさせることができます。「アニメーションのルート」とは、「Animator コンポーネントがアタッチされている GameObject」です。

## ルートモーションの設定方法

以下のようにしてルートモーションを有効にします。ポイントは「Animator のルートモーションの設定を有効にする」「Position を動かすアニメーションではアニメーション ルートではなく子を動かす」ことです。

1. Door オブジェクトの名前を DoorSprite に変える
2. 新しく空のオブジェクトを作り、名前を Door にする
3. DoorSprite を Door の子にして、位置を調整する
   - 以下のように調整します。Door を原点に置いて作業するとよいでしょう。
   - ![](https://user-images.githubusercontent.com/4126881/131506872-68de667f-37d1-4db3-bfe6-66804bfdf127.gif)
4. Animator コンポーネント、AudioSource コンポーネントを DoorSprite から Door に移動する
   - Copy Component -> Paste Component As New して、元のコンポーネントを Remove Component するとよいでしょう
5. Animator コンポーネントの Apply Root Motion プロパティを true に設定する
   - ![](https://user-images.githubusercontent.com/4126881/131507484-5ef25735-9f2d-402c-85c5-7fd0b189e57f.png)
6. この状態で「ドアが開くアニメーション」を録画する
   - 録画しようとすると以前の設定値のせいで変な場所に移動してしまうので、<u>録画する前に</u> Animation の Position プロパティを削除します
   - <u>アニメーションで動かすのは DoorSprite です。Door ではありません。</u>
7. DoorSwitch が踏まれた時に発動する関数を設定し直す
   - 今まで割り当てられていたコンポーネントが移動してしまったため、割り当て直さなければいけません
8. Door を適当な場所に移動する
9. 実行して DoorSwitch を踏む

これで、「Door をどこに移動してもアニメーションで開く」ようになったはずです。こうしておけば、DoorSwitch と Door をプレハブにしておいて、Door Switch と Door を UnityEvent で関連付けることにより、いろいろな場所に「スイッチで開くドア」を作ることができます。

## その他

ルートモーションは Transform に対して有効です。つまり、Rotate, Scale に対しても有効です。ルートモーションは「ルートからの相対的な値を使ってアニメーションをさせる」ことができますが、親子で相対的な値を取るのは Transform だけです。ちなみに「親子関係」も Transform によって管理・制御されています。

それ以外のコンポーネントの値は、親子で相対的な値を取ることはありません。従って、ルートモーションのことを考える必要はありません。

Transform コンポーネントの値をアニメーションさせたい時は要注意です。絶対的な値でアニメーションさせたいのか、相対的な値でアニメーションさせたいのかを考える必要があります。

## まとめ

1. ルートモーションを使うと、アニメーションのルートからの相対座標にアニメーションさせることができる
2. アニメーションのルートとは Animator コンポーネントが追加されている GameObject である
3. ルートモーションを有効にするには、Animator コンポーネントの Apply Root Motion にチェックを入れる

# Animator Transition

これまでアニメーションを切り替えるには Animator.Play(string state) 関数を使ってステートを直接指定していたが、アニメーションを切り替える方法はもう一つあります。条件 (condition) を使った遷移 (transition) です。

## 遷移を観察する

SimpleTransition シーンを開き、Animator ウインドウを出す。Hierarchy から Holger を選ぶと Animator ウインドウに Animator Controller の設定が表示される。

この状態でシーンを実行し、Animator ウインドウから Parameters の SpeedX, IsGrounded を操作して、ステートが切り替わる様子と再生されるアニメーションを見てみましょう。

![](https://user-images.githubusercontent.com/4126881/131523260-d6e31212-e7fd-497f-8f99-9f62ed7a67ea.png)

ステートが切り替わり、各ステートに関連付けられたアニメーションが切り替わる様子が見られるでしょう。ステート グラフ（ステート図）の中にある白い矢印には、以下のように遷移する条件が設定されています。

![](https://user-images.githubusercontent.com/4126881/131525695-2a36ffd2-f320-46c3-9151-612f830bb56f.png)

条件 (conditions) がどのように設定されているかは、白い矢印をクリックして選択すると、Inspector ウインドウに表示されます。

![](https://user-images.githubusercontent.com/4126881/131527362-2696f87a-e2a9-47a4-9628-346d3135a92d.png)

Idle -> Run に遷移する条件が、SpeedX（X軸方向の速さ）が 0.3 以上であることがわかります。

このように、条件によってステートを遷移させる仕組みの事を[有限オートマトン](https://ja.wikipedia.org/wiki/%E6%9C%89%E9%99%90%E3%82%AA%E3%83%BC%E3%83%88%E3%83%9E%E3%83%88%E3%83%B3)あるいは[ステート マシン](https://docs.unity3d.com/ja/2019.4/Manual/StateMachineBasics.html)と呼びます。Unity の Animator Controller で使っているステートマシンは[アニメーションステートマシン](https://docs.unity3d.com/ja/2019.4/Manual/AnimationStateMachines.html)と呼びます。「ステートマシン」という言葉・機能はアニメーション以外でも汎用的に使われます。例えば Unity では [Visual Scripting にもステートマシンの機能があります](https://www.google.com/search?q=unity+visual+scripting+state+machine)。

次に、Animator Controller のパラメーターをスクリプトから制御しなければなりません。Holger オブジェクトには PlatformPlayerController2D コンポーネントがアタッチされていますが、無効になっているので有効に切り替えましょう。このスクリプトの LateUpdate() 関数の中で、以下のように Animator コンポーネントを通じてパラメーターを設定しています。

```c#
m_anim.SetFloat("SpeedX", Mathf.Abs(m_rb.velocity.x));
m_anim.SetFloat("SpeedY", m_rb.velocity.y);
m_anim.SetBool("IsGrounded", m_isGrounded);
```

Animator Controller のパラメーターには、以下の４通りの型があります。それぞれ違う関数を使ってパラメーターをセットする必要があります。

- Float - Animator.SetFloat()
- Int - Animator.SetInt()
- Bool - Animator.SetBool()
- Trigger - Animator.SetTrigger()

詳しくは[アニメーションパラメーター](https://docs.unity3d.com/ja/2019.4/Manual/AnimationParameters.html)の説明を参照してください。ここにはパラメーターを追加する方法も説明されています。

SimpleTransition シーンを実行し、A/D とスペースで操作するとアニメーションが切り替わります。実行中のアニメーション ステートの様子も見ながら操作するとより理解できるでしょう。

## 遷移を追加する

SimpleTransition で使っている Animator Controller (HolgerSimple) は、走っている時にジャンプしてもアニメーションが切り替わりません。これを「走っている時にジャンプしたらアニメーションがジャンプに切り替わる」ように遷移を追加しましょう。

1. Run ステートを右クリックして Make Transition を選ぶ
2. マウスの位置に矢印が伸びるので、Jump ステートにマウスを合わせてクリックで接続する
   - ![](https://user-images.githubusercontent.com/4126881/131533990-a5b3a76b-a7bb-41a4-853a-00558000ed1e.png)
3. Transition を以下のように設定する
   - ![](https://user-images.githubusercontent.com/4126881/131532347-000c7fd0-bfdf-4e1b-9727-88fb4e11cf8b.png)

ここで特に重要な設定は次のものです。

- Has Exit Time - これにチェックが入っていると、前のステート (Run) のアニメーションの再生が終わってから遷移します。今回はこのチェックは外します。なぜなら「ジャンプしたらすぐにアニメーションが切り替わって欲しい」からです。
- Exit Time/Transition Duration - ステートを切り替える時、どれくらい時間をかけて切り替えるかを設定します。これは即座に切り替わって欲しいので 0 にします。この値が 0 より大きい時、遷移の前後のアニメーションはブレンドされます。ブレンドの機能はスケルタルアニメーションや色を変化させたりなど「中間値」が存在する時は滑らかにアニメーションを遷移させることができますが、今回のようなスプライト アニメーションでは滑らかに繋ぐことはできないので大抵は 0 に設定します。
- Conditions - 遷移する条件を指定します。+ をクリックすると条件を増やすことができます。複数の条件を設定した場合は AND 条件とされます。OR 条件を指定したい時は、Transition をもう一本作ることで設定できます。

Transition が設定できたら、シーンを実行して「走っている時にジャンプしてもジャンプのアニメーションに切り替わること」を確認しましょう。思った通りに切り替わらない場合は、Transition の矢印の向きや、上の３つの「特に重要な設定」を見直しましょう。

## アニメーションパターンを増やす

今回使っている unity-chan.com のアセットは、もっと豊富なアニメーションが用意されています。ComplexTransition シーンを開いて実行してみましょう。

このシーンでは、以下のようなアニメーションパターンも使っています。

- 空中にいる時に「上昇」「滞空」「下降」の３種類のアニメーションパターンを使っている
- 「着地」のアニメーションを使っている
- 移動速度が遅い時は「歩く」が、速くなると「走る」

Animator Controller の設定は以下のようになっています。

![](https://user-images.githubusercontent.com/4126881/131537042-5e74d1a3-0b89-4668-93ae-c3f2241813b9.png)

このように、アニメーションのパターンが増えると、ステートマシンもどんどん複雑になるので、注意して設計・設定しましょう。複雑なステートマシンにうんざりして他の方法も学びたいという向上心があり、アニメーションに凝りたいという人は [SimpleAnimation](https://www.google.com/search?q=unity+simpleanimation) を使うことを検討してもよいでしょう。

# 課題

## 課題 1（10点）

前回の課題 3, 4 で Elevator を作ったが、Root Motion を活用して、「接地場所を移動しても適切に動く Elevator」を作れ。なお、以下の条件を満たすこと。

- エレベーターが下にある時にエレベーターに乗ったら上の階まで上昇する
- エレベーターの初期位置を動かしても正しく動作する

## 課題 2（10点）

今回の Animator Transition の説明では unity-chan.com のアセットの中から Holger というキャラクターを使ったが、Holger 以外のキャラクターを使って「操作できる」「アニメーションする」キャラクターを作れ。なお、以下の条件を満たすこと。

- Animator Controller アセットは新しく作ること
- PlatformPlayerController2D コンポーネントは使ってもよい（自分でスクリプトを書いてもよい）
- 最低限 "Idle" "Jump" "Run" のアニメーションをすること

スプライト アニメーションのプレビューはデフォルトでは見ることができませんが、[Sprite Animation Preview](https://assetstore.unity.com/packages/tools/utilities/sprite-animation-preview-37611) アセットを使うとプレビューを見られます。アセットを入れたくない時は、[2DのSprite Animationをプレビューする裏技](https://tsubakit1.hateblo.jp/entry/2017/11/14/233944)に書いてある方法でプレビューを見られます。
