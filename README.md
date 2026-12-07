# 致勝關鍵｜森林桌遊（真人跨裝置連線版）

以原本森林桌遊為基礎，新增 2～4 位真人玩家透過六位數房間代碼連線遊玩。原本單人電腦模式與同一裝置多人模式保留。

## 專案檔案

- `app.py`：Flask + Flask-SocketIO 伺服器，管理房間、玩家回合及伺服器端遊戲狀態。
- `index.html`：原本遊戲介面與新增的跨裝置房間大廳、手牌及同步介面。
- `requirements.txt`：Flask、Flask-SocketIO、Eventlet 與 Gunicorn。

## 本機執行

```bash
python -m venv .venv
# Windows PowerShell：.venv\\Scripts\\Activate.ps1
# macOS / Linux：source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

瀏覽 `http://127.0.0.1:5000`。可用不同瀏覽器或手機連線到同一個可連通的伺服器位址測試。

## Render 部署設定

將 `app.py`、`index.html`、`requirements.txt`、`README.md` 放在 GitHub repository 根目錄，Render Web Service 設定：

- Build Command：`pip install -r requirements.txt`
- Start Command：`gunicorn --worker-class eventlet -w 1 app:app`

必須使用單一 worker，因為目前房間狀態存在伺服器程序記憶體中；多 worker 會造成不同連線看到不同房間狀態。若日後要支援多 worker 或跨區擴充，需再加入 Redis 訊息佇列與持久化儲存。

## 多人遊玩

1. 在網站選擇「多人連線（房間代碼加入・2–4 位真人）」。
2. 房主輸入名稱、選擇角色並建立房間。
3. 分享六位數房間代碼，其他玩家輸入代碼加入。
4. 至少 2 位、最多 4 位玩家加入後，由房主開始遊戲。
5. 伺服器管理每位玩家的手牌與回合；玩家只會收到自己的手牌，其他玩家的選牌在回合公開前不會傳送。

## 注意事項

- 房間資料目前存在記憶體中；Render 重新部署、重啟或服務休眠後，未完成的房間可能消失。
- 此版本使用單一 Render Web Service worker 以確保 Socket.IO 房間狀態一致。
- 前端 Socket.IO 用戶端由 CDN 載入，使用網站時需能連線至 CDN。
