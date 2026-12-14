# javatools

多个 Java 项目共用的通用构建工具和框架。原先各项目里各自维护一份的通用模块统一放在这里，项目改为按 Maven 坐标依赖，不再拷贝源码。

只收**与具体产品无关**的能力；产品自己的业务模块（例如基于框架写成的安装程序）留在产品仓库。

## 内容

| 目录 | 坐标 | 说明 |
|---|---|---|
| [offline-package-maven-plugin](offline-package-maven-plugin/README.md) | `org.robotslacker.tools:offline-package-maven-plugin:1.1.0` | Maven 插件：把一次联网构建所需的 Maven / npm 依赖收集成离线包（`javarepo.zip`、`npmrepo.zip`），让离线机器用 `mvn -o` 完成构建 |
| [installer-framework](installer-framework/README.md) | `org.robotslacker.tools:installer-framework:1.1.0` | 安装程序框架（install4j 风格）：Web 向导 / 终端两种运行方式、检查、文件复制、服务注册、失败回滚；附 `pack/pack.sh` 打离线安装包 |
| [installer-framework/example](installer-framework/example/README.md) | `org.robotslacker.tools:installer-example:1.0.0` | installer-framework 的最简完整示例，新安装程序可以从复制它开始 |

## 环境要求

不限定 JDK、Maven、Node.js 的具体版本，构建和运行都以调用者当前环境里的版本为准。下面只是代码或依赖本身决定的最低版本：

| 工具 | JDK | Maven | Node.js / npm |
|---|---|---|---|
| offline-package-maven-plugin | 17+（用到 record、文本块等） | 3.9.0+（编译所依据的 Maven API） | 只在采集 npm 依赖、本地缓存又缺包时需要；`package-lock.json` 须为 lockfile v2/v3（npm 7+ 生成） |
| installer-framework / example | 21+（Vaadin 25 的要求） | 无额外要求 | 只在不加 `-Dvaadin.skip=true` 构建 example 的生产包时需要；Vaadin 优先用 `PATH` 里的 Node，没有或低于 Vaadin 的最低要求时自己下载一份 |

日常验证用的是 JDK 21、Maven 3.9.16、Node 24；更低的版本只保证能编译，没有逐一实测。

离线包插件对**使用方项目**（JDK、Maven、测试框架、前端工具链、平台）的完整要求见
[插件文档 §2.8「对使用方的要求」](offline-package-maven-plugin/README.md)：插件只对生成离线包的机器有版本要求，
离线机的环境要与生成机一致，且离线机需要自备前端构建所需的 Node / npm。

installer-framework 对构建机、打包机、安装机和远程节点的要求见
[installer-framework/README.md「对使用方的要求」](installer-framework/README.md#对使用方的要求)。

## 构建与安装

根目录的 `pom.xml` 只是聚合 POM，不被任何模块继承；每个工具都是独立 POM，自己维护依赖和插件版本。

```bash
# 全部构建、测试并安装到本地仓库
mvn install

# 跳过前端构建（测试不需要 Vaadin 生产包）
mvn install -Dvaadin.skip=true

# 只装某一个工具
mvn -f offline-package-maven-plugin/pom.xml install
mvn -pl installer-framework install
```

使用方项目构建前，需要先在本仓库执行一次 `mvn install`（或者把这里的产物发布到团队的 Maven 仓库）。

## 在项目中使用

**离线包插件**：在项目根 POM 中固定版本，通常用一个 `offline-package` profile 在 `validate` 阶段调用 `collect`；
在联网机器上执行 `mvn -Poffline-package validate` 生成 `offline/javarepo.zip`、`offline/npmrepo.zip`，拷到离线机器解压后用
`mvn -o -Dmaven.repo.local.tail=<offline>/javarepo ...` 构建。

完整使用说明见插件文档 [offline-package-maven-plugin/README.md](offline-package-maven-plugin/README.md) 第 2 节
「使用说明」：接入示例（§2.2）、生成离线包（§2.3）、在离线机上构建（§2.4）、校验（§2.5）、参数（§2.6）、产物（§2.7）。

**安装程序框架**：

```xml
<dependency>
    <groupId>org.robotslacker.tools</groupId>
    <artifactId>installer-framework</artifactId>
    <version>1.1.0</version>
</dependency>
```

产品还需要 import 与框架同版本的 `vaadin-bom`。打安装包用 `<javatools>/installer-framework/pack/pack.sh`，
脚本按自身位置找模板，可以从产品目录直接调用。

完整使用说明见 [installer-framework/README.md](installer-framework/README.md)「使用说明」：建模块和依赖、写页面、
安装动作与检查、界面文字、测试、打安装包、在目标机上安装；细节在 [使用手册](installer-framework/docs/USER-GUIDE.md)，
可直接复制的示例在 [installer-framework/example](installer-framework/example/README.md)。

## 约定

- **工具之间互不依赖**，也不依赖任何使用方的模块；不要给工具 POM 加 `<parent>`。
- **版本**：每个工具独立升级版本；改了公开行为或坐标，要同步更新该工具的文档，并通知使用方修改依赖的版本号。
- **新增工具**：确认它与具体产品无关后，放在根目录下单独的子目录里，写独立 POM 和 README，再加进根 `pom.xml` 的 `<modules>` 和上面的表格。

## 许可

本仓库以 [Unlicense](UNLICENSE) 发布到公有领域。
