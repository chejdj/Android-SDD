# 代码约束

本文件定义 `task-executor` 在执行代码任务时需要额外遵守的代码约束。

## 使用规则

- 仅约束当前任务相关的真实代码改动。
- 约束用于补充代码输出规范，不改变任务边界、依赖顺序和模块归属。
- 如果约束与仓库现有强约定冲突，优先遵循仓库现状，并在输出中说明偏差。
- 如果约束只适用于新增文件，不要求为存量文件批量补改。

## 当前生效约束

### 新建代码文件头部说明

适用范围：
- 新建的代码文件，例如 `.kt`、`.java`

要求：
- 在文件头部添加简短注释，说明该文件的职责或功能。
- 注释控制在 `1` 到 `2` 句内，内容直接、可读。
- 注释只描述职责和边界，不写文件路径，不写变更记录，不堆砌实现细节。
- 如果模块内已有统一的文件头写法，优先复用现有格式。
- 代码注释使用中文。

示例：

```kotlin  
/**
 * 处理任务执行状态转换和本地验证。
 */
package com.example.task  

```

不推荐：
- “This is a util class”
- 重复类名但没有信息增量
- 把方法级细节、调用链细节塞进文件头注释

### Android 分层实现顺序

在没有更强上下文约束时，优先按以下顺序思考：

1. 数据模型与契约
2. Data 层
3. Domain 层
4. Presentation 层
5. UI 层

这不是硬性输出顺序，而是默认实现思路。

#### 各层规则

##### 1. 数据模型与契约

重点检查：

- DTO 是否需要变化
- Domain model 是否需要变化
- UI state model 是否需要变化
- Mapper 是否需要同步更新
- Result / Error 模型是否兼容

常见动作：

- 新增字段
- 扩展请求体 / 响应体
- 补充 mapper
- 调整 nullability / 默认值
- 统一错误包装

##### 2. Data 层

重点检查：

- Repository 是否已有能力
- DataSource 是否已有对应接口
- 是否需要新请求
- 是否需要缓存 / 刷新语义
- 是否需要错误转换

常见动作：

- 新增 Repository 方法
- 扩展 DataSource 接口
- 更新实现类
- 增补 mapper
- 补齐 Result 包装

##### 3. Domain 层

重点检查：

- 是否已有 UseCase 可复用
- 是否需要增加新业务入口
- 是否涉及校验逻辑
- 是否涉及多个 Repository 的编排

常见动作：

- 新增 UseCase
- 扩展 UseCase 参数
- 增加校验逻辑
- 增加业务规则封装
- 提取复用逻辑

##### 4. Presentation 层

重点检查：

- ViewModel / Presenter 是否是正确的状态拥有者
- state / event / effect 是否完整
- 用户动作是否有明确入口
- success / error / loading / retry 是否完整

常见动作：

- 扩展 State
- 增加 Event / Intent / Action
- 新增处理函数
- 接入 UseCase
- 补齐状态流转

##### 5. UI 层

重点检查：

- UI 是否只负责展示和交互
- 是否直接操作 Repository 或 UseCase
- 是否遗漏空态、错误态、禁用态
- 是否与 state 绑定完整

常见动作：

- 更新 Screen / Fragment / Composable
- 增加交互回调
- 增加状态渲染
- 增加表单组件
- 增加错误 / 重试 UI

