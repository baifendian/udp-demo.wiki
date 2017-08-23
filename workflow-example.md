场景说明：

使用UDP平台，演示如何根据mysql数据库内数据，计算全球最热的城市TopN，并将结果自动存储到MongoDB。
步骤如下：

导入节点将数据从mysql内导入到UDP内HDFS上
MR 数据清洗校正
shell节点将结果
Hive节点计算TopN，topN中的N作为用户自定义参数可以配置
导出节点将数据从Hive表内导出到外部MongoDB数据库
设置UDP调度，每日凌晨2点，自动运行。
