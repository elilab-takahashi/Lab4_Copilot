[目次](gitmanual.md) / 第2部

# 10　ブランチを統合する

現在のブランチへ別ブランチの変更を取り込みます。

![ブランチが分かれて統合される流れ](images/branches.svg)

*図：mainから作業用ブランチ（feature）を分け、後で統合する例。*

## 変更を取り込む

```bash
git switch main
git merge ブランチ名
```

## 競合を解決する

競合した場合はファイルを修正し、解決後にステージしてコミットします。

```bash
git add ファイル名
git commit
```

---

[← 前の章](section9.md)　｜　[目次](gitmanual.md)　｜　[次の章 →](section11.md)
