# ImmortalWrt-ImageBuilder

使用 ImageBuilder 構建 ImmortalWrt 25.12.2，適配 N1 / OECT 旁路由模式。

## 支援盒子

| 盒子 | 晶片 | 核心 | 備註 |
| --- | --- | --- | --- |
| N1 | s905d | 6.12.y | 含 honk |
| OECT | RK3566 / wxy-oect | 6.12.y | 含 honk |

## 預設設定

- 管理 IP：`192.168.50.99`
- 密碼：`無`
- 網關 / DNS：`192.168.50.1`
- DHCP：`關閉`
- 分區：`512/2048`

## 內置套件

- `luci` + `luci-ssl`
- `luci-app-argon-config`
- `luci-app-homeproxy`
- `luci-app-openclash`
- `luci-app-passwall`
- `luci-app-samba4`
- `luci-app-ttyd`
- `luci-app-vlmcsd`
- `docker` + `dockerman`
- `btrfs-progs`、`e2fsprogs`、`fdisk`、`jq`

## 首次開機自動安裝

第一次開機請連接網絡確保可正常 `上網` ，後台自動下載安裝（請等待幾分鐘）：

- N1：[`luci-app-amlogic`](https://github.com/ophub/luci-app-amlogic) + [`honk`](https://github.com/daeuniverse/honk) + [`luci-app-honk`](https://github.com/QiuSimons/luci-app-daeuniverse) + [`tailscale`](https://github.com/GuNanOvO/openwrt-tailscale)
- OECT：[`luci-app-amlogic`](https://github.com/ophub/luci-app-amlogic) + [`honk`](https://github.com/daeuniverse/honk) + [`luci-app-honk`](https://github.com/QiuSimons/luci-app-daeuniverse) + [`tailscale`](https://github.com/GuNanOvO/openwrt-tailscale)


## 可選

連上網絡開機等兩分鐘左右 SSH 連接 192.168.50.99 默認 root 無密碼，輸入 `cat /tmp/auto-install.log`，看到最後顯示 `auto-install done` 便是安裝完成。
如沒看到最後顯示 `auto-install done` 應該是安裝還沒完成，多等一會再次輸入 `cat /tmp/auto-install.log`。
初次開機無法連網或需修改 IP，可先改好 IP 接回自家網絡後再次開機（請等待幾分鐘），後台會繼續下載安裝。

## honk / doona

- doona 面板：`http://192.168.50.99:9527/`
- 請使用 IP 打開，不能用域名
- 第一次打開要建管理員帳號

## 構建方法

1. 打開 `Actions`，選 `Build ImmortalWrt-25.12.2 for armsr_armv8`
2. `Run workflow`，選 `board`：`N1`、`OECT`、`all`
3. 編譯完成在 `Releases` 下載對應的 `.img.gz`

## 刷機方法

N1：
1. 下載 `Releases` 的 `.img.gz`，不用解成 `.img`
2. 用 `balenaEtcher` / `Rufus` 直接寫 `.img.gz` 到 U 盤
3. U 盤啟動，開寶盒寫入 `emmc`，拔走 U 盤再從 `emmc` 啟動

## 更新方法

- 可使用晶晨寶盒 `手動上傳更新` 或 `在線下載更新`，默認勾選保留配置。
- 更新前請先備份。

OECT：
請使用 RKDevTool

## 感謝

感謝所有無私奉獻的開發者們！！
