# 2. ユーザー情報を設定する

コミットに記録する名前とメールアドレスを設定します。

```bash
git config --global user.name "名前"
git config --global user.email "メールアドレス"
```

現在の設定を確認します。

```bash
git config --list
```

リポジトリだけに設定する場合は、`--global`を外して実行します。
