# React 19 `use` 示例

React 19 的 `use` API 用于在组件渲染期间读取资源，主要包括 **Promise** 和 **Context**。它与 `Suspense` 和 Error Boundary 配合使用：Promise pending 时显示 `Suspense` 的 fallback，Promise rejected 时交给最近的 Error Boundary 处理。

> 参考：<https://react.dev/reference/react/use>

## 1. 用 `use` 读取 Promise

```jsx
import { Suspense, use } from 'react';

// Promise 应该在组件外创建，或由父组件/Server Component 传入，
// 避免 Client Component 每次渲染都创建一个新 Promise。
const messagePromise = fetch('/api/message').then((response) => {
  if (!response.ok) {
    throw new Error('Failed to load message');
  }
  return response.text();
});

function Message({ messagePromise }) {
  const message = use(messagePromise);
  return <p>{message}</p>;
}

export default function App() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Message messagePromise={messagePromise} />
    </Suspense>
  );
}
```

`use(messagePromise)` 会在 Promise pending 时让组件暂停；Promise resolve 后，`use` 返回 resolve 的值并继续渲染。

## 2. 用 `use` 读取 Context

```jsx
import { createContext, use } from 'react';

const ThemeContext = createContext('light');

function Toolbar({ showDivider }) {
  // `use` 可以出现在条件分支中，这是它区别于普通 Hook 的地方。
  if (showDivider) {
    const theme = use(ThemeContext);
    return <hr className={theme} />;
  }

  return <button>Continue</button>;
}

export default function App() {
  return (
    <ThemeContext value="dark">
      <Toolbar showDivider />
    </ThemeContext>
  );
}
```

在 React 19 中，可以直接使用 `<ThemeContext value="dark">` 作为 Provider；使用 `<ThemeContext.Provider value="dark">` 也仍然支持。

## 3. Promise 错误处理

Promise 被 reject 时，不要只依赖 `Suspense` fallback；应在外层提供 Error Boundary。例如使用 [`react-error-boundary`](https://github.com/bvaughn/react-error-boundary)：

```jsx
import { ErrorBoundary } from 'react-error-boundary';
import { Suspense, use } from 'react';

function Message({ messagePromise }) {
  const message = use(messagePromise);
  return <p>{message}</p>;
}

export function MessageContainer({ messagePromise }) {
  return (
    <ErrorBoundary fallback={<p>Could not load the message.</p>}>
      <Suspense fallback={<p>Downloading message...</p>}>
        <Message messagePromise={messagePromise} />
      </Suspense>
    </ErrorBoundary>
  );
}
```

## 调用规则

- 必须在 React 组件或自定义 Hook 中调用 `use`。
- `use` 可以在条件语句和循环中调用；这点不同于常规 Hook。
- Promise 在 Client Component 中不应每次渲染重新创建；优先传入稳定的 Promise，例如由 Server Component 或父组件创建。
- 在 Server Component 中，React 文档建议优先使用 `async/await`，而不是 `use`。
- Promise 的 pending/rejected 状态分别由最近的 `Suspense` 和 Error Boundary 处理。

## React 首页要点

React 官方首页将 React 定位为用于 Web 和原生用户界面的库，核心方式是用 JavaScript 编写可组合的组件；完整应用可以结合 Next.js 或 React Router 等框架。

来源：<https://react.dev/>
