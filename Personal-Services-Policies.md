## 変えたいこと

- Neo's Hatebu
    - 現状 : Heroku・Heroku Postgres
    - 検討 : NoSQL で良い。Deta.sh で足りそう。ただ、移行してまで Heroku の領域を空けたい理由もない
- Dreams
    - 現状 : Local・JSON DB Manager
    - 検討 : NoSQL で良い。Deta.sh で足りそう。未ログイン時に一部マスク処理したい
- FilmDeX
    - 現状 : Local・SQLite
    - 検討 : NoSQL でも良いかも。Deta.sh は 1MB 上限が気になる。Heroku Postgres は行数制限気になる。FlashDrive.io・Openode.io・Cloudno.de あたり？


## 懸念

- Deta.sh Base
    - `fetch` の上限は 1MB まで。全件取得できない場面が出てきそう
    - データエクスポート、バックアップの仕組みはなさげ