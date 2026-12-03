---
layout: post
title: "SQLite 入门与实战：一个 .NET Framework 4.5 演示程序的全面讲解"
categories: essay
---

SQLite 是当今部署最广泛的数据库引擎：每一部智能手机、每一个主流浏览器、数不清的桌面软件里都内嵌着它。它不需要服务器、不需要安装配置，整个数据库就是一个文件，程序把它的库链接进来就能读写。

本文以一个完整的演示程序为主线，从零开始讲清 SQLite 的核心用法：建库建表、增删改查与批量操作、数据类型、主键与自增、索引、外键、视图、触发器、内置与自定义函数、CTE 与窗口函数、字符串编码、用微型 ORM 框架 PetaPoco 操作数据库，以及它与 MySQL、SQL Server 的关键差异。演示程序用 C# 编写，目标框架 .NET Framework 4.5，可在 Visual Studio 2013 中编译、在 Windows 7 上运行；全文 23 段演示每段都带自检断言，运行输出均为实测结果。

## 一、SQLite 是什么

SQLite 由美国程序员 D. Richard Hipp 于 2000 年创建。Hipp 长期从事嵌入式系统开发，SQLite 最初是为军舰上的损害控制系统写的：那个场景要求数据库在断电、断网、硬件损坏的极端条件下也能可靠工作，且不能依赖单独的服务器进程。这个出身决定了 SQLite 的全部设计取向——单文件、零配置、极度可靠、代码量小而测试覆盖极高（其官方测试用例数量远超代码行数，分支覆盖率长期保持 100%）。

与 MySQL、SQL Server 这类「客户端—服务器」数据库不同，SQLite 是**嵌入式**的：没有服务器进程，应用程序直接读写数据库文件。由此带来几个根本特性：

- **一个文件就是一个库**。复制文件即完成备份与迁移，删除文件即删库。
- **没有用户与权限系统**。能读文件就能读数据，权限靠操作系统文件权限控制。
- **并发模型是多读一写**。同一时刻允许多个读，但只有一个写事务（WAL 模式下读写互不阻塞）。
- **没有存储过程**。业务逻辑放在应用层，引擎只做数据存取。

这些特性让 SQLite 成为桌面软件、移动应用、嵌入式设备、单机工具的事实标准；反过来，多用户并发写入的服务端场景则不适合它。

## 二、演示程序的约束与选型

演示程序的约束是刻意选定的：**C# 5.0 语法、.NET Framework 4.5、VS2013 可编译、Windows 7 可运行**。大量存量业务系统至今仍跑在 Windows 7 与旧版 .NET 上，这套约束覆盖的正是这类环境；把语法压在 C# 5.0（不用字符串插值、`?.`、表达式体成员等 C# 6.0+ 特性），代码在新旧工具链上都能打开。

SQLite 的 .NET 提供程序选用官方的 **System.Data.SQLite**（ADO.NET 风格，版本 1.0.119.0）。它分托管层（System.Data.SQLite.dll）与原生互操作层（SQLite.Interop.dll，x86/x64 各一份）两部分。微软的 Microsoft.Data.Sqlite 要求 .NET Standard，旧框架用不了，排除。

程序是控制台形态、AnyCPU 编译：同一份 exe 在 32 位与 64 位 Windows 上都能运行，运行时按进程位数自动选载 x86 或 x64 的互操作 DLL（部署细节见第十二节）。

全程是一条从 0 开始的路径：删除旧库文件 → 打开连接（文件不存在即自动创建，这就是 SQLite 的「建库」）→ 建表 → 依次演示各项操作 → 收尾检查。23 段演示全部带自检断言，全部通过时进程退出码为 0，下文的输出均来自实际运行。

## 三、连接、建表与基础增删改查

连接字符串用 `SQLiteConnectionStringBuilder` 构造，每个选项都有明确属性：

```csharp
SQLiteConnectionStringBuilder builder = new SQLiteConnectionStringBuilder();
builder.DataSource = databaseFilePath;   // 数据库文件路径
builder.Version = 3;                      // 文件格式版本，固定填 3
builder.JournalMode = SQLiteJournalModeEnum.Wal;  // WAL 预写日志模式
builder.SyncMode = SynchronizationModes.Normal;   // 安全与速度的平衡点
builder.ForeignKeys = true;               // 外键默认关闭，必须显式开启
```

