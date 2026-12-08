[目次](gitmanual.md) / 第1部

# 02　ユーザー情報を設定する

コミットに記録する名前とメールアドレスを設定します。

## 名前とメールアドレスを設定する

```bash
git config --global user.name "名前"
git config --global user.email "メールアドレス"
```

## 設定を確認する

現在の設定を確認します。

```bash
git config --list
```

> リポジトリだけに設定する場合は、`--global`を外して実行します。

---

[← 前の章](section1.md)　｜　[目次](gitmanual.md)　｜　[次の章 →](section3.md)
