> 说明: 使用数据开发中的“文件导入”功能将本地文件数据导入到Hive表中，用户在导入本地文件之前，一定要确保用户拥有目标Hive表的操作权限。导入成功后可在即席查询中查看插入的数据。
**导入文件要求：**

1. 文件类型：只支持`txt`，`csv`，`log`。
2. 文件大小：不超过256M。
3. 文件格式：必须是格式化的。

# 导入文件

本地文件导入，有两个步骤，具体如下：

1. `数据开发->工作流开发`页面，不打开任何工作流时，如下：

![pic](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/dataImp/start1.png)

2. 文件属性设置

在入口选择本地文件上传之后，有如下配置向导，根据文件内数据的分隔符填写对应的`分隔符号`，如下：

![pic](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/dataImp/step1.png)

# 数据查询
在即席查询中查看插入的数据

1. `数据开发->即席查询`页面，点击`新建查询`按钮，选择目录新建一个即席查询

![pic](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/dataImp/query1.png)

2. 双击即席查询名称，进入即席编辑页面，解锁后可在页面中输入查询SQL，如下：

![pic](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/dataImp/query2.png)

3. 待执行结束后（日志会提示执行结束），点击`结果`页面查看查询结果：

![pic](https://github.com/baifendian/udp-demo/blob/develop/docs/imags/dataImp/query3.png)
可以看到文件内的数据已正确导入到hive表中，则导入功能成功！