WAL（Write-Ahead Logging）模式下，写操作先记入 `-wal` 日志文件再合并进主库，读与写互不阻塞；`Synchronous=Normal` 在 WAL 下保证进程崩溃不丢数据（操作系统崩溃或断电时可能丢失最后一次事务，绝对不能丢的场景改 Full）。

建表用 `CREATE TABLE IF NOT EXISTS`，重复执行不出错，适合程序启动时调用。演示的用户表：

```sql
CREATE TABLE IF NOT EXISTS Users (
    Id        INTEGER PRIMARY KEY AUTOINCREMENT,
    Name      TEXT    NOT NULL,
    Age       INTEGER NOT NULL,
    Email     TEXT    NOT NULL UNIQUE,
    CreatedAt TEXT    NOT NULL
);
CREATE INDEX IF NOT EXISTS IX_Users_Age ON Users(Age);
```

基础增删改查有三条贯穿全程的纪律：

**第一，全部参数化。** SQL 文本里只出现 `@Name` 这类占位符，真实值通过参数绑定传入，永远不会被当作 SQL 解析。演示 10 把经典注入载荷 `Robert'); DROP TABLE Users;--` 当作姓名存入，它只是一段普通文本，表完好无损——参数化是防注入的根本手段，而不是过滤关键字。

**第二，批量操作用事务。** SQLite 默认每条语句自动提交一次，逐条提交意味着每条都要写一次磁盘日志。把整批放进一个事务、复用同一个命令对象只改参数值，演示 3 插入 1000 条只用了 14 毫秒：

```
批量插入 1000 条，耗时 14 毫秒
```

**第三，看受影响行数。** `ExecuteNonQuery` 返回的受影响行数是判断「改无此人、删无此行」的依据：修改不存在的 Id 返回 0，而不是抛异常。

查询部分演示了条件查询（多条件动态拼 WHERE 模板、值仍走参数绑定）、分页（`LIMIT` + `OFFSET`，同时取总数算页数）与聚合统计（`COUNT/AVG/MAX/MIN` 在数据库端算完只回传结果）。事务回滚演示（第 9 段）则故意在事务第二条触发邮箱唯一约束冲突，验证第一条「本来成功」的插入也随之撤销——事务的原子性一目了然。

## 四、数据类型：五种存储类与类型亲和性

SQLite 只有五种**存储类**（Storage Class）：NULL、INTEGER、REAL、TEXT、BLOB。列声明的类型（如 `VARCHAR(50)`、`DECIMAL(10,2)`）只决定**亲和性**（Affinity）——写入时引擎尽量把值转成该亲和性对应的存储类，转不了就原样存。这与 MySQL/SQL Server 的强类型列完全不同，是从其他数据库迁移过来最容易踩的坑。

演示 12 用 `typeof()` 函数（返回值的实际存储类）现场验证：

```
各列实际存储类：integer/real/text/blob/real/integer
亲和性第 1 行：integer/text/integer（'123'->整数，123->文本，'123.0'->整数）
亲和性第 2 行：text/text/text（'abc' 转不了，原样存文本）
```

几个要点：

- **灵活类型**：INTEGER 列可以存进文本 'abc' 而不报错。强校验要在应用层做，或用 `CHECK(typeof(列)='integer')` 兜底。
- **没有布尔与日期类型**：布尔用 INTEGER 0/1；日期三种存法——TEXT（`yyyy-MM-dd HH:mm:ss`，可读且字典序即时间序）、INTEGER（Unix 时间戳，计算方便）、REAL（儒略日，`julianday()` 原生），三者可互转，同一库内应统一一种。
- **金额不要用 REAL**：REAL 是二进制浮点，`SELECT 0.1 + 0.2` 的结果是 0.30000000000000004。金额惯例是以「分」为单位存 INTEGER。
- **BLOB 原样存取**：演示把 0~255 共 256 字节写入再读回，逐字节一致；图片、加密数据都走 BLOB。
- **NULL 与空字符串不同**：`typeof` 分别为 null 与 text，`IS NULL` 只匹配前者。

