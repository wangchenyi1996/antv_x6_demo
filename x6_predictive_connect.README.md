# x6_predictive_connect.js

用于实现 X6 的“预测连线”交互：

1. 新组件（节点）进入画布时自动寻找邻居节点。
2. 根据邻居输出参数类型与新组件输入参数类型进行匹配。
3. 渲染半透明预览连线。
4. 点击预览连线会创建正式连线。
5. 点击空白或按 `ESC` 清除预览连线。

## 最小接入示例

```html
<script src="./js/x6_predictive_connect.js"></script>
<script>
  const predictor = setupPredictiveConnect(graph, {
    getInputPorts(node) {
      return node.getData()?.inputs || [];
    },
    getOutputPorts(node) {
      return node.getData()?.outputs || [];
    },
  });
</script>
```

> `inputs/outputs` 结构建议：

```js
{
  inputs: [{ portId: 'in-1', type: 'string' }],
  outputs: [{ portId: 'out-1', type: 'string' }]
}
```

## 直接本地打开运行（无需起服务）

请确保这 3 个文件在相对路径一致：

- `x6_predictive_demo.html`
- `js/x6_predictive_connect.js`
- `js/x6_predictive_demo.js`

然后二选一提供 X6 运行时：

1. **联网方式（默认）**：直接双击打开 `x6_predictive_demo.html`，页面会自动从 CDN 加载 X6。
2. **离线方式**：将 `node_modules/@antv/x6/dist/x6.js` 复制到和 `x6_predictive_demo.html` 同目录，并重命名为 `x6.js`，再双击打开。

页面行为：

- 左侧拖拽组件到右侧画布。
- 自动根据邻居节点的端口类型生成半透明预览连线。
- 点击某条预览连线直接转为实线。
- 点击空白区域或按 `ESC` 清除预览线。
