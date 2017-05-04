步骤A,jdbc事务在org.springframework.jdbc.datasource.DataSourceTransactionManager.doBegin(Object transaction, TransactionDefinition definition)中set autocommit=0
获取到jxw_web库的连接

步骤B,而
JdbcTemplate.execute573行调用
org.springframework.jdbc.datasource.DataSourceUtils.doGetConnection(DataSource dataSource) 获取到jxw_platform库的连接，且autocommit=1
执行之后自动提交

步骤C,随后，TransactionSynchronizationManager.doUnbindResource(Object actualKey) 449行解除连接绑定，该绑定是步骤A的连接

步骤D,最后报错，在java.lang.IllegalStateException: No value for key [org.apache.tomcat.dbcp.dbcp.BasicDataSource@348b9578] bound to thread [http-bio-8080-exec-3] 
at org.springframework.jdbc.datasource.DataSourceTransactionManager.doCleanupAfterCompletion(DataSourceTransactionManager.java:305) 
**即找不到步骤C中相同actualKey的connectionHolder，也就是说，在C的时候被清理掉了**
该句是事务结束后的清理操作。

**总结：**

spring 事务模型为了支持分布式事务会在实务操作commit和rollback之前触发triggerBeforeCompletion(status)事件，进而调用TransactionSynchronization接口的beforeCompletion方法，而对于本地jdbc的默认实现（ConnectionSynchronization）则是：在该方法中清理其他未显式关闭的connectionHolder绑定。从而导致在beforeCompletion被清理掉了。