亲和性由声明类型中的关键词决定：含 INT → INTEGER 亲和性；含 CHAR/CLOB/TEXT → TEXT；含 BLOB 或无类型 → 不转换；含 REAL/FLOA/DOUB → REAL；其余（NUMERIC、DECIMAL、BOOLEAN、DATETIME 等）→ NUMERIC（先试整数、再试浮点、都不行原样存）。写建表语句时心里要有这张表。

## 五、主键与自增键

`INTEGER PRIMARY KEY` 是 rowid 的别名：不给值时自动取 max(rowid)+1。**删除最大行后新行会复用该值**。加上 `AUTOINCREMENT` 关键字后，引擎改用 sqlite_sequence 表记录历史最大值，**永不复用**，代价是每次插入多一次表更新。演示 13 的实测：

```
删掉 Id=3 后再插入：普通主键新 Id = 3（复用），AUTOINCREMENT 新 Id = 4（不复用）
```

一般业务用前者即可；只有「Id 绝不能重复出现」（如对外单号、已发出的引用）时才用 AUTOINCREMENT。取新 Id 有两种方式：`SELECT last_insert_rowid()`（本连接最近一次插入），或 3.35+ 的 `INSERT ... RETURNING Id` 一步到位。

复合主键 `PRIMARY KEY(A, B)` 适合订单明细这类关联表。`WITHOUT ROWID` 表以主键本身组织存储、没有 rowid 概念，适合文本主键、以主键查询为主的表；对它 `SELECT rowid` 会直接报错。

## 六、索引：让查询从扫描变查找

索引是按列值排序的辅助结构（B 树）。有没有索引、查询走不走索引，用 `EXPLAIN QUERY PLAN` 直接看：

```
建索引前按 Code 查询：SCAN BigDemo
建索引后按 Code 查询：SEARCH BigDemo USING INDEX IX_BigDemo_Code (Code=?)
```

SCAN 是全表扫描，SEARCH 是索引查找。演示 14 在 2 万行表上覆盖了五类索引：

- **单列索引**：等值/范围查询的基本款。
- **复合索引**遵循最左前缀：`(Category, Amount)` 能加速「Category= 且 Amount 范围」，但加速不了只查 Amount——演示中后者仍是 SCAN。
- **部分索引** `WHERE 条件` 只索引部分行，适合「只查活跃数据」。有个细节值得一提：演示初版把部分索引建在 `Amount > 9000`（约占全表 10%），优化器宁可全表扫描也不用它——命中行太多时走索引的随机 I/O 反而更贵。改成只索引 `Amount > 9900` 的约 1% 行并执行 `ANALYZE` 生成统计信息后，优化器才选了 SEARCH。索引不是建了就一定被用，选择性（命中比例）决定收益。
- **表达式索引** `ON 表(upper(列))` 让函数表达式查询也能走索引，查询表达式必须与索引表达式一致。
- **唯一索引**兼作唯一约束，重复值插入会被拒绝。

索引的代价是占空间、写入变慢。经验法则：外键列、常作 WHERE/ORDER BY 的列建索引；几百行的小表建索引收益不大；建完用 EXPLAIN QUERY PLAN 验证真的被用上。

## 七、外键、视图与触发器

**外键**保证引用完整性：子表引用的父行必须存在。`ON DELETE CASCADE` 让删父行时自动删子行，`SET NULL`、`RESTRICT` 是另外两种策略。SQLite 外键**每连接默认关闭**，必须 `PRAGMA foreign_keys=ON`（连接字符串可开）——这是最常见的「外键怎么没生效」原因。配合 `CHECK` 约束（行级校验，如金额非负）、`DEFAULT` 默认值，数据规则可以在库层兜底。`PRAGMA foreign_key_check` 可全库查违规。

**视图**是保存下来的 SELECT，使用时像表一样查，适合封装联表/聚合口径。SQLite 视图默认只读；给视图建 `INSTEAD OF` 触发器后可写——把对视图的写操作转译成对基表的操作：

```sql
CREATE TRIGGER trg_ViewInsertCustomer INSTEAD OF INSERT ON CustomerOrderSummary
BEGIN
    INSERT INTO Customers(Name) VALUES(NEW.CustomerName);
END;
```

之后 `INSERT INTO CustomerOrderSummary(CustomerName) VALUES('客户丙')` 就能落到基表。

