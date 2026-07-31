# 絵文字アートグリッドモザイクデザイナー

- slug: emoji-art-pixel-mosaic-designer
- 概要: 8×8〜16×16グリッドの各セルに絵文字を選んで配置する絵文字アートエディタ。50種の絵文字パレットから選択しクリック/ドラッグで配置。消しゴムモード・全埋め・全消去対応。完成品をテキストアート（改行区切り）としてクリップボードにコピー可能。localStorageで最大10作品を保存・読込・削除。
- 技術スタック: HTML/CSS/JavaScript, Tailwind CDN, localStorage, Clipboard API
- 特記: escapeHtml()でXSS防止。ドラッグペインティング（mousedown+mouseenter）対応。タッチ操作も対応。デモ作品をプリセット表示。
