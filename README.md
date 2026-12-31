# NekoMoteAssets-Yui

用 [N.E.K.O.](https://github.com/Project-N-E-K-O/N.E.K.O) 随附的 Yui 做一次 [NekoMote](https://github.com/Chocola-X/NekoMote) 技术演示。这个示例展示了如何把 Live2D 模型和动作离线转换成动态壁纸，把三套服装放在同一个角色下，再为没有触摸定义的模型添加随待机动作移动的点击区域。

<img width="1920" height="1080" alt="Yui-showcase" src="https://github.com/user-attachments/assets/9c99becc-1b1c-4095-94b9-5cda15934142" />


**Yui、服装和原始动作来自上游项目。** 本示例自行选择触摸网格、编排动作和配置换装。拖动图标取自上游的 [yui-lean.png](https://github.com/Project-N-E-K-O/N.E.K.O/blob/f269b864c2961f967299bafc4aeb87e626484363/static/assets/ui/yui-lean.png)。静态背景「海风书房」为本次演示使用 AI 生成。示例不包含 N.E.K.O. 的对话、配音或其他桌宠服务。

> 本项目是独立的转换实验。上游项目的署名及许可见 [NOTICE](https://github.com/Project-N-E-K-O/N.E.K.O/blob/f269b864c2961f967299bafc4aeb87e626484363/NOTICE) 和 [LICENSE](https://github.com/Project-N-E-K-O/N.E.K.O/blob/f269b864c2961f967299bafc4aeb87e626484363/LICENSE)。

## 直接体验

已有本仓库的 `assets/` 时，只需支持 v2 会话和反向遮罩的 NekoMote 播放器。播放时无需 Python、Cubism SDK 或 N.E.K.O.。从本仓库根目录运行以下命令，桌面壁纸插件则直接选择 `assets/`。

```bash
nekomote_player --assets ./assets --character Yui/yui-origin \
    --background-name seaside --fit --mute --no-save
```

| 数字键 | 服装 | `--character` | 上游压缩包 |
| --- | --- | --- | --- |
| 1 | 初始装 | `Yui/yui-origin` | `assets/yui-origin.tar.gz` |
| 2 | 针织开衫 | `Yui/yui-sister` | `assets/yui-sister.tar.gz` |
| 3 | 蕾丝洋装 | `Yui/yui-lolita` | `assets/yui-lolita.tar.gz` |

按 `Tab` 换装，滚轮缩放，长按拖动，`F` 恢复全身显示，`Esc` 退出。短按猫耳、脸、头顶、手或袖子、衣服、双马尾、腿、尾巴，每类随机播放两条候选反应中的一条，允许重复。一次反应约 6 秒，回到待机后再点。加上 `--show-touch-regions` 可显示命中范围。

## 从上游资源复现

下文在 Linux x86_64、Python 3.11 和 Bash 下操作。**从一个空工作目录开始，在同一个终端依次执行**。只需上游的三个压缩包就能重建交互模型。最后单独说明如何添加名称、图标和背景。

### 1. 固定版本并解包

固定 [N.E.K.O. 资源版本](https://github.com/Project-N-E-K-O/N.E.K.O/tree/f269b864c2961f967299bafc4aeb87e626484363/assets) 和 [NekoMote 转换器版本](https://github.com/Chocola-X/NekoMote/tree/d165e640f6845b8237d111fd79447edece7335f3/tools)，便于对照下文的网格编号和转换参数。无需安装或启动 N.E.K.O.。

```bash
git clone --filter=blob:none --no-checkout https://github.com/Project-N-E-K-O/N.E.K.O.git N.E.K.O
git -C N.E.K.O checkout f269b864c2961f967299bafc4aeb87e626484363 -- \
    assets/yui-{origin,sister,lolita}.tar.gz static/assets/ui/yui-lean.png
git clone https://github.com/Chocola-X/NekoMote.git NekoMote
git -C NekoMote checkout --detach d165e640f6845b8237d111fd79447edece7335f3

python3.11 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r NekoMote/tools/live2d_import/requirements.txt

mkdir -p source converted
for n in yui-origin yui-sister yui-lolita; do
    tar --no-same-owner -xzf "N.E.K.O/assets/$n.tar.gz" -C source
done
```

转换器通过 `live2d-py` 调用 Cubism Core，需要系统 OpenGL 运行库。请自行核对绑定和 SDK 的使用条件。播放器若未安装，可按 [NekoMote 构建说明](https://github.com/Chocola-X/NekoMote/blob/master/docs/live2d-import.md#准备环境) 编译，再把下文的 `nekomote_player` 换成 `NekoMote/build/dev/bin/nekomote_player`。

每套服装的入口是 `source/<型号>/<型号>.model3.json`。保留其引用的 `.moc3`、纹理目录和物理文件。想先看无交互的基础转换，可以单独执行下面这组命令。输出目录由转换器新建，重复试验时换一个新目录名。

```bash
d=source/yui-origin
python3 NekoMote/tools/import_live2d.py "$d/yui-origin.model3.json" preview \
    --motions "$d" --idle idle1
nekomote_player --model preview/model.nkm --session preview/session.nks.json --fit --mute --no-save
```

### 2. 找到要响应点击的网格

三套入口的 `HitAreas` 都为空。以猫耳为例，先用 Core 读取可绘制网格的 ID 和父部件，再用 `.cdi3.json` 把部件 ID 翻译成人能读懂的名字。以下可选命令列出初始装的网格、所属部件和初始姿态下的坐标范围。

```bash
PYTHONPATH=NekoMote/tools python3 - <<'PY'
import json
from pathlib import Path
from live2d_import import cubism

cubism.live2d.enableLog(False)
cubism.live2d.init()
moc = Path("source/yui-origin/yui-origin.moc3")
core = cubism.Core(moc)
parts = list(core.parts)
parents = core.array("DrawableParentPartIndices", cubism.Int)
info = json.loads(moc.with_suffix(".cdi3.json").read_text(encoding="utf-8-sig"))
names = {p["Id"]: p["Name"] for p in info["Parts"]}
for i, mesh in enumerate(core.names):
    part = parts[parents[i]] if parents[i] >= 0 else "-"
    xy = core.xy[i]
    if len(xy):
        print(mesh, names.get(part, part), xy.min(0).round(3), xy.max(0).round(3))
PY
```

初始装里，`ArtMesh169` 和 `ArtMesh167` 属于左耳，`ArtMesh172` 和 `ArtMesh170` 属于右耳。给四个网格同一个 `Name`，就能让左右耳共用一组反应。下面用两个网格说明对应关系，完整列表见下一步。

```json
{
  "HitAreas": [
    {"Name": "ears", "Id": "ArtMesh169"},
    {"Name": "ears", "Id": "ArtMesh172"}
  ]
}
```

另建交互配置文件，`reactions` 的键与上面的 `Name` 保持一致。初始装点击任意一只耳朵时，播放器会从惊讶和开心两个动作中选一个。

```json
{
  "idle": "idle1",
  "reactions": {
    "ears": [{"motion": "surprised1"}, {"motion": "happy2"}]
  }
}
```

- `Id` 必须是该服装真实存在且含三角形的网格 ID。不同区域重叠时优先检查先声明的网格，所以猫耳和脸排在范围较大的头发之前。
- `motion` 填文件名去掉 `.motion3.json` 的部分，区分大小写。针织开衫的惊讶动作叫 `surprise1`，另两套叫 `surprised1`。待机不能同时用作触摸反应。
- 只想改反应时，替换下面的 `choices`。想扩大范围时，先查对应服装的网格，再改 `areas`。网格编号只适用于这里指定的模型版本。

### 3. 生成三套服装的完整触摸配置

这段脚本只改解压后的工作副本，保留上游压缩包。它为每套服装写入 `HitAreas`，并在工作目录生成对应的交互 JSON。仅阅读上一步的两个片段即可，无需手工粘贴进模型。

```bash
cat > prepare.py <<'PY'
import json
from pathlib import Path

for name in ("yui-origin", "yui-sister", "yui-lolita"):
    folder = Path("source") / name
    entry = folder / f"{name}.model3.json"
    model = json.loads(entry.read_text(encoding="utf-8-sig"))
    cardigan = name == "yui-sister"
    lace = name == "yui-lolita"
    areas = {
        "ears": [169, 172, 167, 170],
        "face": [254],
        "head": [262, 157, 159],
        "hands": [309, 310, 312, 325, 326, 328, 594, 606],
        "outfit": [280, 655, 634],
        "hair": [365, 367, 371, 373],
        "legs": [340, 349],
        "tail": list(range(381, 388)),
    }
    if cardigan:
        areas["hands"] = [635, 626, 637, 640, 638, 628, 631, 629, 636, 627]
        areas["outfit"] = [662, 624, 625, 648]
        areas["legs"] = [672, 682]
    if lace:
        areas["hands"] = [309, 310, 312, 325, 326, 328, 308, 324, 307, 323, 303, 319]
        areas["outfit"] = [280, 295, 298, 299]
    model["HitAreas"] = [
        {"Name": zone, "Id": f"ArtMesh{i}"}
        for zone, ids in areas.items() for i in ids
    ]
    entry.write_text(json.dumps(model), encoding="utf-8")
    surprise = "surprise" if cardigan else "surprised"
    choices = {
        "ears": [surprise + "1", "happy2"],
        "face": ["shy1" if lace else "happy3", surprise + "2"],
        "head": ["happy1", "happy4"],
        "hands": ["happy5", "happy6"],
        "outfit": ["shy2" if lace else "neutral2", "happy7"],
        "hair": ["happy2", "neutral1"],
        "legs": ["neutral2", surprise + "1"],
        "tail": ["angry1", surprise + "3"],
    }
    rules = {"idle": "idle1", "reactions": {
        zone: [{"motion": m} for m in motions] for zone, motions in choices.items()
    }}
    Path(f"{name}.json").write_text(json.dumps(rules, indent=2), encoding="utf-8")
PY
python3 prepare.py
```

### 4. 转换并检查结果

每套服装选用了 32–37 个网格。为了把会话控制在转换器的 4 MiB 上限内，本示例对**触摸轨迹**采用更宽松的关键帧简化容差。下面只修改转换器的本地副本，将该处的容差从 `0.05` 调到 `5.0`。这会降低点击边界的采样精度，角色绘制网格仍用原精度。换模型时建议先用默认值。

```bash
cp -r NekoMote/tools/live2d_import ./live2d_import
cp NekoMote/tools/{import_live2d,model_container,asset_resources}.py .
sed -i 's/geometry\.simplify(xy\.reshape(len(xy), -1), \.05)/geometry.simplify(xy.reshape(len(xy), -1), 5.0)/' live2d_import/interactions.py
for n in yui-origin yui-sister yui-lolita; do
    python3 import_live2d.py "source/$n/$n.model3.json" "converted/$n" \
        --motions "source/$n" --interactions "$n.json"
done
```

`--motions` 只扫描当前服装目录，避免混入其他服装的同名动作。`--interactions` 让转换器只编译待机和绑定到触摸的动作。某些源动作标为 Version 0，工具会检查曲线并规范化计数。独立表情文件没有一并烘焙。各项提示可在输出的 `motions.json` 中查看。

```bash
d=converted/yui-lolita
nekomote_player --model "$d/model.nkm" --session "$d/session.nks.json" \
    --fit --mute --no-save --show-touch-regions
```

验收时可以按下面的顺序检查。

1. **待机衔接**。连续观察约 30 秒，尤其留意蕾丝洋装的发梢和裙摆。`idle1` 的首尾重叠 45 个采样间隔，按 30 Hz 计算为 1.5 秒。合成后每轮 810 tick，即 13.5 秒。
2. **命中范围**。查看猫耳、脸和头发重叠处，再检查袖口、手和尾巴。触摸网格跟随待机，不叠加实时视线偏移。换装后要重新检查。
3. **反应和恢复**。每套应有 8 类、16 条反应。若想单独检查某条，在上面的命令中用 `--reaction ears_1` 替换 `--show-touch-regions`。自动生成的标签和源动作对应关系见 `motions.json` 的 `reactions`。

**试着给初始装的猫耳换一个反应。** 在工作目录的 `yui-origin.json` 中，把 `reactions.ears` 的第二项从 `{"motion": "happy2"}` 改为 `{"motion": "happy4"}`。只改这一项，双马尾仍使用原来的 `happy2`。直接重新转换这一套，跳过 `prepare.py`，以免覆盖刚改好的配置。

```bash
d=source/yui-origin
python3 import_live2d.py "$d/yui-origin.model3.json" trial-origin \
    --motions "$d" --interactions yui-origin.json
nekomote_player --model trial-origin/model.nkm --session trial-origin/session.nks.json \
    --reaction ears_2 --fit --mute --no-save
```

去掉 `--reaction ears_2` 再点击猫耳，即可检查随机选择。若要改网格范围，则编辑 `prepare.py`，重新生成入口和规则后再转换。只改输出的 `motions.json` 不会改变播放行为。

### 5. 组装成可换装的资产库

下面的命令在工作目录新建 `demo/assets/`。三套服装都放在 `characters/Yui/`，用 `meta.json` 控制顺序。图集数量随服装不同，记得复制全部 `sheet*.png`。

```bash
a=demo/assets
mkdir -p "$a"/{icons,backgrounds,characters/Yui}
cp N.E.K.O/static/assets/ui/yui-lean.png "$a/icons/toggle.png"
order=0
for n in yui-origin yui-sister yui-lolita; do
    dst="$a/characters/Yui/$n"
    mkdir -p "$dst"
    cp "converted/$n"/{model.nkm,session.nks.json,sheet*.png} "$dst/"
    printf '{"order": %d}\n' "$order" > "$dst/meta.json"
    order=$((order + 1))
done
```

要得到与演示包相同的名称和背景，从本仓库复制[服装名称](assets/characters/characters.json)到 `demo/assets/characters/`，将[背景图片](assets/backgrounds/seaside.png)和[背景名称](assets/backgrounds/background.json)放进 `demo/assets/backgrounds/`。这些文件独立于模型转换。只验证模型时可以跳过背景，启动时省略 `--background-name seaside`。

```bash
nekomote_player --assets demo/assets --character Yui/yui-origin \
    --background-name seaside --fit --mute --no-save
```

更多用法见 NekoMote 的 [Live2D 导入指南](https://github.com/Chocola-X/NekoMote/blob/master/docs/live2d-import.md)和[交互壁纸配置](https://github.com/Chocola-X/NekoMote/blob/master/docs/live2d-wallpaper.md)。
