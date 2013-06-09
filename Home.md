## Ethna本家との関係
Ethnaのver2.3.5とver2.5.0と2.6.0beta2をごちゃまぜにしたのがEthnamです。

## Ethnaとの歴史的共通点
コミット`f23dc11` から分岐してきました。そこが共通の祖先です。

https://github.com/ethna/ethna/commit/f23dc117c589d82a788c5735bce591e955d44b35
https://github.com/DQNEO/ethna/commit/f23dc117c589d82a788c5735bce591e955d44b35

## cheeseブランチとdevelopブランチの差分を解消する方法
全体の差分を見る

```
git diff --stat  cheese develop
```
行数の差異が小さいファイルに注目して、ファイルの差分を見る
```
git diff cheese develop dir/file.php
```

基本はdevelopの方が進んでいる。

全部cheeseにmergeしてよいなら、
`git cherry-pick`または`git cat-file -p` を使ってcheeseブランチに反映させる。

```
# cherry-pickする場合
git checkout cheese
git cherry-pick deadbeaf
```

```
# cat-file -pする場合
git checkout cheese
git cat-file -p develop:dir/file.php > dir/file.php
```

