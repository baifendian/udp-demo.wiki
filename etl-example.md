步骤如下：

1. **创建图形化ETL**

在`数据开发 -> 工作流开发`内新建工作流. 工作流类型选择`图形化ETL`，如下：

![新建工作流](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/etl/create.png)

2. **创建输入节点**

创建输入节点`awards input`，编辑节点详情，在`常规`选项内选择数据库及表，在`端口`选项内编辑字段。

![输入节点](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/etl/input.png)

3. **创建分组聚合节点**

创建分组节点`分组`，编辑节点详情，在`端口`选项内编辑字段。

![分组节点](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/etl/group.png)

4. **创建排行节点**

创建排行节点`topK`，编辑节点详情，在`端口`选项内编辑字段，在`排序设置`选项卡内，添加排序规则。

![排行节点](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/etl/sort.png)

5. **创建过滤节点**

创建过滤节点`只取较大的`，编辑节点详情，在`端口`选项内编辑字段，在`过滤`选项卡内，添加过滤规则。

![过滤节点](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/etl/filter.png)

6. **创建输出节点**

创建输出节点`output`，编辑节点详情，在`端口`选项内编辑字段，在`前后处理`选项卡内，添加输出规则。

![过滤节点](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/etl/output.png)

7. **节点依赖**

根据节点先后顺序，进行节点依赖设置。

![节点依赖](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/etl/dep.png)

8. **生成SQL**

点击`生成ETL语句`按钮，生成ETL SQL。

9. **运行**

点击运行，运行工作流。详情可以参考[场景二](https://github.com/baifendian/udp-demo/wiki/workflow-example)

10. **发布**

点击发布，发布工作流。详情可以参考[场景二](https://github.com/baifendian/udp-demo/wiki/workflow-example)