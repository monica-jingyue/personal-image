# Monica Personal Card

一个关于 Monica 的个人名片网页，记录旅行、攀岩、健身，以及持续向前的生活方式。

## 页面特色

- 非对称个人名片布局
- 使用 Monica 的手绘自画像与毕业旅行照片
- 支持浅色和深色主题，自动记忆选择
- 适配桌面与手机屏幕
- 包含轻量滚动动效，并支持减少动态效果偏好
- 纯 HTML、CSS 和 JavaScript，无需安装依赖

## 文件结构

```text
.
├── index.html            # 个人名片页面
├── monica-portrait.jpg   # Monica 的手绘自画像
├── monica-trip.jpg       # 毕业旅行照片
└── README.md             # 项目说明
```

## 本地查看

直接双击 `index.html` 即可打开，也可以在项目目录启动一个本地服务器：

```bash
python3 -m http.server 8000
```

然后访问 `http://localhost:8000`。

## 设计

页面使用 [Taste Skill](https://github.com/Leonxlnx/taste-skill) 的前端设计规则进行重构，采用冷灰蓝配色、清晰的视觉层级、克制动效和响应式布局。

## 图片说明

页面中的两张图片均由 Monica 提供：

- 手绘肖像由 Monica 为自己创作
- 海边照片由朋友在毕业旅行期间拍摄

## License

页面代码仅用于个人展示。图片版权归 Monica 及原拍摄者所有，请勿擅自转载或使用。
