# 安卓手机玩 Galgame、黄油用什么模拟器：先看文件夹里有什么

看游戏文件夹里的文件就知道用哪个：有 `.xp3` 的是吉里吉里，用 Tyranor Next 或 Kirikiroid2；有 `www` 文件夹和 `rpg_core.js`、`rmmz_core.js` 的是 RPG Maker，用 JoiPlay；只有 `.exe` 的用 Winlator。嫌麻烦就找打成 APK 的直装版，黄油库（huangyouku.com）有 329 款，装完点开就玩，一个模拟器都不用。

## 哪种文件用哪个安卓模拟器

| 文件夹里有 | 用什么做的 | 安卓上用什么跑 | 要注意的 |
|---|---|---|---|
| `data.xp3` 这类 `.xp3` | 吉里吉里（KRKR） | Tyranor Next，或者 Kirikiroid2 | Kirikiroid2 最后一版是 2018 年的，新一点的游戏先试 Tyranor Next（要安卓 8 以上、64 位的手机） |
| `index.html` 和 `tyrano` 文件夹 | TyranoBuilder | Tyranor Next 或 JoiPlay | |
| `www` 文件夹、`rpg_core.js` 或 `rmmz_core.js` | RPG Maker MV / MZ | JoiPlay 主程序就够，Tyranor Next 也行 | 汉化版要把整个文件夹拷进去，别只拷一个文件 |
| `.rgssad`、`.rgss2a`、`.rgss3a` | RPG Maker XP / VX / VX Ace | JoiPlay 加它的 RPG Maker Plugin | 提示缺 RTP 的，是游戏没带公共素材包 |
| `renpy` 文件夹、`.rpa` | Ren'Py | JoiPlay 加它的 Ren'Py Plugin | 插件版本要跟游戏的引擎版本对上 |
| `nscript.dat`、`.nsa` | ONScripter | Tyranor Next | |
| 只有 `.exe` 和一堆 `.dll` | Unity 或别的 Windows 游戏 | Winlator | 吃手机性能，3D 的不一定跑得动 |

## 模拟器打开是乱码、黑屏、没声音

- 乱码：文件夹和路径改成英文或数字，再看游戏有没有自带中文字体。
- 黑屏：照上面那张表再对一遍用对了没有；RPG Maker XP / VX 的看看插件装没装。
- 找不到游戏：Android 11 以后要给模拟器「所有文件访问」权限，或者在它的文件选择器里选中游戏文件夹。

## 不想装模拟器：直装 APK

点游戏名进下载页，按钮在第一屏，直接下，不用注册，不走百度网盘，没有解压密码。吉里吉里的 95 款、RPG Maker 的 89 款、Ren'Py 的 72 款都打好了，最多人下的：

[亚洲之子](https://huangyouku.com/g/son-of-asia)（419 MB）、[绯月仙行录](https://huangyouku.com/g/feiyuexianxinglu)（2.07 GB）、[永恒世界](https://huangyouku.com/g/eternumplay)（2.82 GB）、[社群审查DX](https://huangyouku.com/g/thecensordx)（1.45 GB）、[护身术道场](https://huangyouku.com/g/hushenshudaochang)（942 MB）、[我的幸福人生](https://huangyouku.com/g/myhappylife)（992 MB）、[棘罪修女 ThornSin](https://huangyouku.com/g/jizuixiunv)（1.3 GB）、[僵尸生活](https://huangyouku.com/g/zombiesretreat)（1.89 GB）、[极品采花郎](https://huangyouku.com/g/romanticescapades)（566 MB）、[异族崛起](https://huangyouku.com/g/jikage-rising)（1.67 GB）、[NTR狂热](https://huangyouku.com/g/ntraholic)（1.16 GB）、[卡琳的监狱](https://huangyouku.com/g/karrynsprison)（2.27 GB）、[哥布林巢穴 统一版](https://huangyouku.com/g/gebulinchaoxue)（3.61 GB）、[爱欲之都 City Lights Love Bites](https://huangyouku.com/g/aiyuzhidu)（2.24 GB）、[创世秩序](https://huangyouku.com/g/the-genesis-order)（2.77 GB）、[疯狂岛 Mad Island](https://huangyouku.com/g/madisland)（566 MB）、[我的大学生活](https://huangyouku.com/g/being-a-dik)（3.93 GB）、[沙漠追猎者](https://huangyouku.com/g/desertstalker)（2.45 GB）、[哥特少女勇闯恶魔城2](https://huangyouku.com/g/sinisistar)（566 MB）、[后宫酒店](https://huangyouku.com/g/harem-hotel)（1.87 GB）。

分开看：[Galgame 中文版下载](galgame-android.md) · [RPG Maker 汉化安卓版](rpgmaker-android.md) · [Ren'Py 汉化安卓版](renpy-android.md) · [苹果手机网页在线玩](iphone-online.md)

大小后面带 \* 的，第一次打开还要再下数据或解压，要多少写在下载页上。

仅限成年人。整份名单在[这里](../README.md)，按手机剩余空间挑在[黄油库](https://huangyouku.com/)。
