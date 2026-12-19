# 温度报警灯（ESP32-S3）固件托管

雏鸟保温箱温度报警灯：SHT30 测温湿、区间报警、四色 LED 状态、24 小时温度曲线、网页 + 安卓 App、板子自己 OTA 升级。

## 为什么用 api.github.com 当固定地址

国内网络直连 `raw.githubusercontent.com` 和 jsDelivr 经常超时，只有 `api.github.com` 能稳定访问，所以固件去 GitHub 接口拿清单（接口返回的文件内容是 base64，固件里自己解）。

## 固定地址（板子开机不会变）

```
https://api.github.com/repos/Buding0423/temp-alarm-led/contents/latest.txt
```

`latest.txt` 就四行：

```
版本号
固件 .bin 直链
字节数
md5
```

`latest.json` 是给人看的同一份信息。

## 发新版的步骤

1. 改完固件，`#define FW_VERSION` 改成新版本号，重新编译导出 `.bin`
2. 传上去拿到直链
3. 改 `latest.txt`（版本号 + 新直链）提交
4. 板子访问 `/api/checkupdate` 就会自己下载、烧录、重启

## 板子上的接口（Basic 认证）

| 接口 | 作用 |
|---|---|
| `GET /api/checkupdate` | 看云端有没有新版，有就下载烧录并重启；同版本返回 `upToDate:1` |
| `GET /api/checkupdate?force=1` | 不管版本号，强制重刷 |
| `GET /api/pull?url=<直链>` | 按指定网址刷固件（自己找的镜像也能用） |
| `GET /api/status` | 温湿度、区间、日龄、ssid 等 |
| `GET /api/history` | 24 小时曲线（5 分钟一点，288 点） |
| `GET /api/version` `/api/versions` | 安卓 App 更新包版本 / 列表 |
| `GET /api/debug?since=N` | 板子日志与运行状态 |
| `GET /api/reboot` | 重启 |

## 安全说明

- 固件里**不含** WiFi 名字和密码：开机从 flash 读，第一次在网页上填一次（存 NVS）。
- 固件里**不含**任何 App 安装包；安卓 App 由板子自己当更新服务器（`/ota/<文件>`）。
