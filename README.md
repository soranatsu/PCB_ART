# PCB_ART · 把一幅画做成双面 PCB

`pcb-art-enig` 是一套 Codex skill 和可独立运行的 Python 工具。给它正反面母稿、成品尺寸和材料分区，它会生成可在 KiCad 打开的 PCB、六张艺术分层图和复核报告。通过原生 DRC 后，可导出纯艺术板的 Gerber 包。想让卡片可被手机读取，还可以将艺术层与已有的无源 NFC 电路合并。

![深海来信与与你共鸣，鲸鱼娘通行证 v22 双面装配示意](assets/deepseek-pass-v22.png)

**读这张板。** 正面的信封封蜡和背面的书封纹样用沉金提亮，两面标题也会随光线反射。发束用同色阻焊下的铜面明暗分出方向，眼白、围裙与鲸腹由白丝印画出。两面共有一个 18 × 3 mm 的穿绳槽。上图展示既有 v22 的装配外观，背面左下是 NFC 电路位置。下面的公开示例可重建这张 50 × 100 mm、R3 圆角卡的艺术层。[示例输入与来源](examples/deepseek_pass/README.md)

## 一处书封，三张制造图

![背面书封同一局部的材料预览、底铜、阻焊开窗和白丝印](assets/deepseek-book-layers.png)

四格取自同一次构建、同一坐标。后三格的白色均表示该制造层有图形。读书封的金线时，要把铜层和阻焊开窗叠起来看。白袖口则可以直接在丝印层找到。

| 画面想要的效果 | 在板上怎样实现 |
| --- | --- |
| 深蓝底 | 基材上覆盖蓝色阻焊 |
| 较浅的蓝色 | 铜箔上覆盖同一种阻焊，利用底材差异表现层次 |
| 白色线条或实面 | 印白色丝印，给焊盘与露金开窗留出间距 |
| 反光的金色 | 保留底铜、为阻焊开窗，并在制造订单选择沉金（ENIG） |

两种蓝的实际反差随油墨、铜面和光照变化。构建同时给出低色差预览，便于检查眉眼、轮廓或远景在两种蓝色反差较弱时是否仍可辨认。

## 五个影响成板效果的设计决定

| 设计时的问题 | skill 提供的做法与检查 |
| --- | --- |
| 发梢、手指和小字能保住吗？ | 在实际毫米画布上分色。用保护掩膜保留笔画和字腔，用局部覆盖修正材料归属。去噪只处理指定区域内满足面积条件的完整孤岛。精修差分可定位每一处改动。 |
| 哪块金太满，哪块背景太空？ | 在最终可见材料上寻找能容纳指定直径圆的连续纯色区，默认金色 5 mm、其他材料 12 mm。位置图和毫米坐标供复核。窄金边可以很长。对有意留白登记区域、材料和理由，设置 `composition.mode` 为 `block` 可阻止未处理区域进入导出和 NFC 合并。 |
| 槽能否穿绳，背面会不会反字？ | 以闭合的内板框表达贯穿铣槽，两面按孔壁避让。输入和预览保持各面的正常阅读方向，写入 PCB 时统一转换背面坐标。 |
| 白色标识可以放在线圈上吗？ | 为天线、引线和焊盘预留同一物理区域，两面同时避让装饰铜和开窗。可保留白丝印，并在合并时检查与功能焊盘的重叠。 |
| 文件里真有预览所示的图形吗？ | 回读生成的 PCB，将正反面的铜、阻焊开窗和丝印逐层与目标栅格比较。制造差分显示工艺裕量、槽孔和避让改变了哪些像素。 |

这些检查能指出窄线或大片纯色的位置。额前哪一块应该露肤、字腔是否好读、背景是否有层次，仍须看母稿与实际尺寸预览。[配置与输出字段](references/pipeline.md) · [局部精修](references/refinement.md)

## 用自己的电脑跑一次

下载仓库或解压便携包，进入含有 `SKILL.md` 的目录。以下命令在 Python 3.10+ 环境中运行。每次构建选用新的输出目录。

```sh
python -m pip install -r requirements.txt
python scripts/pcb_art.py build examples/deepseek_pass/project.json --out build/whale-pass
```

