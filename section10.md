# 10. ブランチを統合する

現在のブランチへ別ブランチの変更を取り込みます。

```bash
git switch main
git merge ブランチ名
```

競合した場合はファイルを修正し、解決後にステージしてコミットします。

```bash
git add ファイル名
git commit
```
