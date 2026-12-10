# Switch 静态重编译游戏与 prod.keys 下载地址

> 核对日期：2026-12-10。项目更新很快，具体版本以各项目 Releases / README 为准。

这份文档按游戏分章。每章固定给四块：

- **重编译项目**：有项目就写项目、Windows 包、要求的游戏版本；没有就写“暂无”。
- **游戏本体**：NSP / XCI / NUP 的下载页或直链。
- **prod.keys**：所有游戏共用同一个文件，每章都放同一个链接，方便单独看一章。
- **备注**：要不要更新、要不要解包、是不是自带游戏数据。

## 先看这三条

1. **有重编译项目的**：下“项目 Windows 包 + 对应版本本体/更新 + `prod.keys`”。
2. **没有重编译项目的**：先下本体 + `prod.keys`，等项目。
3. **版本要精确**：本体一般是 1.0.0；项目写“需要 1.4.3”就还要下更新。不要无脑装页面里最新的 Update。

## prod.keys（所有游戏共用）

主源（23.0.1，已核对）：

- [prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)
- 大小 15,834 B，MD5 `61ba4970aae514235fc98822c70e679e`
- 含 `header_key`、`master_key_10`–`16`、`key_area_key_application_00`–`16`、`titlekek_00`–`16`，覆盖 KeyGeneration 15/16

备用源（19.0.0，较旧但覆盖面广）：

