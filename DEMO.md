# 客户定制展示版 · Customer Showcase

本分支基于原作者的粉樱星光圣诞树，保留 WebGL2 粒子核心、蝴蝶开场、星海、照片灯箱与手势。MIT 许可及原作者版权声明见 LICENSE。

## 使用
- 开场或演出控制栏均可点击「定制说明」，关闭后继续体验。
- 内置 pic1–pic8 白底黑字图片，运行时生成高清及缩略图；首次成功添加真实照片时移除全部示例图。
- 散开星尘可将照片排列为爱心。进入星海可看到特别留言。
- 内置 25 秒原创冬日钢琴音乐（由 Sound 生成），点击开启礼物后循环，可通过选择音乐替换。分享前应确认有权使用所选音频和照片。
- 保存分享版导出包含照片和音乐的独立 HTML。摄像头手势仍需支持 WebGL2、HTTPS 或 localhost 和模型加载网络。

## 定制
在 index.html 中搜索 GIFT_CONFIG（不要修改原渲染着色器），可修改：
- title / subtitle / recipient / date / startButton
- wishTitle / wishDate / wishes (三组中英文字) / signature
- seaEnglish / seaChinese
- placeholderCount、demoMode（false 时隐藏说明及默认占位图）
- musicName / musicData（可清空或替换成有权使用的音频 data URI）
配色和手势逻辑仍在原版渲染代码中；变更配色需要单独测试，并非在配置中即时切换。客户照片可以使用原版添加照片功能，再导出独立 HTML。

## 预览
- GitHub 分支 demo/customer-showcase 可查看或下载 index.html，用现代浏览器打开，或在 checkout 后使用 npm start 本地预览。
- 若要在线部署，需在仓库 Pages 设置中选择该分支或从该分支手动运行原有 Pages 工作流（会更新该仓库的公开 Pages 站点）；本次没有改变部署设置、没有合并 main。
- 手机建议横屏。摄像头需授权。公开仓库/Pages 不应放入客户私密照片或音乐。

## 测试范围
已进行 JS 语法检查、配置及内置 MP3 数据完整性验证、原版渲染/手势/动画逻辑源码等同性检查；本地 Chromium 不可用，尚待实际浏览器端的视觉、音频播放、手势及移动端验收。