**触发器**是事件发生时自动执行的 SQL：时机分 BEFORE/AFTER/INSTEAD OF，事件分 INSERT/UPDATE（可限定 `OF 列`）/DELETE，`OLD`/`NEW` 代表改动前后的整行。两个典型用途演示都覆盖了：AFTER UPDATE 记审计日志（旧值→新值落表）；BEFORE INSERT 校验拦截——`SELECT RAISE(ABORT, '订单金额超过上限 100000')` 中止语句并把错误抛给调用方。触发器逻辑对调用方不可见，滥用会让问题难排查，宜克制并写注释。

## 八、函数：内置速查与自定义函数

内置函数覆盖五类：字符串（`length/substr/upper/replace/instr/trim/printf`）、数值（`abs/round`、多参数版 `max/min`）、日期（`date/datetime/strftime/julianday`，如 `date('now','+30 days')`、`julianday` 相减得天数差）、聚合（`count/sum/avg/group_concat`）、条件（`coalesce`、`CASE WHEN`、`iif`）。两个容易忽略的点：空表聚合时 `count` 返回 0 而 `avg/max/min` 返回 NULL，读取前要判空；`strftime('%s', ...)` 取 Unix 时间戳。

SQLite 还允许宿主程序把**自定义函数**注册进引擎，在 SQL 里像内置函数一样调用。System.Data.SQLite 的做法是派生 `SQLiteFunction`、标特性、重写方法，再绑到连接：

```csharp
// 标量函数：重写 Invoke
internal class MaskPhoneFunction : SQLiteFunction
{
    public override object Invoke(object[] args)
    {
        string phone = args[0] as string;
        if (phone == null || phone.Length < 7) return phone;
        return phone.Substring(0, 3) + "****" + phone.Substring(phone.Length - 4);
    }
}

// 注册到连接后即可在 SQL 中调用
connection.BindFunction(
    new SQLiteFunctionAttribute { Name = "mask_phone", Arguments = 1, FuncType = FunctionType.Scalar },
    new MaskPhoneFunction());
```

演示 19 注册了三个：`mask_phone`（手机号脱敏）、`cn_money`（金额转中文大写，`cn_money(123.45)` 输出「壹佰贰拾叁元肆角伍分」）、聚合函数 `weighted_avg`（加权平均，重写 Step 逐行累积、Final 收尾）。注意自定义函数**只存在于当前连接**，不随数据库文件保存，换连接需重新注册——这与存储过程存放在库内有本质区别。

CTE（WITH 子句）把复杂查询拆成命名步骤，`WITH RECURSIVE` 可遍历树形结构：演示 20 用递归 CTE 算出组织树的完整路径「总公司 > 技术部 > 后端组」。窗口函数（3.25+）在保留明细行的同时做分组排名，「每组取第一名」= 子查询加 `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)` 过滤 =1，演示中选出了各区域的销售冠军。

## 九、ORM：用 PetaPoco 操作 SQLite

前面所有演示都是手写 ADO.NET：创建命令、绑定参数、用 DataReader 逐列取值再填进对象。表一多、字段一多，这套样板代码就会淹没业务逻辑。**ORM**（Object-Relational Mapping，对象关系映射）正是为消灭这类样板而生：框架把「表和行」与「类和对象」自动对应，程序员操作对象，框架负责生成 SQL、绑定参数、填充结果。

演示 23 选用 **PetaPoco**（5.1.306），一个「微型 ORM」：只做映射与 SQL 构建，不做变更追踪、不翻译 LINQ，SQL 仍由程序员书写。它以单个 .cs 源文件分发（Apache-2.0 协议），官方 NuGet 包本身即源码包；该版源码经实测可在 C# 5.0 / .NET Framework 4.5 下编译。连接方式极简：把现成的 `SQLiteConnection` 交给 `new Database(connection)`，框架按连接类型自动识别 SQLite 提供程序。

实体映射用特性声明，属性名与列名不一致时用 `[Column]` 对齐：

```csharp
[TableName("OrmUsers")]
[PrimaryKey("Id", AutoIncrement = true)]
public class OrmUser
{
    public long Id { get; set; }

    [Column("Name")]
    public string DisplayName { get; set; }

    public int Age { get; set; }
    public string Email { get; set; }
    public DateTime CreatedAt { get; set; }

    [ResultColumn]   // 只从查询结果填充的计算列，不参与写操作
    public string AgeGroup { get; set; }
}
```

