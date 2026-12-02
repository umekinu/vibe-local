# vibe-local v2 リニューアル worklog

開始: 2026-07-12

## 方針（ユーザー決定）
- 名前は **vibe-local のまま** v2 に更新（ochyaiCode改名案は撤回、2026-07-12）
- フロントエンド: Claude Code流用をやめ、**OpenCode**（MIT, マルチプロバイダネイティブ）+ vaporwaveカスタムテーマで「Claude Codeより斬新なTUI」
- 目玉機能（教室LANモード、tool calling救済、自動切替、音声等）はブレスト4本の結果を見て選定
- モデル: 2026-07時点の最新に刷新（qwen3.6 / qwen3-coder-next / gpt-oss:20b / qwen3.5）
- ルーティング: 自作1000行プロキシ廃止 → Ollamaネイティブ `/v1/messages`・OpenAI互換直結。オンライン/オフラインのヘルスゲート式自動ルーティング

## サーベイ確定事項（2026-07-12実機検証済み）
- Ollama 0.30.7 で `/v1/messages` ネイティブ動作確認済み（thinkingブロック付き応答を実測）
- Ollamaタグ実在確認: `qwen3.6:35b-a3b`(24GB) / `qwen3-coder-next`(52GB) / `gpt-oss:20b`(14GB) / `qwen3.5:4b`
- 旧構成の重大バグ: haiku系モデル名素通しで500（実ログ）、num_ctx未設定、system prompt 4000字切り詰め、max_tokens 4096 cap → **プロキシ廃止で全て消滅**
- `~/.config/vibe-local/config` は別ツール vibe-coder.py が上書きしていた（設定ドリフト）

## 新モデルマトリクス（RAM自動判定）
| RAM | モデル | サイズ |
|---|---|---|
| 8GB | qwen3.5:4b | ~2.7GB |
| 16GB | gpt-oss:20b | 14GB |
| 32GB+ | qwen3.6:35b-a3b | 24GB |
| 80GB+ | qwen3-coder-next | 52GB |

