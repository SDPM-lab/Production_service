# production_service

Demo service in microservice architecture

實驗室微服務架構示範中的產品（Production）服務，負責商品資料與庫存。以 CodeIgniter 4 撰寫，並透過 [`monken/codeigniter4-burner-roadrunner`](https://github.com/monkenWu/CodeIgniter4-Burner-RoadRunner)在 RoadRunner 上執行。可與 [Anser](https://github.com/SDPM-lab/Anser) 的教學專案（例如 [Anser-Tutorial-Workerman](https://github.com/SDPM-lab/Anser-Tutorial-Workerman)）搭配使用。

> **專案狀態**：最後一次提交為 2023-10-01，之後沒有再更新，目前不再維護。

## 技術組成

| 項目 | 內容 |
| --- | --- |
| 框架 | CodeIgniter 4（`codeigniter4/framework` `^4`），PHP `^7.3 \|\| ^8.0` |
| 伺服器 | RoadRunner（`monken/codeigniter4-burner-roadrunner`） |
| 容器映像 | `webdevops/php:8.1`，服務名稱 `production-service`，主機埠 `8081` 對應容器埠 `8080` |
| 資料庫 | PostgreSQL 11.12（服務名稱 `production_DB`，主機埠 `8310` 對應容器埠 `5432`） |

## 指令

### 初次部署
初次部署環境請記得建立 `anser_project_network` 網路，以利服務間的溝通。

```bash
docker network create anser_project_network
```

### 啟動環境

```bash
docker compose up
# 或
docker compose up -d
```

當你執行 `docker compose up` 後，容器會執行 `app/start_service.sh`：若沒有 `vendor` 資料夾就先執行 `composer install`，必要時以 `php spark burner:init RoadRunner` 初始化 RoadRunner，最後以 `php spark burner:start` 打開伺服器。

### 關閉開發環境

```bash
docker-compose down
```

### 初始化資料庫

```bash
docker-compose exec production-service php spark migrate
```

會建立 `production`（商品）、`inventory`（庫存）與 `history`（庫存異動紀錄）資料表。

### 執行資料表資料填充

```bash
docker-compose exec production-service php spark db:seed Production
```

會建立 100 筆隨機商品，並同時建立對應的庫存與異動紀錄。

## 可用 API

所有路由定義於 `app/app/Config/Routes.php`。

### `api/v1`

| 方法 | 路徑 | 說明 |
| --- | --- | --- |
| GET | `/api/v1/products` | 商品清單，可帶 `limit`、`offset`、`search`、`isDesc` 查詢參數 |
| GET | `/api/v1/products/{id}` | 商品詳細資訊 |
| POST | `/api/v1/products` | 建立商品（`name`、`description`、`price`、`amount`） |
| PUT | `/api/v1/products/{id}` | 更新商品資訊（JSON） |
| DELETE | `/api/v1/products/{id}` | 刪除商品 |
| POST | `/api/v1/inventory/addInventory` | 增加庫存 / 庫存補償（`p_key`、`o_key`、`addAmount`、`type`） |
| POST | `/api/v1/inventory/reduceInventory` | 減少庫存（`p_key`、`o_key`、`reduceAmount`） |

`Routes.php` 另外定義了 `DELETE /api/v1/inventory/{id}`，但 `app/Controllers/v1/InventoryController.php` 中沒有對應的 `delete` 方法。

### `api/vDtm`

另有一組全部使用 POST 的路由，供分散式交易實驗使用（`app/Controllers/Dtm`）：`products/list`、`products/show`、`products/create`、`products/update`、`products/delete`、`inventory/addInventory`、`inventory/reduceInventory`、`inventory/delete`。

### Postman

請參考根目錄下的 `Production Service.postman_collection.json` 檔案，將可使用的 API 匯入 Postman 中。

## 專案結構

```
app/                     # CodeIgniter 4 專案根目錄（掛載到容器的 /app）
├── app/
│   ├── Config/Routes.php
│   ├── Controllers/v1/  # api/v1 控制器
│   ├── Controllers/Dtm/ # api/vDtm 控制器
│   └── Database/        # Migrations 與 Seeds
├── tests/               # PHPUnit 測試（v1、vDtm）
└── start_service.sh     # 容器啟動腳本
docker-compose.yml
Production Service.postman_collection.json
```

## 授權

`app/LICENSE` 為 CodeIgniter 4 app starter 附帶的 MIT License。
