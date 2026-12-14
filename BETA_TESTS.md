# K-PULSE 兼容性测试清单（测试版专用）

> 本文件属于测试版资产，不会被根目录 `index.html` 覆盖。`health/beta_patch.py` 每次生成
> `beta-dist/index.html` 时会把这里的条目注入页面右下角的「BETA 兼容性测试」折叠面板，
> 因此新增/删除测试项只需改本文件，再跑一次 `python3 health/beta_patch.py`。

- 390px：手机视口无横向溢出，卡片单列
- 1440px：桌面三栏不重叠，首屏信息完整
- 主题：深色 / 浅色切换后玻璃质感、文字对比度正常
- 导航：LOGO 与四枚 pill 无白缝、无错位
- 更新日志：首屏模态可点「知道了」关闭，不再复现
- 资料库：切到 tab 后成员库加载完整（202 人），无空列表
- 成员页：`__openMember` 打开无 undefined / NaN / [object
- 图表：折线图内嵌数值标签，tooltip 不裁顶、端值不出界
- 单团聚焦：聚焦切换后图表重绘正常
- 榜单跳转：melon / genie / bugs / flo / vibe / spotify / apple / youtube / circle 链接可直达
- 上报通道：右下角「问题上报」可提交，ntfy 通道返回 200
- 日报：`daily/<日期>.html` 可直接打开，不依赖首页脚本
