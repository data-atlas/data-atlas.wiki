![Sky & constellations](./image/sky.gif)
大数据，浩如烟海，仿佛满天繁星。

Data Atlas，数据宇宙的星图。连结星辰，揭示奥秘。

## Data Atlas是什么？
1. 一种数据可视化应用的模型
2. 一个基于Web的数据可视化应用的引擎
3. 一套多角度展示与分析数据的工具

## 模型
不同于一般的数据可视化library(EChart, AntV, Highchart, etc.)，Data Atlas的建模对象并非单个的数据视图，而是将若干视图，控件有机关联得到的数据可视化应用。关注数据的动态性与关联性是Data Atlas的核心价值观。模型采用Reactive Design，以保持对定制化行为足够的开放性。

### 核心概念
#### 分镜(Story Board)
一个数据可视化应用的总模型被定义为一个分镜。

分镜中可定义
1. 若干场景(Scenes)
2. 场景间的转场动画(Transitions)
3. 分镜级数据流(Story Board Pipeline)
4. 分镜状态(Story Board State)

#### 场景(Scene)
应用在一定条件下展示的完整视图。分镜中可以定义多个场景，但同时只能有一个场景显示在应用中，称为活跃场景(Active Scene)。

场景中可定义
1. 场景版式(Layout)
2. 若干场景组件(Components)
3. 场景级数据流(Scene Pipeline)
4. 场景状态(Scene State)

#### 状态(State)
描述分镜或场景外观和行为的可变数据。

#### 版式(Layout)
用于定义场景中各个组件的位置。可定制开发。

#### 组件(Component)
展示与操作数据的UI控件。常用的展示控件如各种类型的数据图(Chart)，数据表(Grid)；常用的操作控件如切片器(Slicer)，聚合器(Aggregator)。所有的UI组件皆可定制开发。

#### 数据流(Pipeline)
由一系列数据组成的

## Web实现
### 多框架支持
React & Vue

### 后台数据流
在浏览器支持的前提下，数据流全部放到Web worker上执行，确保数据量大时UI的实时响应。

## 数据分析工具
### 数据切片器(Slicer)


### 数据聚合器(Aggregator)
