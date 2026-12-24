# 字母弹弓 · Letter Slingshot

一个给小朋友练习英文字母的弹弓小游戏：按住小鸟往后拉，松手打中目标字母。
游戏完全在浏览器本地运行，不需要后端；排行榜保存在当前设备的浏览器里。

## 在线访问

发布到 GitHub Pages 后，地址通常是：

`https://fucklifetoo.github.io/letter-slingshot/`

## 本地打开

直接双击 `index.html`，或在目录中运行：

```bash
python3 -m http.server 8000
```

然后打开 <http://localhost:8000/>。

## 玩法与规则

- 每局 10 个字母，打中正确字母 **+100 分**。
- 打错气球或打空 **不加分**。
- 10 个字母完成后，按完成用时获得时间奖励：最高 1000 分，每多用 1 秒少 5 分，最低 0 分。
- 排行榜显示前 10 次成绩记录，分数相同则用时短者靠前。
- 字母支持大写、小写和混合；气球支持 2/3/4 个；目标提示支持“看字母”和“只听声音”。
- 声音支持内置“甜美女生”“清晰女生”“英式女生”录音和系统语音切换。

## 文件

- `index.html`：完整游戏（单文件 HTML/CSS/JS，离线可运行）
- `.nojekyll`：让 GitHub Pages 按静态文件原样发布
- `preview-*.jpg`：界面截图

## 发布到 GitHub Pages

仓库开启 Pages 即可，不需要构建步骤：

1. 打开仓库 **Settings → Pages**
2. **Source** 选择 `Deploy from a branch`
3. **Branch** 选择 `main`，目录选择 `/ (root)`
4. 保存后等待 GitHub 生成地址
