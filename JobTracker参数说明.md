参数名称 | 设置方式 | 可选值|说参数说明
------------| ------------|------------|------------
registryAddress| jobTracker.setRegistryAddress() | zookeeper://127.0.0.1:2181或者redis://127.0.0.1:6379 | 注册中心，支持zk和redis
clusterName|jobTracker.setClusterName()|任意字符串|节点所在的集群名称, jt,tt,jc的集群名称必须相同才会在一个集群中
listenPort|jobTracker.setListenPort()|默认35001|这个是JobTracker用来监听TaskTracker和JobClient的请求的端口
masterChangeListener|jobTracker.addMasterChangeListener()|必须实现MasterChangeListener接口|这个是用来监听jt master节点变化的监听器