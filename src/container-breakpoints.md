# `.container` 响应式断点使用文档

## 概述

`.container` 是一个基于 **Mobile First** 策略的响应式容器类，使用 `min-width` 媒体查询实现三级断点切换，适配从小屏手机到桌面显示器的全场景布局。

### 断点定义

| 断点名称 | min-width  | 典型设备              |
| -------- | ---------- | --------------------- |
| XS（默认） | —        | 竖屏手机（< 640px）    |
| SM       | 640px      | 手机横屏、大屏手机      |
| MD       | 768px      | 平板竖屏、小尺寸笔记本   |
| LG       | 1024px     | 桌面显示器、笔记本横屏   |

---

## 基本用法

### HTML 结构

```html
<div class="container">
  <!-- 页面内容 -->
</div>
```

### CSS 引入

```html
<link rel="stylesheet" href="container.css">
```

---

## 断点行为说明

### XS — 默认样式（< 640px）

当视口宽度小于 640px 时，不触发任何媒体查询，应用基础样式：

```css
.container {
  width: 100%;           /* 撑满父元素 */
  margin-left: auto;     /* 水平居中 */
  margin-right: auto;
  padding-left: 16px;    /* 小屏内边距 */
  padding-right: 16px;
  box-sizing: border-box;
}
```

### SM — 小屏断点（>= 640px）

```css
@media screen and (min-width: 640px) {
  .container {
    max-width: 640px;    /* 固定最大宽度 */
    padding-left: 24px;
    padding-right: 24px;
  }
}
```

### MD — 中屏断点（>= 768px）

```css
@media screen and (min-width: 768px) {
  .container {
    max-width: 768px;
    padding-left: 32px;
    padding-right: 32px;
  }
}
```

### LG — 大屏断点（>= 1024px）

```css
@media screen and (min-width: 1024px) {
  .container {
    max-width: 1024px;
    padding-left: 40px;
    padding-right: 40px;
  }
}
```

> **Mobile First 原理：** 由于使用 `min-width`，每个更大断点的样式会**覆盖**前一个断点。CSS 按源码顺序从上到下匹配，`min-width: 1024px` 的视口同时满足 640px、768px、1024px 三个查询，最终生效的是最后一条（1024px）的规则。

---

## 自定义扩展

### 添加新断点

在现有断点之后追加即可，例如添加 XL（1280px）断点：

```css
/* ---------- xl: 超大屏（>= 1280px） ---------- */
@media screen and (min-width: 1280px) {
  .container {
    max-width: 1280px;
    padding-left: 48px;
    padding-right: 48px;
  }
}
```

### 断点内嵌套布局

在 `.container` 内部使用响应式网格：

```css
.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
}

@media screen and (min-width: 640px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}

@media screen and (min-width: 768px) {
  .grid { grid-template-columns: repeat(3, 1fr); }
}

@media screen and (min-width: 1024px) {
  .grid { grid-template-columns: repeat(4, 1fr); }
}
```

---

## macOS Safari 兼容性

Safari 在 macOS 下对 `min-width` 媒体查询存在若干与 Chrome/Firefox 不同的解析行为，需要在生产环境中特别注意。

### 差异 1：亚像素（Sub-pixel）渲染导致断点边界间隙

**问题描述：**

macOS Safari 在高 DPI（Retina）显示器下会将 CSS 像素映射为物理像素的子像素，导致视口宽度的计算精度与 Chrome/Firefox 存在细微差异。当视口宽度恰好处于断点边界（如 767.5px）时：

- **Chrome/Firefox：** 视口宽度四舍五入为 768px，触发 `min-width: 768px` 媒体查询
- **Safari：** 视口宽度可能被计算为 767.98px，**不触发** `min-width: 768px` 媒体查询

这会在两个断点之间产生一个"无样式覆盖"的间隙区间。

**解决方案：**

使用 `0.02px` 偏移量，在断点之间建立无缝衔接：

```css
/* Safari-only: 通过 @supports 检测 WebKit 引擎 */
@supports (-webkit-appearance: none) and (not (-moz-appearance: none)) {
  @media screen and (min-width: 640px) and (max-width: 767.98px) {
    .container {
      max-width: 639.98px;  /* 消除 sm/md 之间的亚像素间隙 */
    }
  }

  @media screen and (min-width: 768px) and (max-width: 1023.98px) {
    .container {
      max-width: 767.98px;  /* 消除 md/lg 之间的亚像素间隙 */
    }
  }
}
```

