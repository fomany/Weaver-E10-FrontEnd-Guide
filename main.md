# e-code 前端二开 —— 新页面开发（2.3.3）

本文档总结 e-code 平台中 **新页面开发（New Page Development）** 的核心机制、路由规则及标准实现方式，适用于 PC / 移动端的自定义页面扩展。

---

## 一、页面路由约定

e-code 通过 **单页应用（SPA）机制** 扩展新页面，路由规则固定：

### 1. 路由前缀

| 终端   | 路由前缀             |
| ---- | ---------------- |
| PC 端 | `/sp/custom`     |
| 移动端  | `/mobile/custom` |

> 示例说明默认以 **PC 端** 为例，移动端仅需替换前缀即可。

---

## 二、实现原理概览

e-code 内置 `@weapp/ecodesdk`，自动生成一个**空白单页容器**，内部使用 `Switch` 组件控制路由。

开发者需要做的事情是：

> **通过组件参数复写，向 Switch 中动态注册 Route**

---

## 三、核心技术方案

### 1. 使用 regOvProps 复写 Switch 组件

```text
regOvProps(
  'weappEcodesdk',
  'Switch',
  overwriteFunction,
  order
)
```

| 参数                | 说明                  |
| ----------------- | ------------------- |
| libName           | 固定为 `weappEcodesdk` |
| componentName     | 固定为 `Switch`        |
| overwriteFunction | 修改 props 的钩子        |
| order             | 执行优先级（数字，越小越早）      |

---

## 四、标准开发规范

### 1. 路由必须包含 appId

为避免多应用冲突，**所有自定义路由必须携带 appId**：

```text
/sp/custom/${appId}/xxx
```

示例：

* `/sp/custom/720941244693372928/todo`
* `/sp/custom/720941244693372928/mine`

---

### 2. 使用 publicUrl 适配多级部署

```text
const { publicUrl } = appInfo('@weapp/ecodesdk')
```

最终路由应统一使用：

```text
${publicUrl}/sp/custom/${appId}/xxx
```

---

## 五、路由注册方式（推荐）

### 1. Route 必须作为 Switch 的直接子节点

* 只能注册 `Route`
* 不能插入普通组件
* 二级路由由业务组件内部自行管理

### 2. 使用 regReactChildren 注入路由

```text
regReactChildren(props, routeElement)
```

该方法用于 **向 Switch.children 中安全插入 Route**

---

## 六、页面组件加载方式

### 1. 使用 asyncImport + React.lazy

* 页面组件必须 **异步加载**
* 减少首屏体积
* 避免前置加载报错

标准模式：

```text
React.lazy(() => asyncImport('${appId}', 'PageName'))
```

---

### 2. 使用 Suspense 包裹

```text
<React.Suspense fallback={() => {}}>
  <PageComponent />
</React.Suspense>
```

---

## 七、页面跳转方式

页面内部跳转使用 `react-router-dom`：

```text
<Link to="目标路由">跳转</Link>
```

示例跳转路径：

```text
${publicUrl}/sp/custom/${appId}/mine
```

---

## 八、完整开发流程总结

1. 在项目中创建页面组件（如 Todo / Mine）
2. 使用 `asyncImport` 定义懒加载组件
3. 通过 `regOvProps` 复写 `Switch`
4. 使用 `regReactChildren` 注册 Route
5. 路由路径统一携带 `appId`
6. 发布项目并刷新系统页面验证

---

## 九、关键注意事项（非常重要）

* ❌ **不要在前置加载文件中直接使用 UI 组件**
* ❌ **不要注册非 Route 类型组件到 Switch**
* ❌ **不要写死完整 weId**
* ✅ 路由必须包含 appId
* ✅ 页面组件必须异步加载
* ✅ 入口文件仅用于注册逻辑

---

## 十、适用场景

* 自定义业务页面
* 新功能模块扩展
* 独立流程 / 看板 / 工作台
* 与标准页面解耦的复杂交互页面

---

**本章节是 e-code 前端二开的核心能力之一，几乎所有复杂定制页面都基于此方案实现。**
