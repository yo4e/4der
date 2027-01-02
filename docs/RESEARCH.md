# 4der — Related work / 関連研究・ツール索引

更新: 2027-01-02  
位置づけ: 各公開リポジトリの README・実験記録をもとにした初版。4der 本体の依存関係や採用技術を宣言するものではない。

[Vision](VISION.md) · [Architecture](ARCHITECTURE.md) · [Minimal prototype](PROTOTYPE.md) · [今後の研究課題](RESEARCH-AGENDA.md) · [アバターの持ち運び](AVATAR-RESEARCH.md)

4der は、本体にすべてを取り込むのではなく、独立した実験や小さな道具を積み重ねて設計を検証する。各研究の原典・コード・計測・ライセンスは元のプロジェクトに残す。この索引は、それが 4der の何に役立ち、まだ何を証明していないかを辿るための入口である。

## 1. 直接関連する実験・ツール

| Project | 4der の要素 | 現在の成果・位置づけ | 未確認・次の接点 |
| --- | --- | --- | --- |
| [Petite Tomatoes](https://github.com/yo4e/PetiteTomatoes) · [Demo](https://yo4e.github.io/PetiteTomatoes/) | World / Anchor | 小さな生成データとシードから同じ形を再現する WebGL 2 実験。岩、白樺林、球・曲面の比較、木漏れ日の谷。距離による細部の再生成。 | 配信容量と実行時メモリを別々に測る。共通ライブラリ、全世界の容量・編集履歴管理 API は未完成。写真級の上限を探る別軸にも手法を参照できる。 |
| [Little L](https://github.com/yo4e/LittleL) · [Demo](https://yo4e.github.io/LittleL/) | World / Partner | AI と人間が小さなテキストで 3D 情景を記述し、JSON パッチで動作中の世界を変える言語と renderer。Classic / Real の比較あり。 | 4der の世界操作契約と接続できるか。複数人同期、持続する Anchor、一般的な自然言語生成は別途検証。 |
| [Worldseed](https://github.com/yo4e/4der-worldseed) · [Demo](https://yo4e.github.io/4der-worldseed/) | World / Anchor | 地形・暮らす場所・建物を種や線から生成し、環境が変わっても机やメモの対応を保持する独立実験。JSON 保存・復元、屋内探索、Little L 工房。 | 4der 本体ではない。シードと変更履歴の契約、継続性の識別、描画層の交換、Gate / Partner との接続を検証する。 |
| [Stillwater](https://github.com/yo4e/stillwater) · [Demo](https://yo4e.github.io/stillwater/) | World | Godot 製の小さな湖畔。水面・反射、風・木々・足音、距離連動の環境音、ベンチ。現行 README に約 19.4 MB の Web 版計測。 | 視覚と聴覚を同期する居場所の研究。別エンジンでも体験を再現できるか。 |
| [YomPUB](https://github.com/yo4e/YomPUB) · [Viewer](https://yo4e.github.io/YomPUB/) | Anchor / World | 人が読める book.md と画像フォルダ、最小 parser / CLI / Viewer。縦書き・ルビ・RTL・埋め込み実証。Core は draft。 | 仕様・実装を再点検し、軽量な Writer と接続する。互換性の確定、保存・再読込、埋め込み先での入力・アクセシビリティ。 |
| [yompub-site-template](https://github.com/yo4e/yompub-site-template) · [書棚](https://yo4e.github.io/yompub-site-template/) | Anchor / World | YomPUB を別の静的サイトへ組み込み、本棚から本を読む小さなホストの実証。 | 4der の Anchor shelf やノート表示の参考。元原稿と表示を分離。 |
| [YOLOZOO GAMES](https://games.4roz.com/) | World | 公開 Roblox 作品による実体験の蓄積。城下町、星空のキャンプ、雪の町などで、歩ける高密度景観や環境音、空間の演出を検証。 | Roblox 固有の仕組みをそのまま採用する前提ではない。操作性、端末負荷、没入感の比較基準にする。 |

### 各実験の内部記録

- Petite Tomatoes: [使える道具](https://github.com/yo4e/PetiteTomatoes/blob/main/TOOLS.md) · [移植](https://github.com/yo4e/PetiteTomatoes/blob/main/PORTING.md) · [実験04](https://github.com/yo4e/PetiteTomatoes/blob/main/EXPERIMENT_04.md) · [木漏れ日の谷](https://yo4e.github.io/PetiteTomatoes/valley/)
- Little L: [稼働中の情景編集・renderer 比較](https://yo4e.github.io/LittleL/studio.html?lang=en&render=real)
- Worldseed: [先行研究](https://github.com/yo4e/4der-worldseed/blob/main/RESEARCH.md) · [検証結果](https://github.com/yo4e/4der-worldseed/blob/main/VERIFICATION.md) · [室内](https://github.com/yo4e/4der-worldseed/blob/main/INDOORS.md) · [机の復元作例](https://yo4e.github.io/4der-worldseed/#demo=desk)
- Stillwater: [景観と音の改修記録](https://github.com/yo4e/stillwater/blob/main/LAKESIDE.md)
- YomPUB: [埋め込み API](https://github.com/yo4e/YomPUB/blob/main/docs/EMBEDDING.md) · [現在の継続課題](https://github.com/yo4e/YomPUB/issues/9)

## 2. 応用候補・周辺研究

以下は直接の4der実装として作られたとは限らない。現在の研究を見直す中で、転用可能な設計・実験として候補に加えたもの。統合や再実装の決定ではない。

| Project | 関連する課題 | 利用できる知見・状態 |
| --- | --- | --- |
| [MDeco](https://github.com/yo4e/MDeco) | Anchor / World | 素の Markdown と表示テーマの分離。構想段階で、多数の独自記法を持ち込まない情報環境の参考。 |
| [DOGAGA](https://github.com/yo4e/DOGAGA) · [App](https://dogaga.pages.dev) | Partner / World | ブラウザ local-first 編集器。人間とAIが同じ live state・command executor を利用し、提案を人間が確認する WebMCP 実装。創作ツールの境界設計に参考。 |
| [WorldSimSeed](https://github.com/yo4e/WorldSimSeed) | World | 人とAIが読めるルールで小さな世界を繰り返し実行する実験。公開 v0.1.0 と main の追加実験を区別する。見た目とは独立した時間・イベント・世界規則の候補。 |
| [nanne](https://github.com/yo4e/nanne) | Gate | URL を共有する小さな自己ホスト可能な通信路。必要時だけ接続する UX の参考。恒久的な世界同士の共通プロトコルには未対応。 |
| [ggpt-3](https://github.com/yo4e/ggpt-3) · [Demo](https://yo4e.github.io/ggpt-3/) | World / Anchor / Partner | 状況内存在の小さな実験。世界・記憶・身体状態・言語を分離し、LLMなし・ローカル保存で動作する。4der の外部 Partner を置き換えるものではない。 |
| [NOZOMI Beings](https://github.com/yo4e/NOZOMI-Beings) | World / Partner | 状態・欲求・記憶・関係から行動選択する研究プロトタイプ。人間が指示しない時にも動く住民の研究に参考。 |
| [RINGRIUM](https://github.com/yo4e/RINGRIUM) | World / Gate | 観察者がいなくても続く一つの公開世界の構想・研究。複数人が同じ「今」を見ること、永続状態の扱いが参考。個人分散型4derとは目的が異なる。 |
| [templex-soul](https://github.com/yo4e/templex-soul) | Anchor / Partner | AI語り手の公開された可搬型継続コア。モデル変更と同一性の連続を考える実例。4der の汎用的な内部データ仕様ではない。 |
| [repo-remote](https://github.com/yo4e/repo-remote) | Partner | 明示的な許可、狭い命令、検証可能な結果という操作境界の実装例。GitHub専用であり汎用4der操作ツールではない。 |

## 3. 外部先行研究：実世界の奥行き推定

### Apple Depth Pro 2（2026-11）

- 原典: [Apple Machine Learning Research](https://machinelearning.apple.com/research/depth-pro-2-monocular) · [論文（arXiv:2611.26603）](https://arxiv.org/abs/2611.26603) · [コード・モデル](https://github.com/apple-aiml-research/ml-depth-pro-2)
- 関連: World / Anchor。単眼の写真・動画から、各画素の視線方向の奥行き（m）を推定する。輪郭の鮮明さと動画の時間的一貫性の両立を目指す。焦点距離が未知なら推定する。推定深度とカメラパラメータから点群を作れるが、死角を含む完全な3D形状や材質・照明を復元する技術とは異なる。
- 4der への接点: 実際の小さな部屋や机の写真を、空間の配置・寸法の初期推定や 3D モデル化の下地として使う研究。写真から空間を取り込む入口であり、Viewrawe の高精細描画とは別軸として比較する。深度の推定値を実測寸法・LiDAR と同一視しない。鏡面、透明物、細い物体、遮蔽、焦点距離誤差などを別に検証する。
- 最小モデル S は 24M パラメータ・重みのダウンロード 97 MB。B は 97M・386 MB、L は 334M・1.3 GB、H+ は 872M・3.5 GB。焦点距離推定器は別途 94 MB。転送量と推論時のメモリは別であり、Apple Silicon MPS と Core ML に対応するが、端末・解像度・動画窓によって速度と必要メモリが変わる。
- 小規模実験案（未実施）: 公式 S モデルで許諾済みの静止画または公式サンプルを1枚処理し、元画像・カラー深度図・点群を比較する。焦点距離が既知なら渡し、定規や既知寸法の物体で推定値を照合。次に短い動画の深度の揺れを確認する。公式 CLI は `uv run depth-pro-2 predict -m depthpro2-s -i assets/example.jpg -o out/ --save-npz`。Mac にも公式の [Core ML カメラデモ](https://github.com/apple-aiml-research/ml-depth-pro-2/tree/main/demo) がある。静止画の実験ではカメラ権限不要。M4 の実測は未確認。
- ライセンス: [コードの LICENSE](https://github.com/apple-aiml-research/ml-depth-pro-2/blob/main/LICENSE) と [モデルの LICENSE_MODEL](https://github.com/apple-aiml-research/ml-depth-pro-2/blob/main/LICENSE_MODEL) は異なる。モデルは非商用の科学研究・学術開発に限定され、製品開発や商用利用は範囲外。4der の MIT ライセンスをモデルやその派生物に適用できるという意味ではない。本体への導入は未決定。実験前に条件を確認し、モデル重み・個人の写真をこの公開リポジトリへ格納しない。

## 4. 外部先行研究：地図データからの都市・地形生成

調査日: 2026-12-28。4der が必要な場所だけを呼び出せるようにするための候補。採用・実装・実測は未実施。

### OSM2World（実際に参照・利用できる OSS）
- 原典: [公式リポジトリ](https://github.com/tordanik/OSM2World) · [Web ライブラリの公式説明](https://osm2world.org/docs/library-web/) · [現行 MIT ライセンス](https://github.com/tordanik/OSM2World/blob/master/LICENSE.txt)
- OpenStreetMap の地理情報から、建物、道路、植生などの3D形状を生成する。GLB/glTF、OBJ、3D Tiles などの出力がある。CLI、Java ライブラリのほか、ブラウザ上で OSM JSON からメッシュを作る ECMAScript モジュールも提供。Web ライブラリは新しい機能で、小規模データに向くと公式が説明している。
- 4der / Worldseed への接点: 緯度経度と小さな範囲を指定して実在の街区の土台を作り、利用者の描画・配置・創作データとは分離する。シードで架空の世界を生成する機能とは別の入力経路として調べる余地がある。描画品質、地物の正確さ、スマートフォン性能は未検証。
- 具体的な将来の試験案: 公開の街区一か所だけを対象に、LOD 0〜4 の生成時間・データ量・視覚差を比較し、GLB で外部レンダラーへ渡す。地図が欠けているときの推定と実測情報を区別する。大規模データを一括取得する必要はない。
- 権利: 現行ソースは MIT。地図自体は別途 [OpenStreetMap ODbL](https://www.openstreetmap.org/copyright) に従う。出典とライセンス表示、改変データベースを配布する場合の継承条件を確認する。スタイル・テクスチャ等も個別のライセンスを確認し、コードの MIT と一括で扱わない。地図サービスの利用制限にも従う。

### Project PLATEAU（日本の実都市データ）
- 原典: [国土交通省 PLATEAU](https://www.mlit.go.jp/plateau/) · [オープンデータ](https://www.mlit.go.jp/plateau/open-data/) · [FAQ・ライセンス](https://www.mlit.go.jp/plateau/faq/)
- 都市単位の三次元モデルを提供するプロジェクト。OpenStreetMap から形状を推定する方法に対し、既に整備された都市モデルを入力とする比較候補。北九州市にも整備実績があるが、特定街区の最新版・細部・形式は未確認。
- 地域・データセットごとに整備年、LOD、変換形式、ライセンス（CC BY 4.0、ODbL など）を確認する。実際の街の最新状態や内部の細部まで再現されるという意味ではない。

- 北九州市の具体的な入口: [2020 年度データの公式ポータル](https://www.geospatial.jp/ckan/dataset/plateau-40100-kitakyushu-shi-2020) · [e-Gov データポータル](https://data.e-gov.go.jp/data/ja/dataset/mlit_20211007_0032/resource/2b105fb2-6aab-4454-b609-677fef07b0e9) · [データ目録（CiNii）](https://cir.nii.ac.jp/crid/1690857923910066048)。2020 年度版の目録では建築物 LOD1/LOD2、道路、地形を収録し、CityGML 一括アーカイブは約 1.6 GB、3D Tiles / MVT は約 633 MB。大きな一括取得より、[PLATEAU VIEW](https://plateauview.mlit.go.jp/) と [配信データセット一覧](https://docs.plateauview.mlit.go.jp/datasets/explorer/) で整備年度・地域・LOD を絞って確認するのが先。
- 小規模な将来の比較案: 現代の小倉城・紫川周辺の公開街区（約 390 × 330 m、経度・緯度の順で西南東北 `130.8718,33.8830,130.8760,33.8860`）を対象とし、必要になった場合だけ [CityGML ファイル検索 API](https://docs.plateauview.mlit.go.jp/datasets/citygml/#2-citygml-ファイル検索-api) の矩形指定で建物データの候補を探す。API は試験運用中。OSM2World と同じ視点で街区の輪郭、屋根・建物高の実データと推定の違い、初期転送量を比較する。当地の個別地物・現行タイルの配信状況は未検証。これは現代都市の形状比較案であり、歴史的城下町の再現ではない。データ取得・実験は未実施。

### どこでもロケハン（公開されている類似事例・参照リンクのみ）
- [公式紹介](https://oyasumi-gamedev.com/tools/rokehan/) · [利用規約（2026-12-01 有効版）](https://oyasumi-gamedev.com/tools/terms/)
- 実在の街を3Dの漫画背景として扱う公開サービス。作者公式の OSS リポジトリは今回の検索では確認できなかった。
- 利用規約には、類似・競合する道具の開発目的の解析、AI への情報提供、出力の再配布などに関する制限がある。第三者による公開ページ由来のコード収集リポジトリは公式ソースとして扱わず、実装調査・流用の対象にしない。ここは公開事例を辿るための書誌情報に留め、4der の実装研究は独立した OSS・オープンデータの公式資料から進める。

## 5. 外部 OSS：Web 3D の描画・操作・検証

調査日: 2027-01-01。[参考投稿（KanaWorks_AI）](https://x.com/KanaWorks_AI/status/2138845191582908785) で紹介されたライブラリを、各公式リポジトリ・ライセンスと照合して整理。4der への採用や依存関係の追加ではない。WebGL / Three.js の候補であり、Godot や Roblox にそのまま移植できるわけではない。

**優先:** A = 既存の Viewrawe、Worldseed、Little L 等の小規模比較に先に参照したいもの。B = 必要になる機能に合わせて参照。C = アーキテクチャ次第（例: React 採用時）。

| リポジトリ | 優先 | 4derへの接点・検証の観点 | ライセンス（調査時） |
| --- | --- | --- | --- |
| [Three.js](https://github.com/mrdoob/three.js) | A | World。ブラウザ描画の比較基盤。既存独自 renderer を置き換える前提ではない。 | MIT |
| [postprocessing](https://github.com/pmndrs/postprocessing) | A | World。被写界深度・ブルーム等を独立させ、自然さとフレーム時間を比較。過度な演出は避ける。 | Zlib |
| [webgl-noise](https://github.com/ashima/webgl-noise) | A | World。GLSL の手続き型ノイズ。水・雲・自然物の周期的な模様や単調さを抑える候補。 | MIT |
| [three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh) | A | World / Partner。視線、床、机上の小物などの空間問い合わせを高速化できるか測る。 | MIT |
| [glTF Transform](https://github.com/donmccurdy/glTF-Transform) | A | World / Anchor。GLB の診断・重複整理、圧縮比較。編集用 master を保持し、画質と CPU/GPU メモリを別々に測る。 | MIT |
| [stats.js](https://github.com/mrdoob/stats.js) | A | World。FPS・フレーム時間を観測する簡易計測器。必要ならブラウザの性能計測も併用。 | MIT |
| [Playwright](https://github.com/microsoft/playwright) | A | World / Partner。固定した視点・操作・画面サイズで回帰試験。実機の体感や VR の代替ではない。 | Apache-2.0 |
| [lil-gui](https://github.com/georgealways/lil-gui) | B | World。照明・霧・材質のパラメータを手元で調整する開発用操作盤。成果物の情報量は増やさない。 | MIT |
| [three.quarks](https://github.com/Alchemist0823/three.quarks) | B | World。波飛沫・風塵・小さな動きなどの粒子表現。発生数、透明物の重なり、負荷を比較。 | MIT |
| [camera-controls](https://github.com/yomotsu/camera-controls) | B | World / Partner。注目物や作業場所へ自然に視点を移す操作。自由歩行やユーザー操作を不必要に拘束しない。 | MIT |
| [Tween.js](https://github.com/tweenjs/tween.js) | B | World。物体・UI・光の時間変化と緩急。世界状態の永続化からは分離する。 | MIT（LICENSE 本文） |
| [Rapier](https://github.com/dimforge/rapier) / [TypeScript bindings](https://github.com/dimforge/rapier/tree/master/typescript) | B | World。小物を置く・持つ・落とす等の物理。旧 rapier.js リポジトリは移行済み。 | Apache-2.0 |
| [Howler.js](https://github.com/goldfire/howler.js) | B | World。環境音の距離・方向・音量、重ね合わせ。ブラウザの再生制限と音響素材の権利を別途確認。 | MIT |
| [React Three Fiber](https://github.com/pmndrs/react-three-fiber) | C | World。React を選択した実験で宣言的な scene graph と部品の再利用を検討。 | MIT |
| [Drei](https://github.com/pmndrs/drei) | C | World。React Three Fiber 向け補助部品。React 未採用の本体に先行導入しない。 | MIT |

### 検証の方針

- 1つの小さな居場所（机と窓・水辺など）を基準にする。カメラ、光量、露出、解像度を固定し、効果を1項目ずつ切り替えて画像とフレーム時間を比較。自然な不均一さ、接地影、物体どうしの反射、距離による音の変化が居場所の感覚を増すか確認する。
- Viewrawe の方針では見た目の上限を優先して探す。軽量化と高精細化を混同せず、GLB の配布サイズ・GPU/CPU メモリ・見た目・端末の操作性を別々に記録。master を破壊的に圧縮しない。
- 4der の固有要件（World / Anchor / Gate / Partner の分離、ユーザー所有の保存、生成環境変更後の継続性）はこれらの汎用ライブラリで解決済みではない。実験で問題が明確になった機能から調べる。
- 参照先は公式ソースのみ。ライセンス表示は調査時点のリポジトリ情報で、導入時は固定する版の LICENSE、同梱データ・依存関係、配布条件を改めて確認する。今回はコード・依存関係の取り込みや動作検証は行っていない。

## 6. 外部先行研究：布の物理シミュレーションと衣服生成

調査日: 2027-01-02。参照候補であり、4der 本体への採用・導入・実測は未実施。

### NeDO (Neural Deformable Optimizer)

- 原典: [公式研究ページ](https://ankachan.github.io/Projects/NeDO/) · [論文](https://arxiv.org/abs/2612.31513) · [公式 standalone 実装](https://github.com/zhojyu/nedo) · [WebGPU インタラクティブデモ](https://ankachan.github.io/nedo-demos/)。
- 大連理工大学・NVIDIA の研究。物理のエネルギー勾配と直近の反復履歴を入力に、布の頂点位置の反復更新を学習したソルバー。型紙の設計や衣服の画像生成そのものではない。コードは Apache-2.0。配布するモデル・サンプル素材・学習データはそれぞれ条件を確認する。
- [Ty Bach の公開投稿](https://x.com/bachxth/status/2139145244860137520) は、コンセプト画像から型紙、縫製、ドレープ、素材表現を行う独自エージェントと NeDO を組み合わせた衣服制作のデモ。作者報告では RTX 5090 で10秒の映像を約3分で計算し、Unreal で60fps再生。エージェント本体のソースは公開を確認できなかった。これは作者報告であり4derの性能測定ではない。
- 参考実装: [Ni-zav/nedo-blender](https://github.com/Ni-zav/nedo-blender) は独立・非公式の Blender 統合。上流の NeDO は Apache-2.0、アドオン独自部分は GPL-3.0-or-later。作者による Apple M4 の CPU/Metal ベンチマークを掲載しているが、4der側の速度や端末互換性は未検証。4der の MIT コードへアドオンをそのまま移植する前提ではない。
- 4der / Viewrawe への接点: すでに構想した椅子に掛ける毛布、カーテンなど、柔らかい物の重量感・折り目・光の当たり方。まず椅子に掛けた一枚の布を静的 GLB として書き出し、必要に応じて自由端の小さな動きだけ形状キーで比較する。Blender の布キャッシュは glTF にそのまま物理として移らない（[公式 glTF Exporter / Animation](https://docs.blender.org/manual/en/latest/addons/scene_gltf2.html#animation)）。本格的なブラウザ内物理は [Three.js WebGPU cloth demo](https://threejs.org/examples/webgpu_compute_cloth) と別途比較する。試験では同じ照明・視点・解像度に揃え、見た目・フレーム時間・転送サイズ・操作性を評価する。M4/Safari/スマホでの実測は今後の課題。
- こちらは資料の索引のみ。第三者のソースや重み・画像をこのリポジトリに複製しない。実際の導入や配布の前に固定する版のライセンスと安全性を確認する。

## 7. 研究の整理方法

- **直接関連**、**応用候補**、**外部の先行研究・類似事例** を区別する。公開デモがあることは、本体への採用や実用レベルを証明しない。
- 外部資料は、原典の技術・再現条件・ライセンス・4der に活かせること・活かせないことを記録する。各実験の先行研究文書が既にある場合はリンクし、重複した原稿を増やさない。
- 容量や性能は測定条件ごとに比較する（配信ファイル、ピークメモリ、GPU使用量、ロード時間、描画フレーム時間、再生成精度を混同しない）。
- 公開リポジトリのみを列挙する。個人の世界の実データ、非公開の資料・認証情報はここに置かない。
- 更新の際は、各プロジェクトの README / 検証記録・リリースを根拠に、状態を更新する。この索引は本体への依存固定・統合ではない。

[今後の研究課題へ](RESEARCH-AGENDA.md)
