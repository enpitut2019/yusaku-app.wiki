
|アクション |HTTPメソッド  | エンドポイント | パラメータ | 補足 | 
----|----|----|-----|----|
|エピソードの投稿 |POST  | api/episode | '{"year":INTEGER,"prefecture":STRING,"content":TEXT,"name":STRING}' | prefectureは「大分県」のような文字列 |
|エピソードの取得(200件) |GET  | api/episodes |  |
|特定のエピソードの取得（情報の更新） |GET  | api/episode/:id |  | 
|「自分のことかも？」を押す |POST | api/reaction/me | '{"id":INTEGER,"prefecture":STRING}' | prefectureは「oita」のような文字列 |
|「知り合いのことかも？」を押す |POST | api/reaction/friend | '{"id":INTEGER,"prefecture":STRING}' | prefectureは「oita」のような文字列 |
|🤟を押す |POST | api/reaction/like | '{"id":INTEGER}' |  |