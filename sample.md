# 官方示例：新页面开发（C）

本文档基于 **e-code 官方示例项目「新页面开发 - C」**整理，演示如何在 E10 / e-code 中注册并实现**自定义页面路由**，并在多个页面之间进行跳转。

---

## 一、示例目标

通过 e-code 提供的机制：

* 新增两个自定义页面：`Todo` 与 `Mine`
* 注册为系统路由
* 实现页面之间的相互跳转
* 不侵入原有标准页面

---

## 二、路由与访问规则

### 1. 路由前缀约定

| 终端     | 路由前缀             |
| ------ | ---------------- |
| PC     | `/sp/custom`     |
| Mobile | `/mobile/custom` |

本示例使用 **PC 路由**。

---

### 2. 路由必须包含 appId

所有自定义页面路由必须携带应用 `appId`，防止多应用冲突：

```text
/sp/custom/${appId}/todo
/sp/custom/${appId}/mine
```

---

## 三、核心实现原理

### 1. 页面容器来源

* `@weapp/ecodesdk` 会生成一个**空白单页容器**
* 内部使用 `Switch`（react-router-dom）统一管理路由

### 2. 新页面的本质

> **向 Switch 组件动态注册 Route 子组件**

---

## 四、项目结构示例

```text
新页面开发 - C
├─ entry.js        // 入口文件，注册路由
├─ Todo.js         // Todo 页面
└─ Mine.js         // Mine 页面
```

---

## 五、入口文件：entry.js

### 1. 依赖说明

* `regOvProps`：复写组件 props
* `regReactChildren`：向 Switch 注入 Route
* `asyncImport`：异步加载页面组件
* `appInfo`：获取 publicUrl

---

### 2. 页面组件异步加载

```js
const Todo = React.lazy(() => asyncImport('${appId}', 'Todo'));
const Mine = React.lazy(() => asyncImport('${appId}', 'Mine'));
```

---

### 3. 构建 Route 节点

```js
const todo = (
  <Route path={`${publicUrl}/sp/custom/${appId}/todo`}>
    <React.Suspense fallback={() => {}}>
      <Todo />
    </React.Suspense>
  </Route>
);

const mine = (
  <Route path={`${publicUrl}/sp/custom/${appId}/mine`}>
    <React.Suspense fallback={() => {}}>
      <Mine />
    </React.Suspense>
  </Route>
);
```

---

### 4. 注册到 Switch

```js
regOvProps('weappEcodesdk', 'Switch', (props) => {
  regReactChildren(props, todo);
  regReactChildren(props, mine);
  return props;
}, 0);
```

**关键约束：**

* 只能注册 `Route`
* 不允许插入普通组件
* 二级路由在页面内部自行管理

---

## 六、Todo 页面实现

```js
const Todo = () => {
  return (
    <>
      Todo
      <Link to={`${publicUrl}/sp/custom/${appId}/mine`}>
        跳转到 Mine
      </Link>
    </>
  );
};
```

### 要点

* 使用 `Link` 进行路由跳转
* 路径仍需携带 `appId`
* 使用 `withRouter` 包装以获取路由能力

---

## 七、Mine 页面实现

```js
const Mine = () => {
  return (
    <>
      Mine
      <Link to={`${publicUrl}/sp/custom/${appId}/todo`}>
        跳转到 Todo
      </Link>
    </>
  );
};
```

---

## 八、publicUrl 的作用

```js
const { publicUrl } = appInfo('@weapp/ecodesdk');
```

用于适配：

* 多级部署
* 非根路径系统
* SaaS 场景

**推荐始终使用 publicUrl 拼接路由**

---

## 九、示例完整流程总结

1. 创建页面组件（Todo / Mine）
2. 使用 `asyncImport` 异步加载
3. 构建 Route 节点
4. 通过 `regOvProps` 复写 Switch
5. 使用 `regReactChildren` 注入 Route
6. 发布项目并访问路由验证

---

## 十、常见错误提醒

* ❌ 未携带 appId 导致路由冲突
* ❌ 在 Switch 中注册非 Route 组件
* ❌ 页面组件未使用异步加载
* ❌ 在前置加载文件中直接使用 UI 组件

---

## 十一、适用场景

* 新业务独立页面
* 定制化工作台
* 看板 / 清单类页面
* 与标准流程解耦的复杂页面

---

**该示例是 e-code 新页面开发的最小标准实现，可作为所有自定义页面的基础模板。**
