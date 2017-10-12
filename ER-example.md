> 说明: 场景目的是希望用户了解整个建模和建表的过程, 在建表过程中，可能会遇到权限问题, 需要参考`使用文档`解决相关的授权

# 1. 创建逻辑模型
在模型开发-逻辑模型中创建逻辑模型，如下：

`获奖记录`表模型

![新建逻辑实体](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/erModel/erLogical.png)

`温度`表模型

![新建逻辑实体](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/erModel/erLogical2.png)

# 2. 创建物理模型
在模型开发-物理模型中，导入物理模型
选择逻辑实体导入物理模型
![导入物理实体](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/erModel/erPhysical.png)
保存后关闭弹框，导入成功

# 3. 创建物理表
在表管理中，点击创建表，选择通过物理实体创建

![创建物理表](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/erModel/tableCreate.png)

下一步后可以看到该物理实体生成的ddl，也可以在此基础上修改ddl

![创建物理表](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/erModel/tableCreate2.png)

点击执行，创建成功

# 4. 导入数据并查询
详见[导入数据并查询](https://github.com/baifendian/udp-demo/wiki/Import-example)

# 5. 数据视图
> 说明:数据视图里面的数据依赖统计任务工作流的调度，调度设置参考《UDP安装部署手册》。待调度正确执行完成后才能查看数据视图数据

在数据视图-概览页面中，可以查看该租户中hive表的存储top、项目数、总表数、工作流数等相关信息
![数据视图](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/erModel/tableView.png)

# 6. 数据地图
在数据视图-数据地图页面中，可以查看hive表的属性信息、字段信息、数据样例、存储信息、分区信息、产出信息、变更历史和血缘分析信息
![数据地图](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/erModel/tableMap.png)