# 五、图片与图表

[返回文档首页](../README.md)


> **显示效果说明**：以下示例中的 `>` 块引用仅为排版用途，实际使用时不需要添加 `>`。

在Markdown中，除了用`![alt](url)`语法插入静态图片外，GitHub平台还可以在Markdown文件、Issue、Pull Request、Discussion等受支持位置渲染Mermaid、GeoJSON、TopoJSON和ASCII STL代码块。这些图表属于GitHub平台功能，不是正式GFM扩展。

## 5.1 插入静态图片

在Markdown中插入图片存在以下方式：

+ 图片链接：具体实现详见4.3节
+ HTML标签：使用`<img>`标签

Markdown 图片语法本身不支持指定宽度和高度；需要控制图片尺寸时，可以使用 HTML 的 `<img>` 标签（宽高属性是否生效以目标平台为准）。

### 5.1.1 图片链接

详见4.3节

<br/>

### 5.1.2 HTML标签

案例：

```markdown
<img src="assets/baidu.gif" width="50%" height="50%" alt="baidu" title="悬停展示： 百度一下">
```

显示效果如下：

> <img src="assets/baidu.gif" width="50%" height="50%" alt="baidu" title="悬停展示： 百度一下">

具体的标签功能可以查看HTML的语法。

GitHub 还支持 HTML 的 `<picture>` 元素，可以按条件提供多个图片来源：

```html
<picture>
  <source srcset="assets/example.svg" type="image/svg+xml">
  <img src="assets/baidu.gif" alt="示例图片">
</picture>
```

<br/>

### 5.1.3 LaTeX实现方式

完整LaTeX文档使用`graphicx`宏包的`\includegraphics`插入静态图片。

```latex
\usepackage{graphicx}

\includegraphics[width=0.5\textwidth]{example.png}
```

可以使用`width`、`height`、`scale`和`angle`等参数控制尺寸与旋转。GitHub数学公式不会执行`\includegraphics`，GitHub文档应继续使用Markdown或HTML图片语法。

## 5.2 插入图表和可视化内容

> **支持层级**：GitHub 平台专属功能（不属于 CommonMark 或正式 GFM）

Mermaid 是文本化图表语言。GitHub 可以识别带有 `mermaid` 语言标识符的围栏代码块并渲染图表，但 Mermaid 不属于 CommonMark 或正式 GFM 规范。

不同载体的实现方式如下：

| 载体 | 推荐实现 |
| --- | --- |
| Markdown/GitHub | 使用`mermaid`、`geojson`、`topojson`或`stl`围栏代码块。 |
| HTML | 使用导出的SVG/PNG，或在独立网页中加载对应JavaScript库；GitHub不会执行任意脚本。 |
| LaTeX | 使用TikZ、PGFPlots等宏包重新绘制，或插入导出的PDF/PNG/SVG。 |

支持的图表类型

- **流程图** (Flowchart) - 展示流程和决策路径
- **时序图** (Sequence Diagram) - 显示对象间交互的时间顺序
- **甘特图** (Gantt Chart) - 项目管理和时间规划
- **饼图** (Pie Chart) - 数据占比可视化
- **类图** (Class Diagram) - 面向对象系统结构
- **状态图** (State Diagram) - 系统状态转换
- 更多图表类型详见 5.2.1-5.2.6 节
- 这些图表属于 GitHub 平台功能，不是正式 GFM 语法。

<br/>

GitHub网页端无需安装插件即可渲染受支持的Mermaid代码块。以下步骤只用于需要在VS Code本地预览图表的场景：

本地预览插件安装步骤：

1. 打开VS Code
2. 进入扩展市场（快捷键：Ctrl+Shift+X）
3. 在搜索栏中输入 `Mermaid`，推荐安装插件`Markdown Preview Mermaid Support`，然后点击安装
4. 重新启动 VS Code，在 Markdown 文件中点击预览，即可出现对应的图表