### 差异 2：viewport 宽度计算不含滚动条

**问题描述：**

在 macOS Safari 中，`@media (min-width)` 查询基于**不含滚动条宽度**的视口进行计算。而 Firefox 在 macOS 上默认将滚动条宽度计入视口宽度。

这意味着在同一个窗口大小下：

| 浏览器 | 滚动条宽度 | viewport 计算宽度 | 是否触发 min-width: 1024px |
| ------ | ---------- | ----------------- | -------------------------- |
| Safari | 15px       | 1024px            | 是                         |
| Firefox | 15px      | 1039px            | 是（更早触发）              |

**解决方案：**

该差异通常不影响布局功能，但如果需要精确控制，可在关键断点处使用 `vw` 单位作为辅助参考：

```css
@media screen and (min-width: 1024px) {
  .container {
    max-width: min(1024px, 100vw - 40px); /* 确保不超出可视区域 */
  }
}
```

### 差异 3：页面缩放对 min-width 的影响

**问题描述：**

macOS Safari 在用户缩放页面时（`Cmd +` / `Cmd -`），`@media (min-width)` 基于**缩放后的 CSS 像素**计算，而非物理像素。

例如：在 1440px 物理宽度的屏幕上，用户放大到 125% 后：

- CSS 像素宽度 = 1440 / 1.25 = **1152px**
- `min-width: 1024px` 仍然触发（1152 > 1024）

但缩小到 75% 后：

- CSS 像素宽度 = 1440 / 0.75 = **1920px**
- 可能意外触发更高级别断点

**解决方案：**

这是符合 W3C 规范的正常行为，Chrome 也有相同表现。建议在文档中提醒用户：缩放会影响断点切换行为，属于预期表现。

如需在缩放场景下保持稳定布局，可结合 `resolution` 媒体查询：

```css
@media screen and (min-width: 1024px) and (min-resolution: 1dppx) {
  .container {
    /* 仅在标准缩放下应用 */
    max-width: 1024px;
  }
}
```

---

## Safari 兼容性检测

### 运行时检测是否为 WebKit 内核

```css
/* CSS 检测（推荐） */
@supports (-webkit-appearance: none) and (not (-moz-appearance: none)) {
  /* 仅在 Safari/WebKit 浏览器下生效 */
  .safari-only-style { }
}
```

```javascript
// JavaScript 检测
const isSafari = /^((?!chrome|android).)*safari/i.test(navigator.userAgent);
if (isSafari) {
  document.documentElement.classList.add('is-safari');
}
```

---

## 最佳实践

1. **始终保持 Mobile First 顺序** — 从基础样式到 `min-width: 640px` 到 `min-width: 1024px`，不要打乱顺序
2. **避免使用 `max-width` 作为主策略** — `max-width` 媒体查询容易导致样式覆盖混乱
3. **测试时关注断点边界值** — 在 639px、640px、767px、768px、1023px、1024px 处分别测试
4. **macOS 多浏览器交叉验证** — 在 Safari、Chrome、Firefox 下分别检查断点切换行为
5. **使用 DevTools 设备模拟器** — Chrome DevTools 和 Safari Web Inspector 均支持自定义视口宽度

---

## 文件说明

| 文件            | 用途                                        |
| --------------- | ------------------------------------------- |
| `container.css` | 核心样式文件，包含断点定义和 Safari 兼容修复  |
| `index.html`    | 交互式演示页面，含断点指示器和网格布局示例    |

---

## 浏览器兼容性

| 浏览器            | 版本   | 状态  | 备注                     |
| ----------------- | ------ | ----- | ------------------------ |
| Safari (macOS)    | 14+    | 支持  | 需应用亚像素修复          |
| Chrome (macOS)    | 90+    | 支持  | 无兼容性问题             |
| Firefox (macOS)   | 88+    | 支持  | 注意滚动条宽度差异       |
| Edge (macOS)      | 90+    | 支持  | 基于 Chromium，同 Chrome |
| Safari (iOS)      | 14+    | 支持  | 与 macOS Safari 行为一致 |
