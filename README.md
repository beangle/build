# Beangle Build Tools

Beangle 系列项目使用的 sbt 构建插件集合：格式检查、代码统计、运行时依赖元数据、
war 打包、GraalVM native-image 配置、ORM/DDL 生成与嵌入式容器启动等。

> **版本兼容：** 从 0.1.0 起仅支持 sbt 2.x（artifact 后缀为 `_sbt2_3`），要求 JDK 17+；
> sbt 1.x 项目请继续使用 0.0.x 版本。各插件详细说明见 [docs/](docs/README.md)。

## 引入

在 `project/plugins.sbt` 中添加：

```scala
addSbtPlugin("org.beangle.build" % "sbt-beangle-build" % "0.1.4-SNAPSHOT")
```

并在 `project/build.properties` 中设置：

```properties
sbt.version=2.0.3
```

## 插件一览

| 插件 | 启用方式 | 用途 | 文档 |
|------|----------|------|------|
| [StylePlugin](docs/style.md) | 自动 | 源码格式检查与格式化（空白 + 许可证头） | [style.md](docs/style.md) |
| [StatPlugin](docs/stat.md) | 自动 | 按扩展名统计代码行数 | [stat.md](docs/stat.md) |
| [PomPlugin](docs/pom.md) | 自动 | 打包时内嵌 Maven 元信息（META-INF/maven） | [pom.md](docs/pom.md) |
| [BootPlugin](docs/boot.md) | 自动 | 生成 beangle-boot 运行时依赖元数据 | [boot.md](docs/boot.md) |
| [CompileHookPlugin](docs/compile-hook.md) | 自动 | 统一提供编译前/后钩子扩展点 | [compile-hook.md](docs/compile-hook.md) |
| [DdlPlugin](docs/ddl.md) | 自动 | 生成 DDL 报告与版本间 DDL diff | [ddl.md](docs/ddl.md) |
| [OrmPlugin](docs/orm.md) | 自动 | 从 ORM 映射生成建表 DDL | [orm.md](docs/orm.md) |
| [MetaPlugin](docs/meta.md) | 手动（终端） | 聚合全 classpath 生成 bean 元数据索引 `beanmeta.idx` | [meta.md](docs/meta.md) |
| [AotPlugin](docs/aot.md) | 手动（终端） | 聚合全 classpath 生成 GraalVM native-image 配置 | [aot.md](docs/aot.md) |
| [NativeImagePlugin](docs/native.md) | 手动 | GraalVM 原生镜像链接、tar.gz 打包、可选增量补丁与发布 | [native.md](docs/native.md) |
| [ProxyPlugin](docs/proxy.md) | 手动（终端） | 聚合全 classpath 生成 Hibernate 懒加载代理类 | [proxy.md](docs/proxy.md) |
| [WarPlugin](docs/war.md) | 手动 | Web 应用 war 打包与增量 diff | [war.md](docs/war.md) |
| [SnapshotPlugin](docs/snapshot.md) | 手动 | 快照版本 war/jar 构建与上传 | [snapshot.md](docs/snapshot.md) |
| [TomcatPlugin](docs/tomcat.md) | 手动 | 开发期启动嵌入式 Tomcat | [tomcat.md](docs/tomcat.md) |
| [UndertowPlugin](docs/undertow.md) | 手动 | 提供嵌入式 Undertow 测试依赖 | [undertow.md](docs/undertow.md) |

> 自动启用：`trigger = allRequirements`，引入插件后即生效；多数生成器在没有对应锚点
> 文件（如 `beangle.xml`）时自动跳过，无需显式配置。手动插件需 `.enablePlugins(...)`；
> 其中 AotPlugin、MetaPlugin、ProxyPlugin 为**终端集中式**生成器，由最终应用
> （war/native-image）显式启用，扫描整个运行时 classpath 聚合各依赖库的声明锚点，
> 库项目只负责携带声明、不再各自生成配置产物。

## 典型组合

- **普通库项目**：StylePlugin（编译前检查）+ StatPlugin + BootPlugin；如需声明
  bean 元数据 / AOT 提示，在 `src/main/resources` 放置 `meta-registrars.txt`、
  `aot-registrars.txt`、`beangle.xml`，由终端项目统一聚合。
- **Web 应用项目**：显式启用 `WarPlugin`，依赖清单自动嵌入
  `WEB-INF/classes/META-INF/beangle/dependencies`，可用
  [beangle boot](https://github.com/beangle/boot) 一键启动。
- **GraalVM native-image**：终端项目显式启用 `AotPlugin`（可配合 `MetaPlugin`、
  `ProxyPlugin`），编译后跨整个运行时 classpath 收集声明，生成一份合并的
  `reachability-metadata.json` 与 `beanmeta.idx` / 懒加载代理；再用
  `NativeImagePlugin` 链接成原生可执行文件，打包为 `tar.gz` 分发——`nativeDist`
  链接、打包并存入本地仓库，`nativeDistDelta` 按需生成增量补丁，`nativeDistUpload` /
  `nativeDeltaUpload` 从本地仓库直接发布整包或补丁。
- **ORM 项目**：OrmPlugin 生成多数据库建表 DDL，DdlPlugin 生成 SQL 报告与迁移脚本。

## 文档

各插件的任务、设置与使用示例见 [docs/](docs/README.md)。
