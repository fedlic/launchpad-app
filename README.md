# launchpad-app — Launchpad Finger Drums

> A single-file Web MIDI finger-drumming app for Novation Launchpad (MK2 / X / Mini MK3). All drum sounds are synthesized live with WebAudio — no samples. Drag & drop your own audio onto pads, switch between acoustic / TR-style / FM kits, and play from the hardware, the on-screen grid, or your keyboard. Just open `index.html` in Chrome.


Novation Launchpad 用のオリジナルWebアプリ。単一HTMLファイル（`index.html`）だけで動きます。
Mac の Chrome で開いて使ってください（Web MIDI API が必要なので Safari / Firefox では本体連携ができません）。

## 接続手順

1. Launchpad を USB で Mac に接続する
2. Chrome で `index.html` を開く
3. 「オーディオを有効化」ボタンを押す（ブラウザの自動再生制限のため初回のみ）
4. MIDI アクセスの許可ダイアログが出たら許可する
5. Launchpad が自動検出され、画面上部に接続状態が表示されます
   - 自動で選ばれない場合は、画面のセレクトから入出力ポートを手動で選べます
   - 本体が無くても、画面の8×8グリッドをクリック／タップすれば演奏できます

## 演奏

- 本体パッド、画面グリッド、キーボード（下4段分）のどれでも叩けます
- 叩いたパッドは本体LEDと画面の両方が光ります（強さで少し色が変わります）
- 配置：下2段がキック／スネア／ハット等の主要ドラム、上段がタム／シンバル／パーカッション／音程付きベル／効果音
- 音量は画面のスライダーで調整

## キットの切替

画面のキットボタンで3種を切り替えます。音はすべて WebAudio でその場合成しています（サンプル不使用）。

- **キットA「アコースティック」**：生ドラム寄り
- **キットB「TR系エレクトロ」**：808/909 風の電子ドラム
- **キットC「FM系」**：FM合成のメタリックな音色（M-VAVE FM-1 っぽい方向性）

## 音の入れ替え

- **ドラッグ＆ドロップ**：音声ファイル（wav / mp3 / ogg 等）を画面のパッドに落とすと、そのパッドの音が差し替わります。複数ファイルを落とすと隣のパッドへ順に入ります
- **割当モード**：割当モードをONにしてパッドをクリック → ファイル選択でも割り当てられます
- 割り当てはブラウザ（IndexedDB）に保存され、次に開いたときも残ります（キットを切り替えても保持されます）
- **戻す**：パッド単位のリセット、または全リセット（確認あり）で内蔵音に戻せます

## 対応機種の注記

- ノート配置は Launchpad **MK2 / X / Mini MK3 系**の標準グリッド（最下段 11–18 〜 最上段 81–88）を前提にしています
- 本体は **Programmerモード等、グリッドがノートを送るモード**で使う想定です（機種により初期モードが異なります。パッドを押して画面が反応しない場合は本体のモード切替を確認してください）
- LEDの色はMK2カラーパレットの近似です。機種により色味が多少異なります
- 初代Launchpad / Launchpad S など旧機種はノート配置が異なるため対象外です
- 右列・上段の丸ボタンは v1 では未使用です

## 既知の制限

- 実機での動作確認はまだ行っていません（開発環境に実機がないため）。LEDの最終的な色味・モード周りは実機で微調整が必要な場合があります
- ユーザー音源の保存はブラウザ単位です。別のブラウザ／プロファイルでは引き継がれません
- 大きな音声ファイルは読み込みに時間がかかります。ワンショット向きの短い音がおすすめです

## ファイル

- `index.html` — アプリ本体（これ1つで完結、オフライン動作）
- `SPEC.md` — 仕様書

## License

MIT — see [LICENSE](LICENSE).
