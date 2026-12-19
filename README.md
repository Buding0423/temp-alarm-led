# 温度报警灯（ESP32-S3）固件托管

雏鸟保温箱温度报警灯：SHT30 测温湿、区间报警、四色 LED 状态、24 小时曲线、网页 + 手机 App、板子自己 OTA 升级。

## 固定地址（板子自己看这里）

- 清单：`https://cdn.jsdelivr.net/gh/Buding0423/temp-alarm-led@main/latest.json`
- 清单里 `file` 字段就是固件直链（`.bin`），`version` 和板子里的版本号一致就跳过。

## 板子上的接口

| 接口 | 作用 |
|---|---|
| `GET /api/checkupdate` | 去固定地址看有没有新版，有就下载并重启 |
| `GET /api/pull?url=<直链>` | 直接按指定网址刷固件 |
| `GET /api/status` | 温湿度、区间、日龄等实时状态 |
| `GET /api/version` `/api/versions` | App 更新包版本 / 列表 |
| `GET /api/debug?since=N` | 板子日志与运行状态 |

## 说明

- 固件里不含任何 WiFi 名字和密码：开机从 flash 读，第一次在网页上填一次。
- 固件里不含 App 安装包；安卓 App 由板子自己当更新服务器（`/ota/<文件>`）。
