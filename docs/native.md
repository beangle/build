# NativeImagePlugin 原生镜像构建与分发

需要显式启用：`.enablePlugins(NativeImagePlugin)`（`trigger = noTrigger`）。

## 用途

定位已安装的 `native-image`，把项目链接成原生可执行文件、打包成可分发的 `tar.gz`，
并把整包发布到 native 仓库。

## 任务

构建与打包（一次完成）：

| 键 | 说明 |
|----|------|
| `nativeImage` | 只做链接，产出原生可执行文件（默认 `<NativeImage / target>/<name>`） |
| `nativeDist` | 链接 → 打成 `<name>-<version>-<classifier>.tar.gz` 并生成 `.sha1`/`.sha256` → 装进本地 native 仓库，返回 `NativeDist(archive)` |
| `nativeDistDelta` | 以本地仓库中上一版本的整包为基准生成 bsdiff 补丁；不重新链接/打包，需先运行 `nativeDist` |

分发（与服务端仓库交互）：

| 键 | 说明 |
|----|------|
| `nativeDistUpload` | 从本地仓库取本版本整包并上传：归档 + `.sha1` + `.sha256`（按此顺序，先构件后校验） |
| `nativeDeltaUpload` | 从本地仓库取本版本最新的补丁并上传：补丁 + 补丁 `.sha1`（先构件后校验） |

两个上传任务都**不重新构建**，只读本地 native 仓库，几秒内完成；仓库里没有对应文件时只打印
`skip ... upload: cannot find ...` 告警并正常结束，因此可以放心地在发布脚本里单独调用。

设置：

| 键 | 默认值 | 说明 |
|----|--------|------|
| `nativeImageCommand` | 自动探测 | native-image 命令，按 `GRAAL_HOME` / `GRAALVM_HOME` / `JAVA_HOME` 找 `bin/native-image` |
| `nativeImageOptions` | `Nil` | 传给 native-image 的附加参数，如 `-Os`、`--no-fallback` |
| `nativeImageOutput` | `<NativeImage / target>/<name>` | 可执行文件输出路径 |
| `nativeDistClassifier` | 由 `os.name`/`os.arch` 推出 | 平台标签，如 `linux-amd64` / `darwin-arm64` |
| `nativeRepoHome` | `~/.m2` | 本地 maven 主目录；正式版和快照版都装进 `<home>/repository`，与 jstart 的 `--local` 一致 |
| `nativeRepoPath` | `<group 转路径>/<name>/<version>` | 本工程在 `/native` 里的相对路径，上传地址即 `<nativePublishUrl>/<nativeRepoPath>/<文件名>` |
| `nativeDistDeltaBase` | `None` | 增量基准版本，缺省取本地仓库中小于当前版本的最大正式版本（忽略 `-SNAPSHOT`） |
| `nativeDistDeltaHeap` | `"4g"` | 跑 bsdiff 的子 JVM 堆大小；与 sbt 自身的 `-Xmx` 无关 |
| `nativePublishUrl` | `"unknown-url"` | micdn 的 `/native` 基地址，如 `https://sas.openurp.net/native`；上传/下载同路径，不用模板 |

`NativeImage / target` 默认为 `<项目>/target/native-image`。

## 使用

都在终端项目（应用工程）里执行，`portal` 是项目名。

1）链接、打包并装进本地仓库（一句话完成）：

```bash
sbt "portal/nativeDist"
# <项目>/target/native-image/             ← 可执行文件 + lib*.so
# <项目>/target/<name>-<version>-linux-amd64.tar.gz(.sha1/.sha256)
# ~/.m2/repository/<group>/<name>/<version>/<name>-<version>-linux-amd64.tar.gz(.sha1)
```

2）按需生成增量补丁（以本地仓库里上一版本的整包为基准；没有更低的正式版本时只打印
`skip native delta: ...` 并跳过）：

```bash
sbt "portal/nativeDistDelta"
# ~/.m2/repository/<group>/<name>/<version>/<name>-<old>_<version>[-<ts>-1]-linux-amd64.tar.gz.diff(.sha1)
```

3）发布本版本整包（读本地仓库里刚 `nativeDist` 出来的那份，`nativePublishUrl` 建议写在
`build.sbt` 里）：

```scala
nativePublishUrl := "https://sas.openurp.net/native"
```

```bash
sbt "portal/nativeDistUpload"           # 不重新构建，秒级完成
# 上传 <name>-<version>-linux-amd64.tar.gz 及其 .sha1/.sha256
# 上传地址 = <nativePublishUrl>/<group 转路径>/<name>/<version>/<文件名>（全路径 URL，无 query string）
```

4）发布增量补丁（读本地仓库里 `nativeDistDelta` 生成的最新补丁）：

```bash
sbt "portal/nativeDeltaUpload"
# 上传 <...>.diff 及其 .diff.sha1（先构件、后校验文件）
```

5）客户端升级：下载新整包 → 校验其 sha1 与仓库中的 `.sha1` 是否一致 → 解压部署；
如有增量补丁，也可用上一版整包 + 补丁重建新整包后校验 `.sha1`。

> 同一份源码两次构建出的归档 sha1 可能不同（native-image 链接不保证逐字节可复现），
> 客户端以仓库中整包的 `.sha1` 为准。

## 行为

- 全部参数写入 `@native-image.args`：classpath 条目先 realpath 归一化（sbt 2 的 CAS
  让产物 jar 以符号链接形式出现，同一文件会以两条 URL 注册），写盘前后各校验一次无重复条目，
  重复即构建失败；`native-image` 以该参数文件为唯一输入，避免 `-cp` 过长；
