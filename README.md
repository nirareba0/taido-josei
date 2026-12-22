# 中高生の場に使える助成金

https://josei.taido-design.jp/ の中身。

- `data.json` 載せている助成（正本）
- `template.html` 見た目
- `index.html` 上の2つから作られる。手で直さない

更新は AIOS の `node tools/funding-site.mjs update`。手で直したときは `node tools/funding-site.mjs build` のあと commit して push する。