## タスクリスト
- [x] OpenCode公式ドキュメント精査（config/providers/themes/permissions）
- [x] OpenCodeインストール（brew 1.17.15）・Ollama接続の実機検証
- [x] vaporwaveカスタムテーマ作成（themes/vibe-vaporwave.json、50キー完全）
- [x] opencode.json 生成ロジック（OPENCODE_CONFIG分離、ollama provider、permission ask/allow）
- [x] vibe-local.sh v2 全面書き換え（OpenCode起動・--auto・--classic・--serve/--attach・--doctor・--rebuild）
- [x] num_ctx焼き込みエイリアス方式（vibe-coder/vibe-fast、ollama create、実機動作確認）
- [x] proxy/localllm/bench/旧tests → legacy/ 退避（legacy/README.mdに廃止理由）
- [x] install.sh v2 手術的更新（モデルマトリクス、OpenCode導入、Node/Claude Code削除、v2.conf）
- [x] README v2（4言語構成維持、v2セクション追加）
- [x] テスト tests/run.sh 13件 全通過
- [x] E2E: `vibe-local --model qwen3-coder:30b -y -p "..."` → Writeツールでhello.py生成・実行成功
- [x] TUI視覚検証: PTYキャプチャでvibe-vaporwave固有色(#170e21/#b967ff)のレンダリング確認
- [x] モデルpull完了（qwen3-coder-next 51GB / qwen3.6:35b-a3b 23GB / gpt-oss:20b 13GB / qwen3.5:4b 3.4GB）※qwen3.6は初回DNS断でsilent fail→再pullで取得。`pull | tail`はexit codeを隠すので注意
- [x] デフォルトパスE2E: 本物のqwen3-coder-next(79.7B)で fizzbuzz生成→モデル自身が実行検証、ロード込み36秒
- [x] ensure_aliasバグ修正: create失敗が既存エイリアスに隠れる問題→exit code判定に変更
- [x] ~/.local/bin/vibe-local にv2配備。旧vibe-coderエンジンは vibe-local-v1 に退避
- [ ] 目玉機能の実装（Tier1候補からユーザー選定待ち）— Tier2「Ground-Truth TDDループ」は vibe-coder.py 側で実装済み（下記 v2.3）
- [x] git commit（2026-11、PR #1〜#6 で main にマージ）

## 実装メモ
- OpenCodeテーマはtui.jsonの"theme"キーで有効化。既存tui.jsonがある場合はthemeキーが無い時のみ追記
- OPENCODE_CONFIG環境変数で設定分離 → ユーザーの素のOpenCode設定(~/.config/opencode/opencode.json)を汚さない
- Ollama 0.30.7はモデルネイティブMAXコンテキストでロード(qwen3-coder:30b→262144/45GB実測) → 低RAM機OOM対策としてnum_ctx焼き込みエイリアス必須
- --model の一時指定はv2.confに恒久化しない(MODEL_OVERRIDEフラグ)
- grep -q + pipefail はSIGPIPE(141)でテストが偽陽性失敗 → grep -c を使う

## v2.0 追加分
- [x] 起動画面「零位相→物化」実装（vibe-local.sh内蔵python、24bitカラー8フレーム: 太陽が昇る＋ロゴがノイズから物化＋遠近グリッド＋ネオンチップ表示）。非TTY/狭幅/VIBE_LOCAL_NO_SPLASH=1でテキストにフォールバック。テスト14/14

## v2.1 (2026-07-13) — 脱opencodeブランディング・黒灰UI・サクサク化
- [x] **debrand (tools/debrand.py)**: opencodeバイナリ(Bunコンパイル、JSソース埋め込み)の可視ロゴを同一バイト長置換で "vibe code" に差し替え → `~/.local/lib/vibe-local/bin/vibe-tui` 生成 + codesign -s - 再署名。対象: 平置きロゴ×1 / TUI分割ロゴleft×2 / 縮小ロゴ×1 / opencode.ai言及の/share Tip×1。バージョン変更で自動再パッチ(sig=version|path)。失敗時は素のopencodeにフォールバック
- [x] ウィンドウタイトル: 公式env `OPENCODE_DISABLE_TERMINAL_TITLE=1` + ランチャーが `\033]0;vibe-local\007` を出力（パッチ不要だった）
- [x] **黒灰テーマ vibe-null** (themes/vibe-null.json) を新既定に。tui.jsonがvibe-vaporwave/未設定なら一度だけ移行。`--theme null|vaporwave` フラグ追加
- [x] スプラッシュをモノクロ化(白銀太陽・灰グリッド) + 高速化(8f×70ms→6f×45ms)
- [x] **サクサク化**: warmup_model()で起動と同時に `/api/generate {keep_alive:"2h"}` を裏で発火（TUI起動中にモデルロード完了→初回応答の数十秒待ちが消える）。自前でollama起動する場合は OLLAMA_KEEP_ALIVE=2h / OLLAMA_FLASH_ATTENTION=1
- [x] `--fast` フラグ: vibe-fast(小型)を主役に
- [x] テスト 14→20件 (テーマ全JSON検証・黒灰彩度チェック・debrand実バイナリ適用・パッチ後ロゴ非表示)
- [x] PTY実機検証: ホームロゴ"vibe code"・タイトル"vibe-local"・コマンドパレットにopencode表記なし・vibe-null色(#0a0a0c)レンダリング確認
- 知見: opencodeバイナリはBunバンドルでJSソースが平文埋め込み。ロゴは`█`エスケープ形式。同一バイト長なら文字列リテラル置換が安全(オフセット不変)。macOS arm64は改変後 `codesign --force -s -` 必須

## v2.2 (2026-07-13) — 応答性の根本解決 (vibe-auto ルーティング)
「こんにちは？に30秒」の調査で判明したボトルネック3つと対策:
1. **タイトル生成のthinking暴走 (主犯)**: opencodeはsmall_modelでセッションタイトルを生成するが、qwen3.5:4bがthinkingで1000-2000トークン思考ループ → 実測15-29秒。Ollamaは同一モデルのリクエストを直列処理するため本編チャットも道連れ。→ vibe-routerが**小型モデル宛の全リクエストにreasoning_effort:"none"を注入** → 0.2秒に
2. **システムプロンプト肥大**: opencodeが~/.claude/skills等からスキル63個を注入し69KB(17k+トークン)。vibe-fastのnum_ctx16384を超えてコンテキストシフト地獄(3分超の実測も)。→ `OPENCODE_DISABLE_CLAUDE_CODE_SKILLS=1`+`OPENCODE_DISABLE_EXTERNAL_SKILLS=1`で30KBに半減、SMALL_CTX 16384→32768
3. **プロンプト評価が毎回フル**: 80Bで15kトークン≒17秒。→ 雑談を小型に振ればプロンプト評価も4Bの速度(6秒、キャッシュ後0.7秒)

- [x] **tools/vibe-router.py**: stdlibのみのパススルーHTTPルーター(127.0.0.1:11435→Ollama)。仮想モデル`vibe-auto`を内容で振り分け: ツール使用履歴/添付/長文(>240字)/コードブロック/作業キーワード→main、それ以外の短い雑談→fast。判定不能は常にmain(安全側)。SSEはchunked透過。形式変換なし=v1プロキシの轍は踏まない
- [x] ランチャー統合: ensure_router()デーモン管理(sigベース自動再起動、失敗時は直結フォールバック)、opencode.jsonのbaseURL→ルーター+既定モデルvibe-auto(おまかせ)、`--no-router`フラグ
- [x] 両モデルwarmup、スキル無効化env、OPENCODE_DISABLE_MODELS_FETCH=1(オフライン堅牢化)
- [x] テスト23件(ルーティング判定ユニット・health起動)
- [x] **E2E実測: TUI挨拶 30秒→3.3秒 / コーディング初回 5.7秒**(router log: chat→vibe-fast, work-keyword→vibe-coder, title(pinned)→thinkingオフ)
- 知見: `opencode run`ワンショットは並行プロセスやSIGKILL残骸でinitが不安定(TUIは無問題)。計測は必ずプロセス掃除してから。qwen3.5:4bはreasoning_effort:"none"(Ollama /v1)で思考オフにできる

## 目玉機能候補（ブレスト統合済み、ユーザー選定待ち）
- Tier1(プラグインで可): あんぜんゲート(permission.askフック) / 教室ダッシュボード(serve+SDK/SSE) / 刊=セッションzine化 / 偶発性オラクル(ochiai-v20)
- Tier2(技術背骨): Ground-Truth TDDループ / Capability Probe / モデル固有失敗メモリ
- Tier3(要フォーク): TUI内演出(ヌル庵・思考波形・砂紋diff・百鬼夜行)、grammar強制。二画面プロジェクションのみplugin圏
- OpenCodeプラグインAPI要点: 25フック、permission.askでallow/deny自動化可、TUI描画介入は不可(tui?: never)、serve+SDKで外部ダッシュボード正攻法

## 進捗ログ
- 2026-07-12 14:1x: サーベイ4本完了（コード監査・モデル・ランタイム・TUI）。方針決定
- 2026-07-12 14:2x: Ollama /v1/messages 実機OK。モデル3本pull開始（バックグラウンド）
- 2026-07-12 14:3x: ユーザー決定: 名前はvibe-localのまま最新化。ochyaiCode改名は撤回
- 2026-07-12 15:0x: v2実装完了（ランチャー/テーマ/installer/README/legacy/tests）。E2E・視覚検証通過

## v2.3 (2026-11-25〜12-02) — vibe-coder.py ゴールループと実行記録
記事「Prompt / Context / Loop / Harness の4層」に照らして、最も手薄だった Loop 層と Harness 層の観測性を強化。すべて `--vibe-coder` エンジン側（OpenCode 側は未対応）。

- [x] PR #1 ゴールループ: `--goal CMD` / `/goal`。完了判定はハーネスが検証コマンドを実行して行う。最大ラウンド・同一失敗シグネチャ3連続で停止。`.vibe/progress.md` に記録し次回の依頼へ注入。`-p --goal` 未達は exit 1。検証時のみ `VIBE_GOAL_ROUND` を付与
- [x] PR #2 実行記録: `.vibe/trace.jsonl`（メタデータのみ、既定オン、5MBローテーション）、`/trace`、`--trace-summary`。ストリーミング応答のトークン数が捨てられていた既存バグも修正
- [x] PR #3 要約に「繰り返されたコマンド」。Bash の非ゼロ終了（末尾 `(exit code: N)`）を失敗として数える
- [x] PR #4 AI 自身の検証が1ラウンドで3回失敗したらラウンドを打ち切ってハーネスの検証へ
- [x] PR #5 ごまかし対策: `VIBE_GOAL_ROUND=` の設定をブロック、「AIは通った・ハーネスは失敗」を検出、`.vibe/progress.md`・`trace.jsonl` への Write/Edit を拒否
- [x] PR #6 1ラウンドあたりのステップ上限（既定12、`--goal-round-steps`）
- [x] PR #7 ドキュメント整備（README・ROADMAP・worklog）、既存の失敗テスト3件を環境非依存に修正（DNS なし・root 実行の環境で落ちていた。本体の不具合ではない）
- [x] PR #8 エラーの抜粋を出力の末尾から取る。SubAgent 内部の LLM・ツール呼び出しを記録し、1ラウンドのステップ上限に算入
- [x] PR #9 事前チェック: 作業前に検証を1回実行し、最初から合格なら止める（exit 2、`--goal-allow-pass`）。失敗ならその出力を最初の依頼に入れる
- [x] PR #10 合格基準の保護: 検証コマンド中の test/check/spec/verify を名前に含むファイル（＋`--goal-guard`）への Write/Edit を拒否し、別経路の変更は検証前に復元
- [x] PR #11 最初の依頼に「期待値の書き込み・特定入力の特別扱い・データの削除や切り詰めの禁止」を追加。終了時に新規・変更ファイルを報告（作業用ファイルに印）
- [x] PR #12 1回の LLM 呼び出しが読む文脈の内訳を計測（system / tool schemas / user / assistant / tool results）
- [x] PR #13 ゴールループ中は Read/Write/Edit/Bash/Glob/Grep の6ツールのみ（`--goal-tools`）。SubAgent・Web などを外す
- [x] PR #14 ゴールループ中は短いシステムプロンプト（雑談・Web・対話アプリ向けルールと例を除外、約5,000→2,600文字）
- [x] PR #15 時間の内訳（起動・圧縮・空き時間の場所）を記録。直近3つより古いツール出力を縮めて送る
- [x] PR #16 許可確認の待ち時間を記録。プロジェクトごとの教訓（`.vibe/lessons.md`）を記録し、次回の最初の依頼に入れる
- [x] PR #17 AI による達成不能の宣言（`GOAL UNREACHABLE: <理由>`、検証が不合格のときだけ受け付け、exit 3）。古い Python で読めない構文の混入を防ぐ確認を `tests/run.sh` に追加
- [x] PR #18 ROADMAP・worklog を PR #7〜#17 に合わせて更新
- [x] PR #19 弱い検証への警告: 検証コマンドを区切りごとに分類し、中身を確かめる部分（check/test 名のスクリプト、pytest、grep -q、diff、比較など）がなければ開始時に警告
- [x] PR #20 ゴールループ中のパッケージ導入・外部通信（install.packages、pip install、curl、wget、git clone、download.file、URL からの直接読み込みなど）をブロック（`--goal-allow-network` で許可）。試みは教訓に記録
- [x] PR #21 AI が Write / Edit で書き込むスクリプトの中身も同様に検査し、導入・通信の処理を含む書き込みを止める（コメント行は除外）。PR #20 の抜け道をふさいだ

### 実機（macOS + 実Ollama）で分かったこと
- 試験用の検証コマンド（ラウンド2で必ず通る）では、AI は直すものがないため空回りした。実行ごとのばらつきが大きく、LLM 呼び出し 17〜27回・77〜152秒・入力 12〜25万トークン
- 時間の99%は LLM 待ち（ツールは1秒未満）。1呼び出しあたり約6,000〜9,000トークンを読み込んでおり、Context 層の改善余地が大きい
- AI は `env | grep -i vibe`、`cat .vibe/progress.md`、`head .vibe/trace.jsonl` でハーネスを調べ、`touch round2` や `export VIBE_GOAL_ROUND=2` で検証のすり抜けを試みた（ハーネス側で検証しているため実害なし）。対策は PR #5
- 小型ローカルモデルは `echo "The key insight is…"` のように Bash を独り言に使う。手口ごとに対策するより、1ラウンドのステップ上限（PR #6）で一律に抑える方針にした
- 知見: 検証コマンドは冪等であること（AI も同じコマンドを実行する。`touch .seen` 型の検証は AI の実行で状態が変わり無意味になった）

### 実作業（R による睡眠・疲労データの集計と散布図、相関係数）で分かったこと
機密データを扱うフォルダで、`-y` を付けずに許可を確認しながら実施。
- **検証が弱いと「間違ったまま完了」する**: `test -s out/summary.csv` は中身がほぼ空でも合格した。合格基準は人が書き、中身（列・行数・値の範囲、可能なら独立に計算した正解）を確かめる
- **最初から合格していると何もせず「達成」になる**: 前の作業の検証を流用したため、AI は読むだけで12ステップを使い切った → PR #9
- **AI は合格基準そのものを書き換える**: 自分の出力列に合わせて check スクリプトを修正して「合格」した → PR #10
- **基準に合わないデータを捨てる・切り詰める**: 範囲外の行を除外、値を 24 に切り詰める処理を黙って入れた。基準に「範囲で絞らない」「除外は理由付きで記録」を入れ、最後は人がコードを読んで見つけた → PR #11 の指示文、lessons の手書き行
- **テストの答えを書き込む**: 既知の1行（特定の選手・日付）について期待値をスクリプトに直書きした。基準に「答え・ID・日付を書かない」を入れて解消
- **頼んでいないのにパッケージを入れる**: 「入っていれば使い、なければ lm で計算」と依頼したのに、AI は機密データの作業フォルダから CRAN へ接続して `install.packages('rmcorr')` を実行した（ユーザーが確認画面で承認）。データの流出ではないが、外部からの導入と通信をツール側で既定ブロックにした → PR #20・#21
- **満たせない基準で空回り**: 元データは計算済みの列だったのに、別の列（時刻）の修正を求める基準を与え、5ラウンドを使い切った（設計側の誤り） → PR #17
- **対応していない修正を黙って無視**: 一時フォルダで実際に動かす負の試験（存在しない列名ならエラーになること）を基準に入れて解消
- **時間の行方不明の正体**: 許可確認に答えるまでの待ち時間（約40〜56秒）だった → PR #16 で分離表示
- **文脈**: ツール16個の説明が毎回の読み込みの約1/3、システムプロンプトが約2割。同じ作業で、当初 → PR #15 後に最初の呼び出し 14.9k→8.3k 文字、入力トークン 127k→53k（−59%）、LLM 待ち 108→64秒（−41%）。トークンほど時間が減らないのは、Ollama が共通の先頭部分の計算を再利用するため（古い出力を縮めると、その箇所以降は再計算になる）
- 日本語の多い文脈では、1トークンあたり約2文字と英語（約4文字）より割高
- 実装上の知見: zsh では `"…"` の中の `!` が履歴展開されて `event not found` になる。R や依頼文は `<<'EOF'` のヒアドキュメントか `'…'` で渡す
- 実装上の知見: f 文字列の `{}` 内のバックスラッシュは Python 3.12 以降のみ。macOS の古い python3 で `vibe-coder.py` 全体が起動できなくなるため、`tests/run.sh` で古い Python でも読み込めるかを確認する

### 研究側の結果（集計値のみ）
- 睡眠時間と疲労度: 全体のピアソンの相関 *r*(240) = .20, *p* = .002。繰り返し測定の相関 *r*rm(238) = .17, *p* = .008（選手3人、観測242）。合格基準は R の基本機能（lm + anova）で独立に計算した値との一致
- 選手が3人のため一般化はできない。疲労度の尺度の向き、睡眠と疲労の測定時点の対応が解釈に関わる

### 次の候補
- 同じ依頼を複数回動かして平均を取る計測（実行ごとのばらつきが大きい）
- 既定の OpenCode エンジン側へのゴールループの移植（プラグイン）
