# zxing-wasm 2.2.0（同一オリジン配信用の固定コピー）

mizarScan の読み取りエンジン。外部CDNから実行コードを読み込まないよう、npm公開パッケージの必要ファイルだけを無改変で同梱する（エンジンのバージョンは変更していない）。

- 入手元：npm `zxing-wasm@2.2.0`（https://www.npmjs.com/package/zxing-wasm ）
- パッケージ完全性（npm `dist.integrity`）：`sha512-RyHxVaAHsLSDzmwcAG05IF8sVOE5Ta2JT1dRDh0mzVZOIiDXZstsjkqvKHasN1n4lvFSbX7ngkHDufnt/XI07Q==`（取得したtarballと一致を確認）
- 同梱ファイルと SHA-256：
  - `dist/iife/reader/index.js`：`20e8b06534ea9c2513b7adb042b79237142599d0a900d813ad0bd32612999651`（`index.html` で SRI `sha384-ORNjogcRMJwz3SxEKsqA1Lh0P5UhEDmCpZ0s7Rl+fJgeKesLHqqP56lbOkY4RjRH` を検証）
  - `dist/reader/zxing_reader.wasm`：`68d20eb8c486afabf49fab6d9fbc5f118df8648ec6200e8039ef8912a169c00c`（`index.html` で読み込み後にSHA-256を照合してから実行）
- ライセンス：
  - zxing-wasm 固有コード：MIT License（`LICENSE`）
  - zxing-cpp：Apache License 2.0（`LICENSE-zxing-cpp`、https://github.com/zxing-cpp/zxing-cpp ）
  - zxing-wasm の `src/cpp/ZXingWasm.cpp`：Apache License 2.0（`LICENSE-zxing-wasm-cpp`）
  - 出典：zxing-wasm README「Licenses」。ライセンス本文は各リポジトリから取得。

ファイルを差し替える場合は、`index.html` の `ZX_JS_SRI`・`ZX_WASM_SHA256` と本書のハッシュを同時に更新し、回帰試験を行うこと。