增删改查随即变成对象操作：`db.Insert(user)` 插入并回填自增 Id；`db.Fetch<OrmUser>("SELECT * FROM OrmUsers WHERE Age >= @0", 25)` 条件查询（参数仍自动绑定，防注入不丢）；`db.Update(user)` 按主键更新，`db.Update(user, new List<string> { "Age" })` 只更新指定列；`db.Delete(user)` 按主键删除。分页一次返回数据与分页信息：`db.Page<OrmUser>(2, 5, "SELECT * FROM OrmUsers ORDER BY Id")` 的结果同时带总条数与总页数。动态条件用 `Sql.Builder` 拼接，`Where` 自动处理 WHERE/AND 连接，参数编号由框架管理。计算列 `[ResultColumn]` 可承接 SELECT 里的表达式别名，如 `CASE WHEN Age >= 30 THEN '中年' ELSE '青年' END AS AgeGroup`。集合参数会自动展开 IN 列表：`db.Execute("DELETE FROM OrmUsers WHERE Email IN (@0)", emailList)`。

批量场景的对照最能说明取舍。同样是事务内插入 1000 条：

```
ORM 事务批量插入 1000 条，耗时 102 毫秒（对照演示 3 原生 ADO.NET 的 14 毫秒）
```

ORM 每行多出映射与 SQL 生成的开销，约慢 7 倍；但换来的是代码量大幅减少、映射错误更少。经验法则：常规增删改查用 ORM 提效，性能敏感的批量路径保留手写 SQL——PetaPoco 的 `Execute/Query` 可直接跑原生 SQL，两者混用毫无障碍。ORM 不负责建表，表结构仍由 SQL 定义；`DateTime` 属性与 TEXT 列之间的往返由框架自动转换，演示中实测无损。

## 十、字符串与编码：与 MySQL 的关键差异

用惯 MySQL 的人最容易在编码上踩坑，因为两边的模型完全不同：

| 方面 | MySQL | SQLite |
|---|---|---|
| 字符集层级 | 服务器/库/表/列多级 | 只有数据库级编码一个开关 |
| 编码可选 | utf8mb4、gbk、latin1 等 | UTF-8 / UTF-16le / UTF-16be |
| 修改时机 | 可随时 ALTER | 建库时定死，之后不可改 |
| 排序规则 | 列级 collation（含语言规则） | 内置 BINARY / NOCASE / RTRIM，其余靠自定义 |
| 连接字符集 | 需协商 | 无此概念，提供程序自动转换 |

SQLite 侧的要点，演示 21 逐项实测：

- **数据库编码在建库时定死**。`PRAGMA encoding='UTF-16le'` 只在空库、第一张表创建之前设置才有效；演示在独立空库上验证了预设生效、中文无损往返。主库默认 UTF-8，一般无需改。
- **.NET 侧无感**。`string`（UTF-16）与库内 UTF-8 由提供程序自动互转，中文、emoji 存取逐字一致，代码不用做编码处理。
- **`length()` 数的是字符（码点）不是字节**：`length('你好')=2`，字节数要 `length(CAST('你好' AS BLOB))=6`；emoji 计 1 个字符。按字节限长、定宽截断时务必分清。
- **NOCASE 与 LIKE 的大小写不敏感仅对 ASCII 有效**：`'A'='a' COLLATE NOCASE` 为真，`'Ä'='ä'` 为假。需要全 Unicode 折叠时用自定义排序规则。
- **默认排序是 Unicode 码点序，不是拼音序**：张(U+5F20) < 李(U+674E) < 王(U+738B)。中文按拼音排序需自定义排序规则——演示注册了 `PINYIN_FIRST`（按首字拼音首字母比较），`ORDER BY Name COLLATE PINYIN_FIRST` 得到李<王<张。排序规则同样可以建进索引，之后按该规则排序可走索引。
- SQL 脚本文件建议存 UTF-8（无 BOM 最稳妥）；BLOB 列存原始字节，不参与编码转换。

## 十一、没有存储过程，怎么办

SQLite 引擎不支持存储过程（没有 CREATE PROCEDURE）。这不是缺失，而是刻意的取舍：引擎保持精简，业务逻辑归应用层。存储过程的典型用途都有对应替代：

