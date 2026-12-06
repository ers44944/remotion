# 添加第一部作品

1. 在本目录新建 `<作品名>/`，放入 `video.md`、`video.tsx`、`video.srt`。可选回听音轨及制作规则见[根目录规范](../AGENTS.md)。
2. 在 `studio/Root.tsx` 导入 `video.tsx` 导出的组件，让 `Root` 返回对应的 `<Composition>`，设置唯一的 `id`、宽高、帧率和总帧数。空仓库的 `Root` 返回 `null`，不需要占位作品。
3. 按[日常命令](../README.md)预览，再导出到根目录 `exports/<作品名>/`。日后移除作品时，同时移除 `studio/Root.tsx` 中对应的导入和登记。