运行截图如下：

![image-20251222155818507](assets/image-20251222155818507.png)

第三方编辑器还可能支持其他图表代码块，但不能据此判断GitHub也支持。

<br/>

### 5.2.1 流程图

案例：

````markdown
```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->E;
    E-->F;
    D-->F;
    F-->G;
```
````

显示效果如下：

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->E;
    E-->F;
    D-->F;
    F-->G;
```

<br/>

### 5.2.2 时序图

案例：

````markdown
```mermaid
sequenceDiagram
    participant z as 洋葱猴 A
    participant l as 洋葱猴 B
    loop 日复一日
        z->>l: 敲代码了吗今天？
        l-->>z: 敲了，您呢？
        activate z
        Note left of z: 想了一下
        alt 还没呢
            z->>l: 还没呢，正准备打开 CODING
        else 敲了，正遛弯儿呢
            z->>l: 我也敲了，哈哈
        end
        opt 大过年的
            l-->z: 祝您新年好啊
        end
    end
```
````

显示效果如下：

```mermaid
sequenceDiagram
    participant z as 洋葱猴 A
    participant l as 洋葱猴 B
    loop 日复一日
        z->>l: 敲代码了吗今天？
        l-->>z: 敲了，您呢？
        activate z
        Note left of z: 想了一下
        alt 还没呢
            z->>l: 还没呢，正准备打开 CODING
        else 敲了，正遛弯儿呢
            z->>l: 我也敲了，哈哈
        end
        opt 大过年的
            l-->z: 祝您新年好啊
        end
    end
```

<br/>

### 5.2.3 甘特图

案例：

````markdown
```mermaid
gantt
        dateFormat  YYYY-MM-DD
        title Adding GANTT diagram functionality to mermaid
        section A section
        Completed task            :done,    des1, 2014-01-06,2014-01-08
        Active task               :active,  des2, 2014-01-09, 3d
        Future task               :         des3, after des2, 5d
        Future task2               :         des4, after des3, 5d
        section Critical tasks
        Completed task in the critical line :crit, done, 2014-01-06,24h
        Implement parser and jison          :crit, done, after des1, 2d
        Create tests for parser             :crit, active, 3d
        Future task in critical line        :crit, 5d
        Create tests for renderer           :2d
        Add to mermaid                      :1d
```
````

显示效果如下：

```mermaid
gantt
        dateFormat  YYYY-MM-DD
        title Adding GANTT diagram functionality to mermaid
        section A section
        Completed task            :done,    des1, 2014-01-06,2014-01-08
        Active task               :active,  des2, 2014-01-09, 3d
        Future task               :         des3, after des2, 5d
        Future task2               :         des4, after des3, 5d
        section Critical tasks
        Completed task in the critical line :crit, done, 2014-01-06,24h
        Implement parser and jison          :crit, done, after des1, 2d
        Create tests for parser             :crit, active, 3d
        Future task in critical line        :crit, 5d
        Create tests for renderer           :2d
        Add to mermaid                      :1d
```

<br/>

### 5.2.4 饼图

案例：

````markdown
```mermaid
pie
    title 浏览器市场份额
    "Chrome" : 65
    "Safari" : 15
    "Firefox" : 10
    "其他" : 10
```
````

显示效果如下：

```mermaid
pie
    title 浏览器市场份额
    "Chrome" : 65
    "Safari" : 15
    "Firefox" : 10
    "其他" : 10
```

<br/>

### 5.2.5 类图

案例：

````markdown
```mermaid
classDiagram
    class 用户 {
        -id: int
        -username: string
        -password: string
        +login()
        +logout()
    }

    class 管理员 {
        -权限等级: int
        +管理用户()
        +删除内容()
    }

    class 订单 {
        -订单号: string
        -金额: float
        +创建订单()
        +取消订单()
    }

    用户 <|-- 管理员 : 继承
    用户 "1" --> "*" 订单 : 拥有