- [AfterHrs/prodkeys](https://raw.githubusercontent.com/AfterHrs/prodkeys/main/prod.keys)

可选文件：

- [title.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/title.keys)（11,560 B；多数重编译项目不读）
- [Firmware 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Firmware.23.0.1.zip)（340,422,248 B；只影响中文/韩文/繁体字体，不是运行必需）

用法：安装器让你选 keys，就选这个 `prod.keys`；要求放目录的，放项目根目录或游戏 dump 旁边，具体看项目 README。

## 格式速查

| 格式 | 平台 | 用途 |
|---|---|---|
| NSP | Switch 1 | eShop 本体 / 更新 |
| XCI | Switch 1 | 卡带本体 |
| NUP | Switch 2 | 本体 / 更新容器 |
| NX | Switch 2 | 由 NUP 转换来的单文件 |

`nxbrew.net` 里标着 “PC Emulation / PC Build” 的 Switch 2 条目，下载页里的 **Game ROM** 部分即可，不要下它附带的模拟器；重编译项目只用 ROM / NUP。

## 目录

| # | 游戏 | 状态 |
|---:|---|---|
| [01](#g01) | 塞尔达传说：王国之泪 | 可玩 |
| [02](#g02) | 塞尔达传说：时之笛（Switch 2 重制） | 可玩 |
| [03](#g03) | 塞尔达传说：织梦岛 | 可玩 |
| [04](#g04) | 塞尔达传说：旷野之息 | 早期 |
| [05](#g05) | 塞尔达传说：智慧的再现 | 早期 |
| [06](#g06) | 超级马力欧：奥德赛 | 早期 |
| [07](#g07) | 超级马力欧兄弟：惊奇 | 早期 |
| [08](#g08) | 任天堂明星大乱斗：特别版 | 可玩 |
| [09](#g09) | 密特罗德：生存恐惧 | 早期 |
| [10](#g10) | 密特罗德 Prime 4：超越 | 可玩 |
| [11](#g11) | 马力欧赛车：世界 | 早期 |
| [12](#g12) | 咚奇刚：蕉力全开 | 早期 |
| [13](#g13) | 宝可梦：朱 / 紫 | 可玩 |
| [14](#g14) | 宝可梦 Pokopia | 可玩 |
| [15](#g15) | 宝可梦：Let’s Go（皮卡丘 / 伊布） | 早期 |
| [16](#g16) | 宝可梦：剑 / 盾 | 早期 |
| [17](#g17) | 异度神剑 2 | 早期 |
| [18](#g18) | 异度神剑 3 | 可玩 |
| [19](#g19) | 异度神剑 X：决定版 | 早期 |
| [20](#g20) | 猎天使魔女 2 | 可玩（Beta） |
| [21](#g21) | 超级卡比猎人 | 早期 |
| [22](#g22) | 马力欧赛车 8 豪华版 | 暂无重编译 |
| [23](#g23) | 集合啦！动物森友会 | 暂无重编译 |
| [24](#g24) | 斯普拉遁 3 | 暂无重编译 |
| [25](#g25) | 星之卡比：探索发现 | 暂无重编译 |
| [26](#g26) | 宝可梦传说：阿尔宙斯 | 暂无重编译 |
| [27](#g27) | 皮克敏 4 | 暂无重编译 |
| [28](#g28) | 火焰纹章：结合 | 暂无重编译 |

---

<a id="g01"></a>
## 01. 塞尔达传说：王国之泪

- **状态**：可玩
- **重编译项目**：[TotK Recomp v0.5.2](https://github.com/valentderah/totk-pc-recomp) · [Windows 包 169 MB](https://github.com/valentderah/totk-pc-recomp/releases/download/v0.5.2/TotK-Setup-0.5.2-windows.zip)
- **要求版本**：本体 1.0.0 + 更新 1.4.3（1.1.0 / 1.2.1 也支持）
- **游戏本体**：[IA 直链（1.0.0 NSP，17.15 GB）](https://archive.org/download/jggeftgwjfgyuetgfjyaetyaqfhgajeyrftajfgjaweytrfyjeqtriqiqftutgfafj/The%20Legend%20of%20Zelda%20Tears%20of%20the%20Kingdom%20%5B0100F2C0115B6000%5D%5Bv0%5D.nsp) · [nxbrew 备用页](https://nxbrew.net/the-legend-of-zelda-tears-of-the-kingdom-switch-nsp-update-eshop/)
- **更新**：[IA 直链（1.4.3 NSP，527 MB）](https://archive.org/download/NintendoSwitchGame_TotK/The%20Legend%20of%20Zelda%20Tears%20of%20the%20Kingdom%20%5BUpdate%5D%5Bv1.4.3%5D.nsp)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：IA 本体已核对 title `0100F2C0115B6000` / version 0，更新 ticket 为 `0100f2c0115b6800`。MD5：本体 `930d343329bcc6e8816cccc241081483`，更新 `6f916102ff1d1bc8869e5f3acff3e6f3`。`The_Legend_of_Zelda_Tears_of_the_Kingdom.totk.7z` 是 Linux 已编译成品，Windows 不要下。

<a id="g02"></a>
## 02. 塞尔达传说：时之笛（Switch 2 重制）

- **状态**：可玩
- **重编译项目**：[Hookshot v3.0.2](https://github.com/ItsNotRexed/Hookshot) · [Windows Builder 204 KB](https://github.com/ItsNotRexed/Hookshot/releases/download/v3.0.2/HookshotBuilder.exe)
- **要求版本**：program `0400486024DEC000`、update `v131072`、build `e0f3ccfa`
- **游戏本体**：[nxbrew（Switch 2 NUP，23.8 GB）](https://nxbrew.net/the-legend-of-zelda-ocarina-of-time-switch-2-nup-pc-emulation/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：Builder 会校验 program / update / build，其他版本不工作。`.nup`、`.nx` 或 `romfs + exefs` 都能用；页面 title ID 正好是 `0400486024DEC000`。

<a id="g03"></a>
## 03. 塞尔达传说：织梦岛

- **状态**：可玩
- **重编译项目**：[LASRecomp v0.6.2](https://github.com/peiikai/LASRecomp) · [Windows 包 101 MB](https://github.com/peiikai/LASRecomp/releases/download/v0.6.2/LAS.Recomp-v0.6.2-windows.zip)
- **要求版本**：1.0.0 / 1.0.1 / 1.1.0
- **游戏本体**：[nxbrew（Base NSP 5.98 GB；Update v1.1.0）](https://nxbrew.net/the-legend-of-zelda-links-awakening-switch-nsp-update-eshop/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：项目读的是 `exefs + romfs` 文件夹；NSP 要先解包。Base 和 1.1.0 更新任选其一即可，项目三个版本都认。

<a id="g04"></a>
## 04. 塞尔达传说：旷野之息

- **状态**：早期
- **重编译项目**：[SavageWindRecomp v0.7.1-beta.1](https://github.com/Revivedx/SavageWindRecomp) · [Windows 包 129 MB](https://github.com/Revivedx/SavageWindRecomp/releases/download/v0.7.1-beta.1/SavageWind-0.7.1-beta.1-windows.zip)
- **要求版本**：1.9.0
- **游戏本体**：[nxbrew（Base NSP 13.8 GB；Update v1.9.0；2 DLC）](https://nxbrew.net/the-legend-of-zelda-breath-of-the-wild-switch-nsp-update-dlcs-eshop/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：项目要 `exefs + romfs`；先把 1.9.0 更新应用上，再解包。预编译目前是 beta / nightly，Release 页以最新为准。

<a id="g05"></a>
## 05. 塞尔达传说：智慧的再现

- **状态**：早期
- **重编译项目**：[EoWRecomp alpha_1](https://github.com/Nycolazs/EoWRecomp) · 只有 macOS 预编译，Windows 需按 README 构建
- **要求版本**：1.0.0（不要装 1.1.0 更新）
- **游戏本体**：[nxbrew（Base NSP 5.54 GB；页面另有 Update v1.1.0，别装）](https://nxbrew.net/the-legend-of-zelda-echoes-of-wisdom-switch-nsp-update-eshop/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：title `01008CF01BAAC000`，项目直接用 NSP / XCI + `prod.keys`。README 明确写 v1.0.0 “no update”。

<a id="g06"></a>
## 06. 超级马力欧：奥德赛

- **状态**：早期
- **重编译项目**：[smo-recomp](https://github.com/Coz-0/smo-recomp) · 无预编译 release，按 README 用 Python 构建
- **要求版本**：1.4.1
- **游戏本体**：[nxbrew（Base NSP 5.23 GB；Update v1.4.1）](https://nxbrew.net/super-mario-odyssey-switch-nsp-update-eshop/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：README 说用解密后的 dump（程序 + 已应用 1.4.1 的 RomFS），项目本身不直接读 `prod.keys`；keys 仍建议留着备用。

<a id="g07"></a>
## 07. 超级马力欧兄弟：惊奇

- **状态**：早期
- **重编译项目**：[SuperWonders v1.1.2](https://github.com/vfjoo888/SuperWonders) · [Windows 包 149 MB](https://github.com/vfjoo888/SuperWonders/releases/download/v1.1.2/SuperWonders-v1.1.2-Windows-x64.zip)
- **要求版本**：1.0.0
- **游戏本体**：[nxbrew（Base NSP 3.5 GB；页面有 Update 1.2.1，不要装）](https://nxbrew.net/super-mario-bros-wonder-switch-nsp-update-eshop/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：项目只认 1.0.0，先用 Base Game，不要应用 1.2.1 更新。

<a id="g08"></a>
## 08. 任天堂明星大乱斗：特别版

- **状态**：可玩
- **重编译项目**：[OpenSmash Ultimate v0.5.8](https://github.com/OpenSmash-Ultimate/OpenSmash-Ultimate) · [Windows 包 85 MB](https://github.com/OpenSmash-Ultimate/OpenSmash-Ultimate/releases/download/v0.5.8/OpenSmash-v0.5.8-Windows-x64.zip)
- **要求版本**：13.0.5 + DLC
- **游戏本体**：[nxbrew（Base NSP 13.6 GB；Update 13.0.4 / 13.0.5；99 DLC）](https://nxbrew.net/super-smash-bros-ultimate-switch-nsp-update-dlc-eshop/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：README 当前写的是 13.0.5；页面里 13.0.4 和 13.0.5 都有，选 13.0.5。DLC  fighters/stages 在同页。

<a id="g09"></a>
## 09. 密特罗德：生存恐惧

- **状态**：早期
- **重编译项目**：[Metroid-Dread-Recomp v0.6.1](https://github.com/yozander2009-stack/Metroid-Dread-Recomp) · [Windows 包 152 MB](https://github.com/yozander2009-stack/Metroid-Dread-Recomp/releases/download/v0.6.1/MetroidDread-PC-v0.6.1-Windows-x64.zip)
- **要求版本**：2.1.0
- **游戏本体**：[nxbrew（Base NSP 4.13 GB；Update 2.1.0）](https://nxbrew.net/metroid-dread-switch-nsp-update-eshop/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：需要自己的 Metroid Dread 2.1.0 dump；先装 2.1.0 更新。

<a id="g10"></a>
## 10. 密特罗德 Prime 4：超越

- **状态**：可玩
- **重编译项目**：[mp4-recomp v2026.11.23](https://github.com/linuxopt/mp4-recomp) · [Windows 包 79 MB](https://github.com/linuxopt/mp4-recomp/releases/download/v2026.11.23/MetroidPrime4Recomp-PC-v2026.11.23.0256.zip)
- **要求版本**：1.1.0（update main build `8275FBE1EC5191C279F3A943AD8524F4BAB087A3`）
- **游戏本体**：[nxbrew（Base XCI 25.4 GB；Update 1.1.0）](https://nxbrew.net/metroid-prime-4-beyond-switch-xci-update/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：setup 会校验 update 的 build ID；只有卡带本体（build `E860CBED…`）会被拒绝，必须加 1.1.0 更新。

<a id="g11"></a>
## 11. 马力欧赛车：世界

- **状态**：早期
- **重编译项目**：[mkw-recomp v0.1.25](https://github.com/adriadam10/mkw-recomp) · [Windows 包 229 MB](https://github.com/adriadam10/mkw-recomp/releases/download/v0.1.25/mkw-recomp-0.1.25-windows-x64.zip)
- **要求版本**：1.0.0
- **游戏本体**：[nxbrew（Switch 2 ROM 21.5 GB，页面标 PC Build / 含模拟器）](https://nxbrew.net/mario-kart-world-switch-2-pc-port/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：下页面里的 **Game ROM** 部分，不要用附带模拟器。另一个项目 MKW-THWOMP 要 1.8.0，见附录。

<a id="g12"></a>
## 12. 咚奇刚：蕉力全开

- **状态**：早期
- **重编译项目**：[DKB Recomp v0.6.0](https://github.com/Lucas-blip-png/dkb-pc-recomp) · [Windows 包 133 MB](https://github.com/Lucas-blip-png/dkb-pc-recomp/releases/download/v0.6.0/DKB-Setup-0.6.0%2B3dacca73-windows.zip)
- **要求版本**：1.0.0，或 update 3.2.0
- **游戏本体**：[nxbrew（Switch 2 Game ROM 18.0 GB）](https://nxbrew.net/donkey-kong-bananza-pc-emulation/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：`.nup`、`.nx` 或文件夹都行；只下 Game ROM，不要下页面附带的模拟器。

<a id="g13"></a>
## 13. 宝可梦：朱 / 紫

- **状态**：可玩
- **重编译项目**：[KarPur v0.4.6.10](https://github.com/Grunttanamo/KarPur) · [Windows Launcher 85 MB](https://github.com/Grunttanamo/KarPur/releases/download/v0.4.6.10/KarPur-Launcher.exe)
- **要求版本**：4.0.0
- **游戏本体**：[nxbrew 朱（Base 6.3 GB；Update 4.0.0；DLC）](https://nxbrew.net/pokemon-scarlet-switch-nsp-update-dlc-eshop/) · [nxbrew 紫（同版本）](https://nxbrew.net/pokemon-violet-switch-nsp-update-dlc-eshop/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：朱/紫二选一；两个页面都有 Update 4.0.0 和 DLC。

<a id="g14"></a>
## 14. 宝可梦 Pokopia

- **状态**：可玩
- **重编译项目**：[Recompia v0.24.1](https://github.com/Dittobyte/Recompia) · [Windows 包 200 MB](https://github.com/Dittobyte/Recompia/releases/download/v0.24.1/Recompia-0.24.1-windows-x64.zip)
- **要求版本**：2.0.1a
- **游戏本体**：[nxbrew（Switch 2 Game ROM 6.18 GB）](https://nxbrew.net/pokemon-pokopia-switch-2-pc-emulation/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：页面标 PC Emulation，取 **Game ROM** 部分；版本要 2.0.1a，下载后核对文件名/版本。

<a id="g15"></a>
## 15. 宝可梦：Let’s Go（皮卡丘 / 伊布）

- **状态**：早期
- **重编译项目**：[letsgo-recomp v0.7.8](https://github.com/raulzrrs/letsgo-recomp) · [Windows 包 92 MB](https://github.com/raulzrrs/letsgo-recomp/releases/download/v0.7.8/LetsGoRecomp-0.7.8-windows.zip)
- **要求版本**：1.0.0
- **游戏本体**：[nxbrew 伊布（Base 4.16 GB；Update 1.0.2）](https://nxbrew.net/pokemon-lets-go-eevee-switch-nsp-update-eshop/) · [nxbrew 皮卡丘](https://nxbrew.net/pokemon-lets-go-pikachu-switch-nsp-update-eshop/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：项目两个版本都测过；要求 1.0.0，所以先只用 Base Game，不要装页面里的 1.0.2 更新。

<a id="g16"></a>
## 16. 宝可梦：剑 / 盾

- **状态**：早期
- **重编译项目**：[swsh-recomp v0.3.3](https://github.com/raulzrrs/swsh-recomp) · [Windows 包 120 MB](https://github.com/raulzrrs/swsh-recomp/releases/download/v0.3.3/SwShRecomp-0.3.3-windows.zip)
- **要求版本**：1.3.2 + Expansion Pass
- **游戏本体**：[nxbrew 剑（Base 9.76 GB；Update 1.3.2；DLC）](https://nxbrew.net/pokemon-sword-switch-nsp-update-dlc-eshop/) · [nxbrew 盾（同版本）](https://nxbrew.net/pokemon-shield-switch-nsp-update-dlc-eshop/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：剑/盾二选一；项目按 Expansion Pass 测试，DLC 在页面里一起下。

<a id="g17"></a>
## 17. 异度神剑 2

- **状态**：早期
- **重编译项目**：[xc2-recomp v0.1.15](https://github.com/AksharDP/xc2-recomp) · [Windows 包 191 MB](https://github.com/AksharDP/xc2-recomp/releases/download/v0.1.15/XC2-Setup-0.1.15-windows.zip)
- **要求版本**：3.0.1（日版 3.0.0）
- **游戏本体**：[nxbrew（Base 13.0 GB；Update 3.0.1；7 DLC）](https://nxbrew.net/xenoblade-chronicles-2-switch-nsp-update-dlc-eshop/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：README 写“最后一个更新 3.0.1；日版 3.0.0”；页面里 2.1.0 和 3.0.1 都有，选 3.0.1。

<a id="g18"></a>
## 18. 异度神剑 3

- **状态**：可玩
- **重编译项目**：[xc3-recomp v0.2.22](https://github.com/jmars125/xc3-recomp) · [Windows 包 179 MB](https://github.com/jmars125/xc3-recomp/releases/download/v0.2.22/XC3-Setup-0.2.22-windows.zip)
- **要求版本**：2.2.1 + 4 个 DLC
- **游戏本体**：[nxbrew（Base 13.7 GB；Update 2.2.1；DLC）](https://nxbrew.net/xenoblade-chronicles-3-switch-nsp-update-dlc-eshop/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：项目支持全部 4 个 DLC；页面里 Base、2.2.1 更新和 DLC 分开。

<a id="g19"></a>
## 19. 异度神剑 X：决定版

- **状态**：早期
- **重编译项目**：[xcx-recomp v0.1.23](https://github.com/jmars125/xcx-recomp) · [Windows 包 147 MB](https://github.com/jmars125/xcx-recomp/releases/download/v0.1.23/XCX-Setup-0.1.23-windows.zip)
- **要求版本**：2.0.0
- **游戏本体**：[nxbrew（Base XCI 13.8 GB；Update 2.0.0）](https://nxbrew.net/xenoblade-chronicles-x-definitive-edition-switch-xci-update/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：XCI 本体 + 2.0.0 更新；项目要的是 Switch 1 决定版，不是 Switch 2 版 NUP。

<a id="g20"></a>
## 20. 猎天使魔女 2

- **状态**：可玩（Beta）
- **重编译项目**：[B2recomp v0.3.3](https://github.com/K0NL/B2recomp) · [Windows 包 105 MB](https://github.com/K0NL/B2recomp/releases/download/v0.3.3/B2recomp-builder-26c45d7.zip)
- **要求版本**：1.2
- **游戏本体**：[nxbrew（Base NSP 12.4 GB；Update v1.2）](https://nxbrew.net/bayonetta-2-switch-nsp-update-eshop/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：Builder 在本地从自己的 dump 构建，下载包里没有游戏文件。

<a id="g21"></a>
## 21. 超级卡比猎人

- **状态**：早期
- **重编译项目**：[KirbyRecomp v0.3.0-alpha](https://github.com/xtamqispeak/KirbyRecomp) · [Windows Setup 14 MB](https://github.com/xtamqispeak/KirbyRecomp/releases/download/v0.3.0-alpha/KirbyRecompSetup-v0.3.0-alpha.exe)
- **要求版本**：title `01003FB00C5A8000`，测试 main build `c9649e053bd7be2751ef0b00e7c03f5d59695b94`；本体 XCI 为 v1.0.1
- **游戏本体**：[IA 直链 zip（1.17 GB）](https://archive.org/download/01003-fb-00-c-5-a-8000/%5B01003FB00C5A8000%5D.zip) · [IA 页面](https://archive.org/details/01003-fb-00-c-5-a-8000)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：zip 里是 `[01003FB00C5A8000]+[v1.0.1].xci`。Setup 只吃 `exefs` + `romfs`，XCI 要先解包。

---

<a id="g22"></a>
## 22. 马力欧赛车 8 豪华版

- **状态**：暂无重编译（截至 2026-12-10）
- **重编译项目**：暂无
- **游戏本体**：[switch-roms 页面（Base NSP；Update 3.0.4）](https://rom.switch-roms.com/mario-kart-8-deluxe-rom-nintendo-switch-nsp/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：页面里的 “Required Firmware 15.0.1” 是系统固件要求，不是游戏版本；下 Base Game 即可。

<a id="g23"></a>
## 23. 集合啦！动物森友会

- **状态**：暂无重编译（截至 2026-12-10）
- **重编译项目**：暂无
- **游戏本体**：[nxbrew（Base 6.23 GB；Update 3.0.1；3 DLC）](https://nxbrew.net/animal-crossing-new-horizons-switch-nsp-update-dlc-eshop/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：先备本体 + keys；页面里更新和 DLC 可选。

<a id="g24"></a>
## 24. 斯普拉遁 3

- **状态**：暂无重编译（截至 2026-12-10）
- **重编译项目**：暂无
- **游戏本体**：[nxbrew（Base XCI 4.4 GB；Update 11.2.0；4 DLC）](https://nxbrew.net/splatoon-3-switch-xci-update-dlcs/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：先备本体 + keys；XCI 是卡带版。

<a id="g25"></a>
## 25. 星之卡比：探索发现

- **状态**：暂无重编译（截至 2026-12-10）
- **重编译项目**：暂无
- **游戏本体**：[nxbrew（Base NSP 5.7 GB）](https://nxbrew.net/kirby-and-the-forgotten-land-switch-nsp-eshop/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：先备本体 + keys；页面是 Base Game，无更新分栏。

<a id="g26"></a>
## 26. 宝可梦传说：阿尔宙斯

- **状态**：暂无重编译（截至 2026-12-10）
- **重编译项目**：暂无
- **游戏本体**：[nxbrew（Base 6.0 GB；Update 1.1.1）](https://nxbrew.net/pokemon-legends-arceus-switch-nsp-update-eshop/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：先备本体 + keys；更新可选。

<a id="g27"></a>
## 27. 皮克敏 4

- **状态**：暂无重编译（截至 2026-12-10）
- **重编译项目**：暂无
- **游戏本体**：[nxbrew（Base 10.4 GB；Update 1.1.1）](https://nxbrew.net/pikmin-4-switch-nsp-update-eshop/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：先备本体 + keys；更新可选。

<a id="g28"></a>
## 28. 火焰纹章：结合

- **状态**：暂无重编译（截至 2026-12-10）
- **重编译项目**：暂无
- **游戏本体**：[nxbrew（Base 12.6 GB；Update 2.0.0；DLC）](https://nxbrew.net/fire-emblem-engage-switch-nsp-update-dlc-eshop/)
- **prod.keys**：[prod.keys 23.0.1](https://archive.org/download/NintendoSwitchGame_TotK/Keys%2023.0.1/prod.keys)（所有项目共用）
- **备注**：先备本体 + keys；DLC 在页面里单独列。

---

## 附：同一游戏的其他重编译项目

| 项目 | 游戏 | 要求版本 | 说明 |
|---|---|---|---|
| [ultratears](https://github.com/kuraeow/ultratears) | 王国之泪 | 1.4.3 | 本地构建的 Windows/Linux 原生版 |
| [Weeping of the Empire](https://github.com/daniel-madrid-07/weeping-of-the-empire) | 王国之泪 | 1.0.0（1.4.3 beta） | Windows + Vulkan，最高 240fps |
| [MKW-THWOMP](https://github.com/STS78721/MKW-THWOMP) | 马力欧赛车：世界 | 1.8.0 | 早期，菜单/比赛加载 |
| [metroid-prime-4-recomp](https://github.com/jaigner-hub/metroid-prime-4-recomp) | 密特罗德 Prime 4 | 1.1.0 | 另一个可玩项目 |
| [echora](https://github.com/Mars7x/echora) | 时之笛 Switch 2 | 1.1.1 | 早期 |
| [oot-pc-recomp](https://github.com/Chiuauaa/oot-pc-recomp) | 时之笛 Switch 2 | — | 早期，尚不可玩 |
| [totk-recomp](https://github.com/Muhammad1259-sigma/totk-recomp) | 王国之泪 | 1.0.0 | 只做 Linux / Steam Deck |

完整项目列表（60 个，按设备分类）：

- [Awesome Switch Recomp](https://github.com/AIshihzong/awesome-switch-recomp)

## 最后

- 项目 release 更新很快，优先点各项目的 **Releases / latest**；本文的版本号是 2026-12-10 核对结果。
- 站点页面里的 “Update” 不一定都要装，按每章的“要求版本”选；只有 `prod.keys` 是所有游戏通用的。
- `nxbrew.net`、`switch-roms.com`、Internet Archive 都是第三方镜像；链接失效时，用页面里的 DataNodes / 1Fichier / MultiUp 多个镜像，或按标题搜索。
- 有能力的还是建议自己从 Switch dump 本体、更新和 keys；镜像站只是省事。
