# p5.js Template PETR+

## 概要

[TypeScript](https://www.typescriptlang.org/) やその他の代表的なツールを使って [p5.js](https://p5js.org/) のスケッチを作るためのテンプレートです。

[ほかのテンプレート](https://fal-works.github.io/p5js-templates/ja/)も見てみてください。


## [Template PETR](https://github.com/fal-works/p5js-template-petr) との違い

- [p5.js インスタンスモード](https://github.com/processing/p5.js/wiki/Global-and-instance-mode) で動作します。
    - そのため、p5.js 固有の ESLing コンフィグは不要になります。[@types/p5](https://www.npmjs.com/package/@types/p5) で十分なためです。  
ただし、[@types/p5](https://www.npmjs.com/package/@types/p5) が常に完全で正確な型宣言を提供するとは限りません。  
場合によっては、変数の型を `any` でごまかしたり、自分で型宣言を追加する必要があるかもしれません。
- [terser](https://terser.org/) を使って、出力後のコードを圧縮（minify）します。
- `index.html` のなかで、
    - `<script>` タグに `defer` 属性を追加しています。
    - 圧縮（minify）版の p5.js をロードします。これには p5.js のフレンドリー・エラー・システムを無効化する効果もあります。
- `package.json` のなかのビルドスクリプトをより簡潔に記述するため、[npm-run-all](https://www.npmjs.com/package/npm-run-all) を使います。
