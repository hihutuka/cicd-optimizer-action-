# CI/CD Optimizer Action ⚡

GitHub Actionsのワークフロー実行履歴を分析し、最適化の提案を行うActionです。

## ✨ 特徴
- ⏱️ 実行時間の分析とボトルネック特定
- 📦 キャッシュ効率のチェックと改善提案
- 🚀 並列実行可能なジョブの検出

## 🚀 使い方

```yaml
name: CI Optimizer
on:
  schedule:
    - cron: '0 0 * * 0' # 毎週日曜日に実行
  workflow_dispatch:

jobs:
  analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: hihutuka/cicd-optimizer-action@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          days-to-analyze: 14
```

## ライセンス
MIT License
