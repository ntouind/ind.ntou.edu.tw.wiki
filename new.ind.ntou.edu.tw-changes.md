1. 安裝 Ubuntu 14.04 Server 版，安裝 SSH 伺服器
1. 安裝 Fail2ban，保護 SSH 服務免於密碼窮舉攻擊
1. [修正以 sudo 執行的命令預設會保留呼叫者的 HOME 環境變數的問題(Launchpad Bug #1373495)](https://gitcafe.com/ezgo/ezgo12/tickets/45)
1. 安裝 Git 版本控制系統
    * [Git - 預設保留 1 小時 HTTPS 驗證資訊](https://github.com/ntouind/ind.ntou.edu.tw-etckeeper/commit/cf7d5c8f94a899c059d29e0e331a4c700b8e7e0e)
1. 安裝 etckeeper，管理設定檔版本
    * [etckeeper - 忽略使用者帳號資料庫備份檔](https://github.com/ntouind/ind.ntou.edu.tw-etckeeper/commit/07d1c66aae4171e49acea281ecb1e29db291176e)
1. 安裝 Apache Web 伺服器
1. Apache - 將 Ubuntu 提供的預設首頁(/var/www/html/index.html)改名為 index.ubuntu_original.html
1. Apache - 設定 ServerName
1. Apache - 禁止在沒有索引頁面時列出目錄下的檔案
1. Apache - 禁止印出伺服器簽名
1. 設定自製首頁
1. 安裝 Z Shell 並設定為使用者預設殼程式