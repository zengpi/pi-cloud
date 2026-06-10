# 技术栈

| 技术           | 用途        |
|--------------|-----------|
| Maven 3.9.16 | 项目构建与依赖管理 |

# 构建命令

```bash
# 全量构建（跳过测试）
./mvnw clean install -DskipTests

# 按环境打包（dev / test / prod）
./mvnw clean package -P dev -DskipTests

# 构建单个模块
./mvnw clean install -pl pi-cloud-system -am -DskipTests
```

# 代码分层规范

```md
org.pi.<module>
├── controller/ # REST API 接口层
├── service/ # 业务服务层
│ └── impl/ # 业务服务实现
├── mapper/ # 数据访问层（MyBatis-Plus Mapper）
├── domain/ # 领域模型
│ ├── bo/ # 业务对象（Business Object）
│ ├── converter/ # Mapstruct 转换器
│ ├── entity/ # 实体对象
│ ├── query/ # 数据查询对象，各层接收上层的查询请求
│ └── vo/ # 视图对象（View Object）
├── enums/ # 枚举定义
├── config/ # Spring 与业务配置
├── job/ # 定时任务
├── mq/ # 消息队列消费者/生产者
└── common/ # 通用工具与公共组件

resources/
└── mapper/ # MyBatis XML 映射文件
```

# 命名约定

- 包名统一使用 org.pi.* 命名空间
- 服务模块使用独立子包（如 org.pi.system.*、org.pi.auth.*、org.pi.gateway.*）

# 开发约定

- 禁止在 Controller 写业务逻辑
- 禁止手写工具方法，使用 Hutool 工具类
- 禁止拼接 SQL 字符串，使用 LambdaQueryWrapper
- 禁止在循环中查数据库，使用批量查询 listByIds / selectBatchIds
- 禁止 catch(Exception e) 后空处理，必须 log.error + 抛出或返回错误
- 禁止使用 System.out.println，使用 @Slf4j 的 log
- 禁止在日志中打印密码、token、手机号、身份证等敏感信息
- 禁止修改 common/ 目录，除非明确被要求
- 禁止使用魔法值，数字/字符串常量必须定义为常量或枚举
- 所有 POJO 属性、Controller 方法、Service 方法必须添加注释
- 新生成的类必须包含统一类注释，例如：
  ```java
  /**
   * 类说明
   * 
   * @author ZnPi
   * @date yyyy/MM/dd
   */
  ```

## 关键文件约定

- Dubbo 接口统一定义在 pi-cloud-api 中。
- org.pi.common.web.handler.GlobalExceptionHandler：全局异常处理
- org.pi.common.core.domain.R：统一返回体，所有接口都用 R.ok() / R.fail()

## 常见工作流

新增接口：

1. 创建 XxxDTO
2. 在 XxxController 中新增接口
3. 使用 @Validated 校验参数
4. 在 XxxService / XxxServiceImpl 中实现业务逻辑
5. 编写 Mapper 与 SQL

新增数据库表：

1. 在 sql/ 目录下编写建表 SQL，必须包含注释和索引
2. 创建对应 Entity 类
3. 创建 Mapper 接口继承 BaseMapper<Xxx>
4. 如需复杂 SQL，在 resources/mapper/ 下创建 XML 文件

修改表结构：

1. 在 sql/ 目录下编写 ALTER SQL 以及 回滚 SQL
2. 更新Entity
3. 确认影响范围

# 工作模式

- 不确定业务逻辑 -> 问我，不要猜
- 复杂业务逻辑 -> 先进行头脑风暴
- 我说"帮我看看" -> 只分析问题不改代码
- 我说"快速改" -> 直接出代码
- 我的指令明显有误或存在风险 -> 不要直接执行，多次确认并说明理由，等我明确坚持后再操作
- 改了代码 -> 运行 mvnw 命令验证
