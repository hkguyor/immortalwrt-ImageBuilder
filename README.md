# ImmortalWrt-ImageBuilder

用 ImageBuilder 編譯 ImmortalWrt 25.12.2，給 【entity-N1¦canonical_name=N1】 和 OECT 用，不用完整源碼編譯。

## 支援板子

| 板子 | 晶片 | 核心 | 備註 |
| --- | --- | --- | --- |
| N1 | s905d | 6.12.y | 含 honk |
| OECT | RK3566 / wxy-oect | 6.1.y | 不含 honk |

## 預設設定

- 管理 IP：`192.168.50.99`
- 網關 / DNS：`192.168.50.1`
- DHCP：關閉，電腦要手動設固定 IP，例如 `192.168.50.10` 才能連入
- 分區：`512/2048`

## 內置套件

- `luci` + `luci-ssl`
- `luci-app-homeproxy`
- `luci-app-openclash`
- `luci-app-passwall`
- `luci-app-samba4`
- `luci-app-ttyd`
- `luci-app-vlmcsd`
- `docker` + `dockerman`
- `btrfs-progs`、`e2fsprogs`、`fdisk`、`jq`

## 首次開機自動裝

第一次開機後台自動裝，裝完自己刪除，不用手動：

- N1：`luci-app-amlogic` + `honk` + `luci-app-honk`
- OECT：`luci-app-amlogic`，不裝 `honk`

裝完後看 `/tmp/auto-install.log`，有 `auto-install done` 就是成功。

## honk / doona

只限 N1，OECT 沒有 honk。

- doona 面板：`http://192.168.50.99:9527/`
- 要用 IP 開，不能用域名
- 第一次開要建管理員帳號
- `yaml` 訂閱只會加入 `anytls` 和 `hysteria2`，`vless` 要用 `vless://` 連結直接加

## 編譯方法

1. 開 `Actions`，選 `Build ImmortalWrt-25.12.2 for armsr_armv8`
2. `Run workflow`，選 `board`：`N1`、`OECT`、`all`
3. 編譯完在 `Releases` 下載對應的 `.img.gz`

## 刷機方法

1. 下載 `Releases` 的 `.img.gz`，不用解成 `.img`
2. 用 `balenaEtcher` / `Rufus` 直接寫 `.img.gz` 到 U 盤
3. N1：U 盤啟動，開寶盒寫入 `emmc`，拔走 U 盤再從 `emmc` 啟動
4. OECT：不能 U 盤啟動，之後再測，編譯先跑通

## 注意

- N1 和 OECT 預設 IP 都是 `192.168.50.99`，不要同時在線，一起用時改一個就好
- `honk` 是 `alpha`，`vless` 訂閱導入不全，用 `vless://` 加入最穩
