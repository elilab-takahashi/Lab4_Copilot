[目次](gitmanual.md) / 第2部

# 08　ブランチを作成・一覧表示する

![ブランチが分かれて統合される流れ](images/branches.svg)

*図：mainから作業用ブランチ（feature）を分け、後で統合する例。*

## ブランチを一覧表示する

ブランチ一覧を確認します。

```bash
git branch
```

## ブランチを作成する

新しいブランチを作成します。

```bash
git branch ブランチ名
```

作成と切り替えを同時に行う場合は次を使います。

```bash
git switch -c ブランチ名
```

---

[← 前の章](section7.md)　｜　[目次](gitmanual.md)　｜　[次の章 →](section9.md)
