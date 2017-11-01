> 说明: 场景目的是希望用户了解数据质量校验过程

# 1. 配置数据质量规则
在数据管理-数据质量中选择“规则配置”，如下：
![规则配置](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/dq/dqRule.png)
进入规则页面后，可以选择“列级规则”、“表级规则”和“库级规则”，点击“新增规则”按钮：
![新增规则](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/dq/rule.png)
我们配置如下三个规则：
值域检验规则

![新增规则](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/dq/table1.png)

非空检验规则

![新增规则](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/dq/table2.png)

数据量检验

![新增规则](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/dq/table3.png)

# 2. 配置数据质量执行设置
在数据管理-数据质量中选择“执行设置”，进行如下配置：
![执行配置](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/dq/dqExec.png)

# 3. 配置数据质量调度配置
在数据管理-数据质量中选择“调度设置”，进行如下配置：
![调度配置](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/dq/dqSchedule.png)

# 4. 数据质量上线
在数据管理-数据质量中点击上线，如下：

![上线](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/dq/dqOnline.png)

# 5. 数据质量报告查看
在数据管理-数据质量中点击质量报告，显示每个调度周期的质量分析结果：
![查看报告](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/dq/dqReport.png)

点击某个调度周期的“查看详情”按钮可以查看具体的分析报告：
![详细报告](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/dq/dqReportDetail.png)