# ANPSC · Alpine、Nginx 與 PHP 7 容器範例

本分支保留 [tcyfree/lnmp-docker](https://github.com/tcyfree/lnmp-docker) 的早期容器設定，適合閱讀舊版 PHP、Nginx、Supervisor 與排程如何共同啟動。基底映像與套件來源年代較早，請限於隔離環境，不要用於正式服務。

## 閱讀順序

1. [Dockerfile](Dockerfile) 組合執行環境，並複製預設的 HTTP 站台。
2. [Nginx 設定](nginx/conf.d/default.conf) 將 PHP 請求交給 [PHP-FPM](php/www.conf)。
3. [Supervisor 設定](supervisor/conf.d/supervisord.conf) 列出各服務的啟動指令。

## 在設定檔中追蹤一個 PHP 請求

以 HTTP 請求 `/reports?page=2` 為例，假設站台根目錄沒有 `reports` 檔案或目錄。

1. [預設站台](nginx/conf.d/default.conf)的 `try_files` 會退回 `/index.php?page=2`，再進入 PHP 的 location。
2. 依 [Nginx FastCGI 參數說明](https://nginx.org/en/docs/http/ngx_http_fastcgi_module.html#fastcgi_param)，`SCRIPT_FILENAME` 在這裡是 `$document_root$fastcgi_script_name`。展開後是 `/usr/share/nginx/html/public/index.php`，與 [Dockerfile](Dockerfile) 複製首頁的位置相同。查詢參數不屬於檔名。
3. `fastcgi_pass` 指向 `unix:/var/run/php-fpm.sock`。去掉 `unix:` 前綴，應與 [PHP-FPM 的 `listen`](php/www.conf) 完全相同。

閱讀舊設定時可先比對檔案路徑和通訊端路徑，兩者都能離線確認。

## 在本機檢查

如需重現，先核對套件來源，並將連接埠綁定到本機。首頁只會回傳一行 PHP 狀態文字。

```sh
docker build -t anpsc:local .
docker run --rm -p 127.0.0.1:8096:80 anpsc:local
```

[HTTPS 設定範例](nginx/conf.d/ssl.default.conf) 預設不啟用。測試時請自備專用憑證，在執行時以唯讀方式掛載設定檔與 `/etc/nginx/cert/server.pem`、`/etc/nginx/cert/server.key`。不要把私鑰放進映像或提交至 Git。