| 存储过程的典型用途 | SQLite 替代 |
|---|---|
| 封装常用查询 | 视图 |
| 写操作自动化、审计 | 触发器 |
| 复杂查询逻辑 | CTE + 窗口函数 |
| 自定义计算 | 自定义函数（连接级注册） |
| 业务流程编排 | 应用层仓储方法 + 参数化命令 + 事务 |

把逻辑放在应用层还有额外好处：可调试、可单元测试、可版本管理——演示程序的 UserRepository 就是这种组织方式，全部 SQL 集中在一处、每条都参数化。

## 十二、AnyCPU 部署：两个文件夹的由来

演示程序编译为 AnyCPU：托管代码本身与位数无关，决定位数的是原生互操作库 SQLite.Interop.dll。System.Data.SQLite 为此准备了 x86、x64 两份，运行时按**当前进程的位数**自动选载。分发时输出目录结构必须原样保留：

```
SqliteNet45Demo.exe
SqliteNet45Demo.exe.config
System.Data.SQLite.dll
x86\SQLite.Interop.dll     <- 32 位进程加载这一份
x64\SQLite.Interop.dll     <- 64 位进程加载这一份
```

部署要点：

- 两个子文件夹必须与 exe 一起分发、不能改名或挪位置，只拷 exe 会在打开连接时抛 DllNotFoundException。
- 选载依据是进程位数而非操作系统位数：64 位系统上跑 32 位进程（如 IIS 应用程序池勾选「启用 32 位应用程序」）走 x86 那份。AnyCPU 的价值正在于两种进程形态都能跑。
- 目标机器**不需要安装 VC++ 运行库**。用 dumpbin 核查过互操作 DLL 的导入表：仅 mscoree.dll、WINTRUST.dll、KERNEL32.dll、USER32.dll、ADVAPI32.dll，VC++ 运行库为静态链接；子系统版本 6.00，Windows 7 可直接加载。目标机只需 .NET Framework 4.5+（Win7 SP1 需另装 4.5 或 4.8，4.x 为就地升级）。
- 数据库文件建在 exe 同目录；部署到只读目录（如 Program Files 且标准用户运行）时应把路径改到可写目录（%ProgramData% 或 AppData）。

验证环节对两个进程位数都实跑了一遍：AnyCPU 版在 64 位进程、另编的 x86 版在 32 位进程，23 段演示全部自检通过。

## 十三、适用与不适用

适合 SQLite 的场景：桌面与移动应用的本地数据、嵌入式设备、单机工具与配置存储、测试与原型、数据文件交换（单文件易分发）、中小型网站的只读或低写负载。

不适合的场景：多用户高并发写入的服务端系统、需要细粒度权限与审计的企业级数据平台、跨机器共享同一数据库（网络文件系统上跑 SQLite 是官方明确警告的用法，锁机制不可靠）。

判断标准很简单：数据只被一个应用（或一台机器上的少数进程）使用，选 SQLite；数据要被多台机器上的多个服务并发写，选 MySQL/PostgreSQL 这类服务器数据库。

## 十四、源码与运行

演示程序源码（公开仓库，含完整中文注释与使用说明 README）：

- 仓库：https://github.com/jimwitty/sqlite-net45-demo
- 环境：Visual Studio 2013（更高版本亦可）、.NET Framework 4.5、Windows 7 SP1 及以上
- 运行：打开解决方案 → 还原 NuGet 包（System.Data.SQLite.Core 1.0.119.0）→ F5。程序在 exe 同目录生成 demo.db，依次执行 23 段演示并打印自检结果，全部通过时退出码为 0。

常用 PRAGMA 速查附在最后：`PRAGMA encoding`（查编码）、`PRAGMA journal_mode=WAL`（日志模式）、`PRAGMA foreign_keys=ON`（外键开关）、`PRAGMA integrity_check`（完整性检查）、`PRAGMA table_info(表)` / `index_list(表)`（结构查看）、`PRAGMA user_version`（应用自定义版本号，常作 schema 迁移标记）。

SQLite 的学习曲线并不陡：理解单文件模型、五种存储类与亲和性、索引与执行计划、编码这四件事，日常开发的坑就避开了大半。希望这篇配合可运行的演示，能帮你把 SQLite 用得明明白白。
