# 塔罗牌图片资源仓库 Code Wiki

## 1. 项目概览

本仓库是一个专门为塔罗牌占卜小程序提供图片资源的静态资源仓库。仓库包含完整的78张塔罗牌图片以及1张背面图片，所有图片均通过 CDN 方式提供访问。

**主要功能/亮点：**
- 提供完整的78张塔罗牌图片资源
- 提供统一的背面图片
- 通过 jsDelivr CDN 提供快速访问
- 资源命名规范，便于程序调用

**典型应用场景：**
- 塔罗牌占卜小程序或网站
- 塔罗牌相关的移动应用
- 塔罗牌教学或展示平台

## 2. 目录结构

本项目采用简洁的目录结构，所有图片资源集中存放在单一目录中，便于管理和访问。

```
/workspace/
├── tarot-cards/       # 塔罗牌图片目录
│   ├── 0.jpg          # 0号牌（愚人）
│   ├── 1.jpg          # 1号牌（魔术师）
│   ├── ...            # 其他牌面图片（2-77.jpg）
│   └── back.jpg       # 塔罗牌背面图片
└── README.md          # 项目说明文件
```

**目录说明：**
- `tarot-cards/`：存放所有塔罗牌图片资源的目录，包含78张牌面图片和1张背面图片
- `README.md`：项目说明文件，包含图片数量、使用方式和访问示例

## 3. 资源说明

### 3.1 图片资源

| 资源类型 | 数量 | 命名规则 | 说明 |
|---------|------|---------|------|
| 牌面图片 | 78张 | 0-77.jpg | 对应塔罗牌的78张牌面，按编号命名 |
| 背面图片 | 1张 | back.jpg | 塔罗牌背面图片，所有牌共用 |

### 3.2 资源访问方式

所有图片资源通过 jsDelivr CDN 提供访问，URL 格式如下：

```
https://cdn.jsdelivr.net/gh/NEWDSA/tarot-images@main/tarot-cards/文件名.jpg
```

**访问示例：**
- 0号牌：https://cdn.jsdelivr.net/gh/NEWDSA/tarot-images@main/tarot-cards/0.jpg
- 背面：https://cdn.jsdelivr.net/gh/NEWDSA/tarot-images@main/tarot-cards/back.jpg

## 4. 技术架构

### 4.1 架构概述

本项目采用纯静态资源架构，不包含任何代码实现，仅提供图片资源的存储和访问。

```mermaid
flowchart TD
    A[用户应用] -->|CDN请求| B[jsDelivr CDN]
    B -->|获取资源| C[GitHub仓库]
    C -->|返回图片| B
    B -->|返回图片| A
```

### 4.2 访问流程

1. 用户应用通过 CDN URL 请求图片资源
2. jsDelivr CDN 从 GitHub 仓库获取对应图片
3. CDN 将图片返回给用户应用
4. 用户应用展示塔罗牌图片

## 5. 使用指南

### 5.1 直接引用

在前端应用中，可以直接通过 CDN URL 引用图片：

```html
<!-- 引用0号牌 -->
<img src="https://cdn.jsdelivr.net/gh/NEWDSA/tarot-images@main/tarot-cards/0.jpg" alt="愚人牌">

<!-- 引用背面 -->
<img src="https://cdn.jsdelivr.net/gh/NEWDSA/tarot-images@main/tarot-cards/back.jpg" alt="塔罗牌背面">
```

### 5.2 动态加载

在 JavaScript 应用中，可以根据牌的编号动态构建图片 URL：

```javascript
// 构建牌面图片URL
function getTarotCardUrl(cardNumber) {
  return `https://cdn.jsdelivr.net/gh/NEWDSA/tarot-images@main/tarot-cards/${cardNumber}.jpg`;
}

// 构建背面图片URL
function getTarotBackUrl() {
  return `https://cdn.jsdelivr.net/gh/NEWDSA/tarot-images@main/tarot-cards/back.jpg`;
}

// 使用示例
const card0Url = getTarotCardUrl(0); // 愚人牌
const backUrl = getTarotBackUrl(); // 背面
```

## 6. 资源管理

### 6.1 图片命名规范

- 牌面图片：使用数字编号（0-77），对应塔罗牌的78张牌
- 背面图片：固定命名为 `back.jpg`

### 6.2 图片更新

如需更新图片资源，请按照以下步骤操作：

1. 替换 `tarot-cards/` 目录中的对应图片文件
2. 确保文件名保持不变
3. 提交更改到 GitHub 仓库
4. CDN 会自动更新缓存（通常需要一些时间）

## 7. 依赖关系

本项目为纯静态资源仓库，不依赖任何外部库或服务，仅通过 GitHub 和 jsDelivr CDN 提供访问。

| 依赖项 | 类型 | 用途 |
|-------|------|------|
| GitHub | 代码托管 | 存储图片资源 |
| jsDelivr CDN | 内容分发网络 | 提供图片资源的快速访问 |

## 8. 维护与贡献

### 8.1 维护注意事项

- 保持图片命名的一致性，不要随意更改文件名
- 确保图片尺寸和质量的一致性
- 定期检查 CDN 访问是否正常

### 8.2 贡献流程

1. Fork 本仓库
2. 进行修改（如更新图片资源）
3. 提交 Pull Request
4. 等待审核和合并

## 9. 常见问题

### 9.1 图片加载缓慢

**问题**：通过 CDN 加载图片速度较慢

**解决方案**：
- 检查网络连接
- 考虑在应用中实现图片缓存机制
- 对于频繁使用的图片，可以考虑本地存储

### 9.2 图片显示异常

**问题**：图片显示不完整或变形

**解决方案**：
- 确保应用中正确设置图片的宽高比例
- 检查图片 URL 是否正确
- 尝试清除浏览器缓存

## 10. 总结

本仓库提供了一套完整的塔罗牌图片资源，通过 CDN 方式方便地集成到各种塔罗牌相关应用中。其简洁的目录结构和规范的命名方式，使得开发者可以轻松地在应用中引用和管理这些资源。

作为一个纯静态资源仓库，它不包含任何代码实现，但为塔罗牌占卜小程序等应用提供了必要的视觉资源支持。通过 jsDelivr CDN 的分发，确保了资源的快速访问和可靠性。