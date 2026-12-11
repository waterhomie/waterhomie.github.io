# Zaishui Lin / 个人索引

纯静态个人主页。可直接双击 `index.html` 离线查看；也可在本目录执行 `python -m http.server 8080 --bind 127.0.0.1`，访问 `http://127.0.0.1:8080/`。不需要安装依赖或构建。

- `data.js`：姓名、Now、原创像素图和时间轴。经历按已知年月显示，条形位置用月边界近似；`asOf` 是这次更新的截点。
- `sections.js`：About、Projects、Research 文案。`index.html` 是首屏、目录与其他页面骨架。
- `styles.css`：排版与深浅主题；`script.js`：路由、交互与演示。`fonts/` 是本站本地字体与各自 SIL Open Font License。
- 地球数字是模拟数据，不是访问记录；时区提示在浏览器本地计算。天气按钮演示像素天空，不是实时预报。无统计端点、远程字体或第三方自动请求。
- [打开个人网站](https://waterhomie.github.io/) · [GitHub 资料页](https://github.com/waterhomie)。网站从 `main` 分支根目录发布，账号资料页由 `waterhomie/waterhomie` 独立维护。

## Credits

Design and interaction code based on [Xinrui Zhou’s personal index](https://github.com/xinrui-z/xinrui-z.github.io), revision `2459e6ee06d9521082e95eda1ecd02227629cbe6`. Template copyright and permission notice are retained in [LICENSE](LICENSE). Upstream personal text, portrait, and walker are not reused. The globe land mask is derived from Natural Earth (public domain). Personal content and new artwork are separate from the upstream template.
