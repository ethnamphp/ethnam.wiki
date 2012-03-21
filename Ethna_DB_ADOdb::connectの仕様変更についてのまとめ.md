Ethna_DB_ADOdb::connectの仕様と実装の変遷について整理します。

# 経緯
## そもそも何が問題だったのか？

### 問題点１：コメントと実装の不一致

もともと(Ethna2.5.0）次のようになっていた。

* Ethna_DB::connectのコメント @return mixed   0:正常終了 Ethna_Error:エラー
* Ethna_DB_ADOdb::connectのコメント： @return mixed   0:正常終了 Ethna_Error:エラー
* Ethna_DB_ADOdb::connectの実装：接続に成功すればtrue, 失敗すればfalseを返す

### 問題点２　接続失敗しても、成功扱いになっていた。
Ethna_Backend::getDB()の実装が下記のようになっていた。

       $r = $this->db_list[$db_varname]->connect();
        if (Ethna::isError($r)) {
            $this->db_list[$db_varname] = null;
            return $r;
        }

よって、常に成功扱いになっていた。

### DQNEOによるコメント修正

https://github.com/ethna/ethna/pull/12/files

中途半端にEthna_DB_ADOdb::connectのコメントだけ直した。
これがいけなかった。

問題点２は残ったままなのと、Ethna_DBとEthna_DB_ADOdbのコメントが一致しないという新たな問題が発生した。

### ryuzo98さんによる改修

https://github.com/ethna/ethna/pull/38/files

このコミットによって、connectの実装が変わった。true or Ethna_Errorを返すようになった。

よって、問題点２が解消された。

逆に、

* Ethna_DB::connectのコメント(0 or Ethna_Error)
* Ethna_DB_ADOdb::connectのコメント(true or false)
* Ethna_DB_ADOdb::connectの実装(true or Ethna_Error )

が全部バラバラになった。

## どうすればよいのか？

### 仕様を決める。

 0:正常 Ethna_Error:エラー
とする。

### 実装直す。

上記仕様になるように実装を直す。