先打开 `build/whale-pass/B_preview.png` 看背面，再对照 `B_low_contrast.png`、`B_manufacturing_diff.png` 和 `B_composition_review.png`。在 KiCad 中打开同目录的 `artwork.kicad_pcb`，逐层切换查看。该例保留原稿的 1200 × 2400 像素，24 px/mm 对应约 0.042 mm 采样间距，板厂的加工能力需单独确认。

换图时复制示例配置，每面用 `image` 指向不透明 RGB 母稿，或用 `labels` 指向单通道 PNG。标签数值依次为 0 深色、1 覆铜浅色、2 白、3 金。按最终毫米尺寸准备图像，脚本会检查尺寸。需要保护五官或文字时，再配置掩膜和局部清理范围。[项目配置](examples/deepseek_pass/project.json)

安装 KiCad 后，把下面的路径替换为本机的 `kicad-cli`。脚本核对构建哈希、运行 DRC，再把两面铜、开窗、丝印及板框共七层打入 `Gerber.zip`。

```sh
python scripts/pcb_art.py gerber build/whale-pass --kicad-cli "/path/to/kicad-cli" --out build/whale-gerber
```

**含 NFC 过孔的板要从合并后的完整电路工程重新导出 Gerber 和钻孔文件。** 在独立查看器或厂家预览中核对板框、孔槽、焊盘开窗和背面文字，再确认生产稿。公开人物样例已有六层回读逐像素一致、KiCad 10.0.5 原生 DRC 通过的记录。[示例验证](examples/deepseek_pass/validation.json) · [制造核查](references/fabrication.md)

## 给卡片加入无源 NFC

只需手机读取网址或简短文字时，可采用 **NTAG213 双端子器件和 PCB 线圈**。线圈两端分别连接 LA、LB，读写器的射频场给标签供电。NTAG213 属于 NFC Forum Type 2，用户区为 144 字节，NDEF 记录会占用其中一部分。对于薄卡，先按采购实物的尺寸、焊盘和连接工艺建封装。NXP 有双端子的 MOA8 型号，市售薄转接片的尺寸和焊接方法取决于具体商品。[NXP 产品资料](https://www.nxp.com/products/NTAG213_215_216) · [双端子封装图](https://docs.nxp.com/bundle/NTAG213_215_216/page/topics/pinning.html)

需要通过 I²C 更新标签内容时，可选 **ST25DV04KC** 动态标签。既有鲸鱼娘工程采用其 SO8N 封装。NTAG213 典型输入电容为 50 pF，ST25DV04KC 典型调谐电容为 28.5 pF。换芯片时要重新核算线圈和并联电容，随后在实际装配状态下写入并回读一条 NDEF 记录。[ST 产品资料](https://www.st.com/en/nfc/st25dv04kc.html) · [选型、合并与调谐](references/nfc.md)

- `merge_nfc.py` 将艺术层加到已有的同板框 KiCad 电路上，检查功能铜留空、焊盘和走线。自选器件须提供对应的原生电路与封装。
- `nfc_analyze.py baseline` 依据闭合线圈几何，在板级寄生电容取零、无外部装饰铜的条件下估算电感和调谐起点。`retune` 可用已测峰位估算下一档并联电容。实际读距和成功率需在目标手机与卡套上测量。[线圈输入示例](examples/compact_10turn.json)

## 在 Codex 中使用

把 [便携包](PCB_ART.zip) 中的 `pcb-art-enig/` 放入 `~/.codex/skills/`，按上节安装 Python 依赖。可从这条指令开始：

> 使用 $pcb-art-enig 将两张母稿做成 50 × 100 mm 双面通行证。保留表情和小字字腔，标题用沉金。顶部开穿绳槽，背面左下给无源 NFC 留位置。先给双面材料预览和大片纯色审查图，确认后导出 KiCad 与 Gerber。

[技能入口](SKILL.md) · [材料与构图](references/design.md) · [更新记录](CHANGELOG.md) · [自动化检查](https://github.com/soranatsu/PCB_ART/actions)

代码、技能说明和配套文字采用 [MIT 许可证](LICENSE)。案例角色、原图和展示图片的权利归各自权利人。
