# WeChat-Agent-Publisher

一个用于自动生成微信公众号文章的AI Agent。

## 新增：北京明清壁画互动游戏地图（原型）

已新增 `mural_game_map.html`，实现了一个可直接本地打开的互动页面：

- 北京各区壁画点位可视化分布（点击区县查看名录）；
- “壁画寻宝”小游戏（根据线索找区县）；
- “知识问答”小游戏（壁画点位所属行政区）；
- 可展示已接入公开来源的壁画/寺庙图像（其余点位会提示待补充）。

### 使用方式

```bash
python3 -m http.server 8000
```

然后访问：`http://localhost:8000/mural_game_map.html`
