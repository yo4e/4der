# 4der — 別のヨンダーにも、いつもの姿で遊びに行けるか

2026-12-27 · [研究索引](RESEARCH.md) / [研究課題 §3–6](RESEARCH-AGENDA.md) · 調査メモ。公開仕様・コード・研究報告を調べた。4der での実装・実機検証は行っていない。採用技術は未定。

**服を替えても、気に入った麦わら帽子は残したい。** [North Star](../stories/2046-08-16.md) のこの場面を、友人の世界への訪問に広げて考える。スマホでも帽子の形、髪の色、いつもの手の振り方が残れば、友人には自分だとわかるか。自分でもしっくりくるか。

[Vision](VISION.md) と [Architecture](ARCHITECTURE.md#human-and-ai-embodiment) では、人も AI も一つの身体に固定されない。人には一人称や抽象的な姿、AI には声だけの参加も想定する。[Yang らの Social VR 調査（CHI 2026、100人）](https://eprints.gla.ac.uk/377323/)でも、場やプライバシーに応じて姿を丸ごと替えながら、自分らしさの核は続くと感じる人がいた。**いつもの姿で行くか。前にも会ったと知らせるか。本人が別々に選べるだろうか。**

## 訪問と引っ越しで、持っていくものは違う

| 場面 | 4der で試すこと | 手がかりと限界 |
| --- | --- | --- |
| 自分の World で着替える | 本人が残したい特徴と場面ごとの服を分けて Anchor から呼び戻せるか。 | [VRoid Studio](https://vroid.pixiv.help/hc/ja/articles/39513229598233) は衣装（XWear）、着せ替えの保存データ（XRoid）、着た姿の VRM を区別。完成モデルだけで再編集できるとは限らない。 |
| Gate から友人を訪ねる | 相手が表示でき、自分が渡してよい姿だけを選ぶ。合わなければ、軽量版、別の姿、声や文字だけ、訪問中止を選べるか。 | [OpenSimulator Hypergrid](https://github.com/opensim/opensim/blob/0ee63a6ffbbc42e5a9d82a26b400478d7ac2de3f/OpenSim/Services/HypergridService/HGSuitcaseInventoryService.cs#L404-L429) では、持ち出し用フォルダの外でも[着用中の服・装着品](https://github.com/opensim/opensim/blob/0ee63a6ffbbc42e5a9d82a26b400478d7ac2de3f/OpenSim/Services/HypergridService/HGSuitcaseInventoryService.cs#L620-L646)を取得対象にする。 |
| 自分の世界を別の保管先へ移す | 自分の手元に世界、非公開の Anchor、編集原本、設定、保存できる素材の実体・版・利用条件を揃える。 | [AT Protocol の移行手順](https://atproto.com/guides/account-migration)では、分散型識別子（DID）を保ち、記録・画像・個人設定を別々に移す。画像が欠けても移行は進む。3D 世界の復元は未検証。 |

## どこまで同じ姿と動きを再現できるか

最初の比較候補は **軽い素体と選択内容から組み直す方法** と **着た姿を VRM で持参する方法**。前者は同じ部品と生成器の版があれば再編集しやすい。後者は相手の部品庫に依存しにくいが、服だけを別の体に着せられるとは限らない。

| 比較候補 | 一次資料で確認できること | 試すときの注意 |
| --- | --- | --- |
| Web で組み立てる | [VRM Avatar Maker](https://github.com/ffunch/vrm-avatar-maker/blob/1435345c66da752e0e7a3b6cbae2c09bb1766c98/docs/handoff.md) は顔・体・服を選び、送信操作で別の Web ページに VRM を渡せる。ネイティブアプリへの直接転送は構想。 | [出力処理](https://github.com/ffunch/vrm-avatar-maker/blob/1435345c66da752e0e7a3b6cbae2c09bb1766c98/web/lib/vrm-export.js#L191-L193)は[名前や体型を含む編集設定](https://github.com/ffunch/vrm-avatar-maker/blob/1435345c66da752e0e7a3b6cbae2c09bb1766c98/web/editor/editor.js#L28-L35)も同梱。訪問用ファイルに何が入るか確認したい。 |
| 汎用の形・動き | [glTF 2.0 / GLB](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html) は形状・材質・骨格による変形・モーフ・アニメーションを運べる。非人型にも使える。[OpenUSD / UsdSkel](https://openusd.org/release/api/_usd_skel__intro.html) は制作時の骨格・変形・動作の交換候補。 | どの部分を「頭」として扱うかは受け手次第。[Hubs](https://docs.hubsfoundation.org/creators-advanced-avatar-customization) では通常の GLB 全体が頭として発話時に伸縮する。 |
| 人型の完成モデル | [VRM 1.0](https://github.com/vrm-c/vrm-specification/tree/master/specification/VRMC_vrm-1.0) は GLB に人型ボーンの対応と作者・利用条件を加える。表情・視線・一人称設定は任意。アニメ調の材質（MToon）や髪の揺れは別拡張。 | [0.x → 1.0](https://vrm.dev/vrm1/changed/) で正面が −Z から +Z に変わり、表情の定義も変わる。移行時は向き・まばたき・口形と一人称での帽子の映り込みを確認。 |
| 身ぶりと VR 入力 | [VRM Animation（VRMA）](https://github.com/vrm-c/vrm-specification/tree/master/specification/VRMC_vrm_animation-1.0) は骨格・表情・視線の動きをモデルと別に運べる。[AvatarPoser](https://siplab.org/projects/AvatarPoser) は頭と両手の動きから全身姿勢を推定した研究。 | [three-vrm の適用処理](https://github.com/pixiv/three-vrm/blob/v3.7.0/packages/three-vrm-animation/src/createVRMAnimationClip.ts#L38-L85)は腰の高さで移動量を補正し、対応しない表情を飛ばす。体格差による足滑りや脚の推定誤差は要確認。 |
| ゲームの衣装・軽量版 | [Roblox の重ね着](https://create.roblox.com/docs/avatar/layered-accessories)には服を体に合わせる変形用メッシュなどが必要。[VRChat](https://creators.vrchat.com/platforms/android/cross-platform-setup/) は PC 版と Quest 版を同じアバター ID に結び、主要な骨の階層を揃える。 | いずれもサービス内の仕組み。別のエンジンでの着せ替え、購入品の持ち出し、本人の識別までは保証しない。 |
| 画像から高精細な姿を作る | [Qiu らの LHM（ICCV 2025）](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiu_LHM_Large_Animatable_Human_Reconstruction_Model_for_Single_Image_to_ICCV_2025_paper.pdf) は画像1枚から、動かせる人物を 3D Gaussian Splatting で再構成。[著者コード](https://github.com/aigc3d/LHM)あり。 | ゆったりした服の再現が難しく、大きく動くと形が裂けることがある。VRM 変換やブラウザでの実用性は未確認。 |

**軽量版と高精細版を併せ持つ案**　本人が選んだ帽子の輪郭・配色と主要な骨の対応は揃え、髪の揺れや布の細部、テクスチャ解像度を変える。訪問先の端末に合わせて許可した版だけを渡し、手元の原本は残す。写真からの再構成は別の研究として扱う。

## 誰に何を見せ、誰が動かすか

- **再会と匿名性**　友人には再訪だと伝え、他の世界では別名で通せるか。[W3C DID Core §10.2–3](https://www.w3.org/TR/did-core/#did-correlation-risks) の関係ごとに識別子を変える案が参考になる。固有の姿や配信 URL が共通なら名寄せの手がかりになる。識別子の管理者が人間かどうかも別問題。
- **計測と同意**　[WebXR Hand Input 草案 §5](https://www.w3.org/TR/webxr-hand-input-1/#privacy-security) は手の追跡に明示的な同意を求める。[Nair ら（USENIX Security 2023）](https://www.usenix.org/conference/usenixsecurity23/presentation/nair-identification)は一つの VR ゲームで55,541人分の記録を分析。1人5分のデータで学習し、仮想物体に対する頭と手の動き100秒から正解率94.33%で個人を識別した。端末での取得・訪問先への送信・保存を別々に選び、動きの軌跡を渡さず「手を振る」だけ送れるか。
- **権利と配布**　[VRM の設定](https://github.com/vrm-c/vrm-specification/blob/master/specification/VRMC_vrm-1.0/meta.ja.md)と[ライセンス第1〜3条](https://vrm.dev/licenses/1.0/)で、誰が演じられるか、商用利用、改変、再配布、クレジットを確認。必要範囲の複製や技術的改変には例外がある。[第三者の素材](../RIGHTS.md)は服・動作ごとに条件を残し、不明なら持ち出さない。[Overte](https://docs.overte.org/en/latest/create/avatars/package-avatar.html) では自前のサーバーに置けるが、公開 URL が必要で[複製の防止には限界がある](https://docs.overte.org/en/latest/security/asset-security.html)。
- **AI と人の交代**　[ChatVRM のデモコード（アーカイブ済み）](https://github.com/pixiv/ChatVRM/blob/b542aa00e19dccf9fc48ba340cf7eee011d2329a/src/features/vrmViewer/model.ts#L72-L89)は指定の表情を再生し、音量に合わせて口を開く。[Kober ら（2026、女性42人）](https://www.sciencedirect.com/science/article/pii/S0747563226000816)の会話実験で、同じ姿を誰が動かすか知らされなかった群では、人と AI を見分ける正解率が偶然の水準を超えなかった。本人が姿・声の使用を AI に許すか、訪問先が AI を受け入れるか、相手に「人／AI／不明」が伝わるかを分けて試す。

## 小さく確かめるなら

1. **[最小試作案](PROTOTYPE.md)での確認**　AI なしで軽い人型の髪・服・色・帽子を選んで歩く。庭から海に替え、再起動後も選んだ姿に戻れるか。模擬 Partner の発話と `wave()` を Avatar Controller に渡し、声だけに替える。切断後も人が過ごせるか。Gate はまずリンクでよい。
2. **別環境での再生**　自作の VRM と挨拶の VRMA を Web の [three-vrm](https://github.com/pixiv/three-vrm) と Unity の [UniVRM](https://github.com/vrm-c/UniVRM) で比較する（両ライブラリは MIT）。軽量版と高精細版で、本人と友人が見分ける手がかりや欠けた表情を記録。転送量、初回表示時間、ピークメモリ、フレーム時間も版ごとに測る。
3. **二つの世界を往復**　未対応や送信拒否時に代替を選べ、帰宅後は元の姿に戻るか。姿をコピーした別人や同行する AI に本人の権限が渡らず、相手には声だけでも操作の交代が伝わるか。通信記録に私的な Anchor や自宅用の認証情報が混じらないか。
4. **引っ越し**　旧ホストを切り離し、別の場所で世界と姿を復元して、同じ友人と再会できるか。帽子の素材を一つ抜いた場合、何が足りないか判別できるか。

**今は決めないこと**　必須の身体・形式・精細度、共通 ID や認証方式、保存先、Gate の転送・同期方式、AI の永続的な同一性。2〜4 は最小試作と切り分けた研究候補。

## 追補：Google GNM — 写実的な人物の生成・表情制御（2026-12-28）

[制作事例（KORO、2026-12-25）](https://x.com/korodesign/status/2136281650212552852) をきっかけに、Google の [GNM Ecosystem](https://google.github.io/GNM/) と [公式リポジトリ](https://github.com/google/GNM) を調査した。投稿者は架空の人物の全身モデルを作り、顔の接写動画を公開している。モデル生成は30分未満との自己報告だが、質感・髪・照明の制作時間や端末での実時間性能は未検証。**GNM は完成したフォトリアルアバター生成器ではなく、人体構造と、形状・表情を制御するための再利用可能な基盤** と捉える。

### 確認できたこと

| モジュール | 仕様・価値 | 制約 |
| --- | --- | --- |
| [GNM Head](https://google.github.io/GNM/head/) | 頭部の17,821頂点、個体差253成分・表情383成分。眼球・上下の歯と歯茎・舌まで含む統一されたメッシュ。顔立ちと表情、首・頭・眼球の姿勢を別々に扱える。 | 写真的な肌テクスチャや髪は別の制作工程。全身版の個体差空間と頭部単体の個体差空間は同一でない。 |
| [GNM Head Prediction](https://google.github.io/GNM/prediction/)（12/17公開） | 単眼RGB画像・動画から729の顔・口内の2D特徴点と不確かさを推定し、頭の形、表情、姿勢を復元・調整。動画では共通の個体差を保ち、表情を68種のOpenXR表情パラメータに変換可能。 | 顔推定であり全身の写真→完成アバターを保証しない。遮蔽・照明・視点による誤差、本人らしさ、実時間性能を要検証。 |
| [GNM Body](https://google.github.io/GNM/body/)（12/21プレビュー公開） | 全身・頭・手の37,105頂点、約74,000三角形。骨格の長さなどと表面形状を分離した352成分、64の制御関節と24補助関節による88関節の変形構成。顔の表情空間はHeadと共通。 | 初期版は学習済み姿勢補正なし。大きな関節運動での形状、衣服の追従、接写時の肌や毛髪は別課題。 |

出典： [Headの技術報告](https://arxiv.org/abs/2607.23687)、[Head実装資料](https://github.com/google/GNM/blob/main/gnm/shape/README_HEAD.md)、[Body実装資料（限界・メッシュ・UV）](https://github.com/google/GNM/blob/main/gnm/shape/README_BODY.md)、[Prediction実装資料（推定・OpenXR変換）](https://github.com/google/GNM/blob/main/gnm/prediction/README.md)、[公開日・対応環境](https://github.com/google/GNM#readme)。

### 4derとの関係（仮説）

- **GNM = 人体の形・表情の生成基盤、VRM/glTF = 完成した姿や骨格・材質の交換形式。** 競合というより組み合わせ候補。GNM の版・部位の形状パラメータ・参照資産を保存し、必要なときに生成し直す小さな原本と、別環境で読める完成モデルを分ける。直接VRM/GLBに書き出せるか、OpenXR 68表情とVRMの表情定義をどう対応させるかは未確認。
- 既存の LHM の画像由来の外観表現とは異なり、GNM は共通トポロジーと骨格形状の編集に期待できる。普段は軽いモデルを用い、高精細な肌・目・髪・布を必要時に選べる仕組みは Viewrawe の写実研究と接点がある。高精細な材質、適切なライティング、眼球反射、変形補正も品質に不可欠。
- [Apache 2.0](https://github.com/google/GNM/blob/main/LICENSE) は商用利用・改変・再配布を許すが、配布時のライセンス・著作権表示等と変更表示を守る。外部テクスチャ・写真・衣装・生成モデルには別条件があり、GNMの許諾だけで第三者の肖像利用を認めるものではない。顔の特徴量や推定パラメータも識別につながり得るため、本人の同意・保存範囲・送信先を分ける。

### 独立した小規模実験を行うなら（未着手）

1. まず公式 [Head 3D Viewer](https://google.github.io/GNM/head/#demo)・[Bodyデモ](https://google.github.io/GNM/body/) を見て、形状・姿勢・表情の再現性を評価。初回は実在人物の写真を使わず、合成顔や数値指定から生成する。
2. Python 3.12以上の隔離環境でHead/Bodyの生成を試し、生成係数の保存・再読込・版固定で同じ姿を復元できるか測る。公式にはmacOSのCIあり。Prediction用の描画例にはLLVMを利用するCPU経路もあり、CUDA必須とは限らないが、M4・16GBでの依存関係、モデル容量、速度、実メモリは未測定。必要なものだけ取得する。
3. 接写品質を比較するなら、髪・肌・眼球・歯などの材質を別々に仕上げ、正面静止画だけでなく横顔・まばたき・発話・手や膝の曲げ姿勢でも破綻を確認する。軽量版と高精細版の差、生成時間・容量・ブラウザでの描画速度を記録する。
4. VRM/glTF への変換・表情マッピングは独立した相互運用実験として扱う。写真由来の顔データを訪問先へ自動送信しない。4der本体の採用・実装・VR実機検証はこの調査では行っていない。

**判断：写実系アバター研究の優先的な比較候補。** すぐに4der本体へ組み込む必要はなく、独立した人物生成の実験として育て、必要なら後に接続する。
