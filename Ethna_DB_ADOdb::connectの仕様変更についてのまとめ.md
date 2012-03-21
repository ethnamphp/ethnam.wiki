Ethna_DB_ADOdb::connectの仕様と実装の変遷について整理します。

# 経緯
## 何が問題だったのか？

### 問題点１：コメントと実装の不一致

もともと(←あとでバージョン調べる）、Ethna_DB_ADOdb::connectには次のようになっていた。

* コメント： @return mixed   0:正常終了 Ethna_Error:エラー
* 実装：接続に成功すればtrue, 失敗すればfalseを返す

### 問題点２　接続失敗しても、成功扱いになっていた。
:Ethna_Backend::getDB()の実装が下記のようになっていた。

       $r = $this->db_list[$db_varname]->connect();
        if (Ethna::isError($r)) {
            $this->db_list[$db_varname] = null;
            return $r;
        }

よって、常に成功扱いになっていた。

### ryuzo98さんによる改修
https://github.com/ethna/ethna/pull/38/files

このコミットによって、connectの実装が変わった。true or Ethna_Errorを返すようになった。

よって、問題点２が解消された。

