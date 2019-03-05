### 从Mybatis中sql执行流程能看出，sqlsession是sql执行的关键对象，并且他管理着数据访问的会话相关数据。既然与会话相关，那如何保证SqlSession的线程安全呢？
### 一般我们coding,最简单的线程安全方法是什么？
>ThreadLocal.java。

### 那Mybatis如何保证SQLSession的线程安全？
>答案：SqlSessionManager.java  
>line40: private final ThreadLocal<SqlSession> localSqlSession = new ThreadLocal<>();  
>line42: private SqlSessionManager(SqlSessionFactory sqlSessionFactory )
>看到这两行就秒懂了，首先SqlSessionManager是单例的，其次他利用threadLocal来管sqlSession。  

### 但是似乎，SqlSessionManager.java我们平时并没有使用。而是用了spring-mybatis.jar中的SqlSessionTemplate.java的，why?  
>对比了SqlSessionManager和SqlSessionTemplate两个类，在管理sqlSession的功能中，两个类极其相似，都包含一个私有内部类SqlSessionInteceptor.java，实现java的动态代理，拦截SqlSession的所有请求。
