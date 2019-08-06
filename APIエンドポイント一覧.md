
|アクション |HTTPメソッド  | エンドポイント | パラメータ |
----|----|----|-----
|エピソードの投稿 |POST  | api/episode | '{"year":INTEGER,"prefecture":STRING,"content":TEXT,"name":STRING}'
|エピソードの取得(200件) |GET  | api/episodes |  
|特定のエピソードの取得（情報の更新） |GET  | api/episode/:id |  
|「自分のことかも？」を押す |POST | api/reaction/me | '{"id":INTEGER,"prefecture":STRING}'
|「知り合いのことかも？」を押す |POST | api/reaction/friend | '{"id":INTEGER,"prefecture":STRING}'
|🤟を押す |POST | api/reaction/like | '{"id":INTEGER}'