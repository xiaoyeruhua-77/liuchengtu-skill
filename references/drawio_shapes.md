# Draw.io 节点形状参考

## 常用形状类型

### 基础形状
- `rectangle` - 矩形（默认）
- `ellipse` - 椭圆
- `rhombus` - 菱形
- `parallelogram` - 平行四边形
- `hexagon` - 六边形
- `triangle` - 三角形
- `cylinder` - 圆柱体
- `cloud` - 云形
- `document` - 文档形状
- `internalStorage` - 内部存储
- `cube` - 立方体
- `step` - 步骤形状
- `trapezoid` - 梯形
- `tape` - 磁带形状
- `note` - 便签形状

### 流程图专用形状
- `process` - 流程
- `decision` - 决策（菱形）
- `data` - 数据（平行四边形）
- `predefinedProcess` - 预定义流程
- `storedData` - 存储数据
- `delay` - 延迟
- `manualInput` - 手动输入
- `loopLimit` - 循环限制
- `collate` - 整理

## 形状样式参数

### 圆角设置
- `rounded=0` - 无圆角
- `rounded=1` - 圆角

### 边框样式
- `strokeWidth=1` - 边框宽度
- `dashed=0` - 实线
- `dashed=1` - 虚线

### 填充和颜色
- `fillColor=#FFFFFF` - 填充颜色
- `strokeColor=#000000` - 边框颜色
- `fontColor=#000000` - 字体颜色

### 文字样式
- `fontSize=12` - 字体大小
- `fontStyle=0` - 常规（0=regular, 1=bold, 2=italic, 4=underline）
- `fontFamily=微软雅黑` - 字体族
- `align=center` - 水平对齐（left/center/right）
- `verticalAlign=middle` - 垂直对齐（top/middle/bottom）
- `labelBackgroundColor=none` - 文字背景颜色

## mxCell 样式字符串示例

```xml
<!-- 圆角矩形，蓝色背景 -->
<mxCell id="2" value="开始" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;fontSize=14;fontStyle=0;fontFamily=微软雅黑;align=center;verticalAlign=middle;labelBackgroundColor=none;" vertex="1" parent="1">
  <mxGeometry x="100" y="50" width="120" height="60" as="geometry"/>
</mxCell>

<!-- 菱形判断节点 -->
<mxCell id="3" value="条件判断" style="rhombus;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#d6b656;fontSize=14;fontStyle=0;fontFamily=微软雅黑;align=center;verticalAlign=middle;labelBackgroundColor=none;" vertex="1" parent="1">
  <mxGeometry x="80" y="150" width="160" height="80" as="geometry"/>
</mxCell>

<!-- 普通矩形节点 -->
<mxCell id="4" value="处理步骤" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#e1d5e7;strokeColor=#9673a6;fontSize=14;fontStyle=0;fontFamily=微软雅黑;align=center;verticalAlign=middle;labelBackgroundColor=none;" vertex="1" parent="1">
  <mxGeometry x="100" y="270" width="120" height="60" as="geometry"/>
</mxCell>
```

## 连接线样式

```xml
<!-- 实线箭头 -->
<mxCell id="5" value="是" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeWidth=2;fontSize=12;fontFamily=微软雅黑;" edge="1" parent="1" source="3" target="4">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>

<!-- 虚线箭头 -->
<mxCell id="6" value="否" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeWidth=2;dashed=1;fontSize=12;fontFamily=微软雅黑;" edge="1" parent="1" source="3" target="2">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>
```
