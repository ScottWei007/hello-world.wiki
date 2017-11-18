1. 加载log4j.properties到log4j
2. 加载jdbc.properties,rpc_server.properties和cache.properties到系统变量
3. Spring加载applicationContext.xml：
    一，PropertyPlaceholderConfigurer获取系统变量，
    二，配置DruidDataSource总数据源，
    三，配置community数据源，配置该数据源的spring的JdbcTemplate，spring事务的DataSourceTransactionManager和aop，mybatis的
    SqlSessionFactoryBean和MapperScannerConfigurer。stat数据源同理。
    四，初始化map命令，以及tcp服务的ip和port。
4. PushServerConsume（TreeCacheListener监听器）去监听zookeeper的push服务器目录。（消费者监听注册中心）
5. 加载基本设置数据到内存。
6. 启动tcp通信服务器。
7. 启动rpc，向Dubbo注册服务，并向zookeeper的push服务器目录添加url地址。（服务者暴露服务）
8. 初始化MongoBD连接
9. AnalysisServerConsume（TreeCacheListener监听器）去监听zookeeper的Analysis服务器目录。（消费者监听注册中心）
10. 启动rpc，向Dubbo注册服务，并向zookeeper的Connector服务器目录添加url地址。（服务者暴露服务）
11. RoomServerConsume（TreeCacheListener监听器）去监听zookeeper的Room服务器目录。（消费者监听注册中心),并设置依赖于Room服务器。