```
````

显示效果如下：

```mermaid
classDiagram
    class 用户 {
        -id: int
        -username: string
        -password: string
        +login()
        +logout()
    }

    class 管理员 {
        -权限等级: int
        +管理用户()
        +删除内容()
    }

    class 订单 {
        -订单号: string
        -金额: float
        +创建订单()
        +取消订单()
    }

    用户 <|-- 管理员 : 继承
    用户 "1" --> "*" 订单 : 拥有
```

<br/>

### 5.2.6 状态图

案例：

````markdown
```mermaid
stateDiagram
    状态1 --> 状态2: 咻~
```
````

显示效果如下：

```mermaid
stateDiagram
    状态1 --> 状态2: 咻~
```

<br/>

### 5.2.7 flow流程图

`flow`代码块是部分第三方Markdown编辑器提供的扩展，不属于Mermaid、CommonMark、正式GFM或GitHub图表功能。

**GitHub不支持：** 在GitHub上下面的内容只会作为代码块显示，不会生成流程图。面向GitHub的文档应改写为`mermaid`流程图，或插入导出的SVG/PNG图片。

案例：

````markdown
```flow
st=>start: 开始框
op=>operation: 处理框
cond=>condition: 判断框(是或否?)
sub1=>subroutine: 子流程
io=>inputoutput: 输入输出框
e=>end: 结束框
st(right)->op(right)->cond
cond(yes)->io(bottom)->e
cond(no)->sub1(right)->op
```
````

在GitHub上的效果是保留为代码块：

```flow
st=>start: 开始框
op=>operation: 处理框
cond=>condition: 判断框(是或否?)
sub1=>subroutine: 子流程
io=>inputoutput: 输入输出框
e=>end: 结束框
st(right)->op(right)->cond
cond(yes)->io(bottom)->e
cond(no)->sub1(right)->op
```

<br/>

### 5.2.8 GeoJSON地图

GitHub可以在支持的文档位置渲染GeoJSON地图。代码块的语言标识符使用`geojson`。

````markdown
```geojson
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {},
      "geometry": {
        "type": "Point",
        "coordinates": [116.4074, 39.9042]
      }
    }
  ]
}
```
````

坐标顺序为经度、纬度。实际使用时应避免在地图数据中包含敏感位置。

### 5.2.9 TopoJSON地图

TopoJSON通过共享边界减少重复坐标，适合表示多个相邻区域。代码块的语言标识符使用`topojson`。

````markdown
```topojson
{
  "type": "Topology",
  "objects": {
    "example": {
      "type": "GeometryCollection",
      "geometries": []
    }
  },
  "arcs": []
}
```
````

### 5.2.10 ASCII STL三维模型

GitHub可以渲染ASCII STL格式的三维模型。代码块的语言标识符使用`stl`。

````markdown
```stl
solid triangle
  facet normal 0 0 1
    outer loop
      vertex 0 0 0
      vertex 1 0 0
      vertex 0 1 0
    endloop
  endfacet
endsolid triangle
```
````

该功能仅适用于ASCII STL文本，二进制STL不能直接放入代码块渲染。

> **图片使用注意事项**：
> - `width` 和 `height` 属性通常可用于 `<img>` 标签
> - `style` 属性在 GitHub 中可能被过滤，不可靠
> - 外部图片可能因防盗链、网络策略或服务失效而无法显示
> - 建议优先使用仓库内的相对路径图片，便于分支、Fork 和离线阅读

<br/>

## 5.3 特殊图片

除常见的PNG、JPEG和GIF外，GitHub文档还可以引用SVG图片。SVG适合图标和结构图，但引用不可信的外部SVG时应注意其来源。

建议优先使用仓库内的相对路径，便于分支、Fork和离线阅读：

```markdown
![图片说明](assets/example.svg)
```

图片说明应准确描述图片内容，避免使用“图片”“截图”等无信息量文本。
