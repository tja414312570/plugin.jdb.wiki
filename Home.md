# 概念:
* mapper文件，一种标示sql和参数关系的xml文档
* 标签实体(entity)，用于和mapper文件里的标签一一对应关系的java对象
* 片段（fragment),框架在执行过程中，为了效率，会将标签实体构建成sql片段
* 片段构造器(FragmentBuilder),将具有关系的标签构造成片段和片段集合的构造器接口
* 片段集合（FragmentSet）,用于表示Fragment之间关系的集合，有子节点和下一节点的位置的指针
* SqlFragmentManager，用于管理sql id和FragmentSet之间关系的容器
* PreparedSql，将FragmentSet进行参数化处理，生成的预执行sql 语句和 参数 的实体
* MapperInterfaceBuilder，将mapper文件和java接口对应的构造器，用于接口和sql id的映射
* GeneralMapperInterfaceProxy，通用mapper接口代理，所有mapper接口的具体调用逻辑都在这里了，用来执行方法和sql id的逻辑
* SqlSession，sql会话，不多说
* 抽象事物：AbstractTransaction，用于抽象事物的处理，数据库的事物只是抽象事物的具体一种实现，支持事物隔离级别和事物传播行为