- `nativeDist` 归档内容 = 可执行文件 + native-image 生成的 `lib*.so`。这些 `.so` 是运行期由
  JNI 动态加载的（AWT/freetype 等），不是链接进可执行文件的，必须随包；`native-image.args`
  等中间产物不入包；
- 归档固定使用 gzip：目标机上系统 `tar` 即可 `tar xzf` 解开（CentOS 8 的 tar 1.30 不支持
  `--zstd`，zstd 命令行也不是默认安装）；
- `nativeDist` 把发行包装进 `<仓库根>/<group 转路径>/<name>/<version>/`，包含归档与
  maven 风格的 `.sha1`。native 构件没有 pom，因此不产生 pom。

## 增量补丁

`nativeDistDelta` 读取本地仓库中当前版本的整包，与基准版本的整包做 bsdiff：

- 基准版本：`nativeDistDeltaBase`，缺省扫描 `<home>/repository/<group 转路径>/<name>/`
  下的正式版本目录，取「目录内确实存有本平台 `<name>-<版本>-<classifier>.tar.gz`、
  且版本小于当前版本」的最大者；`-SNAPSHOT` 目录不参与。版本按 `.`/`-` 切段逐段比较，
  数字按数字比（`4.20.13` 大于 `4.20.9`）。找不到基准时只打印告警并跳过；
- 比对的是**解压后的 tar**：压缩流之间做 bsdiff 得到的补丁几乎等于整包；
- bsdiff 在子 JVM 中执行，堆由 `nativeDistDeltaHeap` 指定（默认 `4g`），不占用 sbt 自己的堆；
- 补丁落在整包所在版本目录，命名为
  `<name>-<基准版本>_<版本>[-<UTC 构建号>]-<classifier>.tar.gz.diff`：正式包不带构建号，
  快照包带上 `yyyyMMdd.HHmmss-1`，避免同一 SNAPSHOT 版本多次构建互相覆盖；
- 补丁为空（diff 被中断或失败）时删除空文件并让任务失败，`nativeDeltaUpload` 也会跳过 0 字节文件。

## 仓库布局

`nativeRepoHome`（默认 `~/.m2`）存放原生发行包及其校验和，按 maven 布局
`<group 转路径>/<name>/<version>/` 组织。native 不区分本地根：正式版和快照版都进
`<home>/repository`，与 jstart 的 `--local` 一致：

```
~/.m2/repository/org/beangle/beangle-ems-portal/4.20.13/
  beangle-ems-portal-4.20.13-linux-amd64.tar.gz
  beangle-ems-portal-4.20.13-linux-amd64.tar.gz.sha1
~/.m2/repository/org/beangle/beangle-ems-portal/4.20.14-SNAPSHOT/
  beangle-ems-portal-4.20.14-SNAPSHOT-linux-amd64.tar.gz        # 当前构建的发行包
  beangle-ems-portal-4.20.14-SNAPSHOT-linux-amd64.tar.gz.sha1
  beangle-ems-portal-4.20.13_4.20.14-SNAPSHOT-20260913.101500-1-linux-amd64.tar.gz.diff
  beangle-ems-portal-4.20.13_4.20.14-SNAPSHOT-20260913.101500-1-linux-amd64.tar.gz.diff.sha1
```

上传与下载路径都是 `<group 转路径>/<name>/<version>/<文件名>`，与服务端 `/native` 的
`{path}` 模板一致。

正式包与快照包同名规则一致（`<name>-<version>-<classifier>.tar.gz`）。

## 服务端仓库

上传与下载都由 [micdn](https://github.com/beangle/micdn) 的 `/native` 提供（war/jar 的
快照走同一个 micdn 实例的 `/maven`，见 [snapshot.md](snapshot.md)）。native 构件是 tar.gz
而非 war/jar，没有 MANIFEST.MF 可解析坐标，坐标完全由路径决定，因此**本地仓库布局
（`nativeRepoHome` 的 `repository` 单根）只是构建机的暂存**，上传路径仍统一为
`<group 转路径>/<name>/<version>/<文件名>`；服务端是**单根**（`${micdn.home}/native`），
正式版与开发版共用，靠版本目录名里的 `-SNAPSHOT` 区分。micdn 侧要**显式声明 `<native/>`**
（`<native base="…"/>` 可换仓库根）才挂载 `/native`——与 `<maven>` / `<npm>` 一样，元素就是端点开关：

- 上传：`PUT /native/{仓库内相对路径}`（全路径 URL，不用 query string），
  `Authorization: Bearer <token>`（`~/.sbt/snapshot_credentials` 里的 `token`，与
  [snapshot.md](snapshot.md) 同一份，对应 micdn 的 `<auth publish-key="…"/>`）。
  先传构件、再传 `.sha1`；micdn 只做原子落盘，**不**校验构件与校验文件的先后或配对
  （bashub 时代的 `.pending` 暂存已不再需要）；
- 下载：`GET|HEAD /native/{仓库内相对路径}`；目录可列出，根为 `/native/`。

## 示例

```scala
lazy val portal = (project in file("portal"))
  .enablePlugins(NativeImagePlugin)
  .settings(
    Compile / mainClass := Some("org.beangle.bas.engine.tomcat.Bootstrap"),
    nativePublishUrl := "https://sas.openurp.net/native",
    nativeImageOptions ++= Seq("-Os", "--no-fallback")
  )
```

```bash
sbt "portal/nativeDist"                                     # 链接 + 打包 + 装仓库
sbt "portal/nativeDistDelta"                                # 按需生成增量补丁（读本地仓库）
sbt "portal/nativeDistUpload"                               # 发布整包（读本地仓库）
sbt "portal/nativeDeltaUpload"                              # 发布增量补丁（读本地仓库）
```
