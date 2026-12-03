# ImmortalWrt-ImageBuilder

用 ImageBuilder 構建 ImmortalWrt 25.12.2，給 N1 和 OECT 使用，不用完整源碼編譯。

## 支援板子

| 板子 | 晶片 | 核心 | 備註 |
| --- | --- | --- | --- |
| N1 | s905d | 6.12.y | 含 honk |
| OECT | RK3566 / wxy-oect | 6.1.y | 不含 honk |

## 預設設定

- 管理 IP：`192.168.50.99` 無密碼
- 網關 / DNS：`192.168.50.1`
- DHCP：關閉，電腦要手動設固定 IP，例如 `192.168.50.10` 才能連入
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

第一次開機請連接網絡，後台自動下載安裝（請等待幾分鐘）：

- N1：`luci-app-amlogic` + `honk` + `luci-app-honk` + `tailscale`
- OECT：`luci-app-amlogic` + `tailscale`，無 `honk`（可安裝 k6.12.18 版手動嘗試安裝 honk，詳詳看官方說明或看 Releases 相關說明。）

可選：查看 `/tmp/auto-install.log`，如顯示 `auto-install done` 便是成功。

## honk / doona

只限 N1，OECT 無 honk。

- doona 面板：`http://192.168.50.99:9527/`
- 請使用 IP 打開，不能用域名
- 第一次打開要建管理員帳號

## 構建方法

1. 打開 `Actions`，選 `Build ImmortalWrt-25.12.2 for armsr_armv8`
2. `Run workflow`，選 `board`：`N1`、`OECT`、`all`
3. 編譯完成在 `Releases` 下載對應的 `.img.gz`

## 刷機方法

1. 下載 `Releases` 的 `.img.gz`，不用解成 `.img`
2. 用 `balenaEtcher` / `Rufus` 直接寫 `.img.gz` 到 U 盤
3. N1：U 盤啟動，開寶盒寫入 `emmc`，拔走 U 盤再從 `emmc` 啟動
4. OECT：不能 U 盤啟動，目前未測

## 感謝

感謝所有無私奉獻的開發者們！！
