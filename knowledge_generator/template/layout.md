# UI 布局与视图模型: [模块规范名]

> 只描述真实存在的 XML、Compose、Adapter、自定义 View 和资源引用。
> 如果该模块本质上是容器层或能力层，没有稳定的单页布局，直接写“无稳定单页布局”，并转而说明容器职责、入口和承载边界。
> 只要布局层级、状态绑定或资源归属存在信息缺口，即使当前判断更像“没有对应布局或资源”，也先暂停生成并回问用户。

## 1. 视图结构
> 描述页面的核心 XML 或 Compose 结构
> **证据来源**: [Activity / Fragment / Compose / layout XML / Adapter 路径]

- **根容器**: [真实根容器，如 XML 根布局 / Compose Scaffold / Fragment 容器]
- **核心组件清单**:
  | ID / 组件名 | 类型 | 业务职责 | 交互类型 |
  | :--- | :--- | :--- | :--- |
  | `[view_id_or_name]` | `[ViewType]` | [业务职责] | [点击/滚动/输入/仅展示] |

## 2. 数据绑定
> UI 元素如何响应 `model.md` 中的数据变化
> **证据来源**: [ViewBinding / DataBinding / Compose State / Adapter 路径]

- **状态驱动**:
    - [状态 A -> UI 变化]
    - [状态 B -> UI 变化]
- **动态样式**:
    - [真实间距 / 圆角 / 字体 / 颜色 / 动效规则]

## 3. 资源依赖 (Resources)
- **证据来源**: [strings.xml / colors.xml / dimens.xml / styles.xml / drawable 路径]
- **图标/图片**: [写真实资源名及业务用途]
- **文案字典**: [写真实字符串资源及使用场景]
