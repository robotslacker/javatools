# installer-framework

一个简化版的 install4j 式安装程序框架。产品开发者只写业务逻辑：列出页面、声明字段、列出安装动作和检查。框架负责其余全部工作：

- **两种运行方式，一套页面**：
  - Web 向导（Vaadin，浏览器访问，适合没有图形界面的服务器）；
  - 终端安装（`install.sh -f 响应文件`，用于批量和自动化）。
  - 页面回调在两种方式下都会执行。
- **响应文件**：向导里填写的值可以保存成 YAML，之后重放；`--print-sample` 输出带注释的样例；敏感值支持 `${env:NAME}`。
- **16 个默认页面**：
  - 欢迎、许可、说明；
  - 部署方式、集群节点；
  - 程序目录、安装类型、组件选择、数据目录、管理员账号、服务选项；
  - 自定义表单、系统检查、摘要、安装进度、完成。
- **安装动作**：复制程序文件（按组件）、模板生成配置、修改配置、执行命令、注册 systemd / WinSW 服务。自定义动作的文件操作会自动登记，失败时自动回滚。
- **安全**：
  - 修改目标机之前，先完成全部检查；
  - 失败时只撤销本次新建的内容（覆盖已有文件不会恢复旧内容），**永远不删除数据目录**；
  - 不要求 root：需要 root 的命令写进 root 脚本；
  - 敏感值不落盘。
- **集群**：通过 SSH 密钥在多台 Linux 节点上并行安装；单个节点失败只回滚该节点。
- **中文 / 英文**：Web 向导每页右上角可以切换语言，终端安装用 `--lang`。框架的全部文字都来自消息资源；产品用同样的方式（`msg(key)`、`i18n/messages*.properties`）提供自己的文字，也可以覆盖框架的文字。
- **测试工具**：`InstallerTester` 在临时目录里真实执行安装，不需要 root、虚拟机或浏览器；Windows 上另外用 `WindowsLocalInstallTest` 走真实的 `LocalTarget` / `WindowsProbe`。
- **打包**：`pack/pack.sh` + `pack.conf` 打出自带 JDK 的离线安装包；打 Windows 包时如果没有 `zip`，用 Windows 自带的 `tar.exe` 生成 zip。

## 文档

| 文档 | 读者 |
|---|---|
| [example/README.md](example/README.md) | 第一次使用：最简单的完整安装程序，复制即可开始 |
| [docs/USER-GUIDE.md](docs/USER-GUIDE.md) | 使用手册：用框架做安装程序的人（页面、字段、动作、检查、测试、打包） |
| [docs/DEV-GUIDE.md](docs/DEV-GUIDE.md) | 维护手册：继续完善框架的人（架构、数据流、扩展方法、约束、待办） |
| [docs/WINDOWS-REVIEW.md](docs/WINDOWS-REVIEW.md) | Windows 实测记录、已修问题与改进建议 |
| [docs/LINUX-REVIEW.md](docs/LINUX-REVIEW.md) | Linux（Rocky 9 / aarch64）实测记录与打包问题修复 |

## 最小示例

```java
public class HelloInstaller extends InstallerApp {
    public static void main(String[] args) { launch(HelloInstaller.class, args); }

    @Override public void configure() {
        setProductId("hello");
        setProductName("Hello Server");
        setVersion("1.0.0");
        addWelcomePage(WelcomePage.class);
        addSelectSoftwareTargetPage(HelloTargetPage.class);
        addSummaryPage(SummaryPage.class);
        addInstallPage(HelloInstallPage.class);
        addFinishPage(FinishPage.class);
    }
}

public class HelloTargetPage extends SelectSoftwareTargetPage {
    @Override public void init() { setDefaultTargetDirectory("/opt/hello"); }
}

public class HelloInstallPage extends InstallPage {
    @Override public void init() { addAction(InstallFilesAction.class); }
}
```

## 构建与测试

```bash
# javatools 仓库根目录
mvn -o test -pl installer-framework,installer-framework/example -Dvaadin.skip=true
```

## 使用说明

完整内容见 [使用手册](docs/USER-GUIDE.md)；下面是做一个安装程序的完整流程，括号里是手册对应章节。

### 1. 建模块、加依赖

最快的方式是复制 [example/](example/README.md)，改包名和产品信息。先在 javatools 仓库根目录 `mvn install`
（或 `mvn -pl installer-framework install`）把框架装到本地仓库，产品 POM 再依赖：

```xml
<dependency>
    <groupId>org.robotslacker.tools</groupId>
    <artifactId>installer-framework</artifactId>
    <version>1.1.0</version>
</dependency>
```

- 产品还要 import `vaadin-bom`，版本与本模块 `pom.xml` 的 `vaadin.version` 一致；
- 打可执行 jar 需要 `vaadin-maven-plugin`（`forceProductionBuild`）和 `spring-boot-maven-plugin`（`mainClass`、`repackage`），照抄 `example/pom.xml`；
- 只 import `org.slackerdb.installer.*`，不要用 `org.slackerdb.installer.internal.*`。包名是历史沿用的名字，框架本身不依赖、也不认识任何具体产品。

### 2. 写安装程序（§1、§2、§4、§5）

- 入口类继承 `InstallerApp`，在 `configure()` 里设置产品信息，并按顺序 `addXxxPage(...)`，调用顺序就是页面顺序；
- 页面继承框架的 16 个默认页面之一，只重载要改的方法。`init()` 只执行一次，依赖用户输入的逻辑放在 `onEnter` / `validate` / `onNext`；
- 自定义表单用 `FormPage` 声明字段（`addTextField("hello.greeting")` 等）；字段值进变量表，模板和命令里用 `${hello.greeting}` 引用。

### 3. 列出安装动作和检查（§6、§7）

- 安装动作写在安装页的 `init()` 里，按 `addAction` 顺序执行：`InstallFilesAction`（复制程序文件）、`RenderTemplateAction`（模板生成配置）、
  `EditConfigAction`（改 `key=value` 配置）、`ExecAction`（执行命令）、`ServiceAction`（注册 systemd / WinSW 服务，服务进程须前台运行）；
- 自己写的动作通过框架做文件操作，失败时自动回滚；
- 系统检查写在检查页里（磁盘、端口、内存、命令等），全部检查通过后才会修改目标机。

### 4. 界面文字（§2.5）

代码里只写 key，文字放在 `src/main/resources/i18n/messages.properties`（中文）和 `messages_en.properties`（英文）。
产品可以用同样的 key 覆盖框架自己的文字。

### 5. 测试（§9）

用 `org.slackerdb.installer.testing.InstallerTester` 在临时目录里真实执行安装，不需要 root、虚拟机或浏览器；
平台、root、端口都可以模拟。写法见 `example/src/test/.../HelloInstallerTest.java`。

### 6. 打安装包（§10）

1. `mvn package` 得到安装程序的可执行 jar；
2. 准备程序文件（`COMMON_DIST`）和每个平台的资源目录：`<RESOURCE_DIR>/<平台>/jdk`，Windows 另外要 `winsw/WinSW-x64.exe`；
3. 写 `pack.conf`（参照 `example/pack/pack.conf`，各项含义见 `pack/pack.sh` 文件头），然后：

```bash
<javatools>/installer-framework/pack/pack.sh --conf <产品>/pack/pack.conf --host linux-x64 [--targets linux-x64,linux-aarch64]
<javatools>/installer-framework/pack/pack.sh --conf <产品>/pack/pack.conf --host windows-x64
```

脚本按自身位置找模板，可以从任何目录调用。Windows 上没有 bash 时用 `pack\pack.ps1 -Conf pack.conf`（只能打 windows-x64）。
产物是自带 JDK 的离线安装包（tar.gz 或 zip），包含 `install.sh` / `install.bat`、安装程序 jar、payload 和响应文件样例。

### 7. 在目标机上安装（§3）

| 命令 | 作用 |
|---|---|
| `./install.sh` | Web 向导（默认端口 8088，监听所有网卡，没有登录保护） |
| `./install.sh --print-sample` | 输出带注释的完整响应文件样例 |
| `./install.sh -f x.yaml [--dry-run] [--yes]` | 终端安装；`--dry-run` 只校验不改动，`--yes` 对确认问题回答"是" |
| `./install.sh --lang en` | 英文界面 |
| `./install.sh --uninstall --install-dir <目录> --yes` | 卸载，默认保留数据目录；加 `--remove-data` 才删除 |

Windows 上用 `install.bat`，参数相同。退出码：0 成功，1 校验或检查失败（未改动），2 执行失败（已回滚），3 集群部分节点失败。

## 对使用方的要求

框架涉及四类机器：**构建**安装程序 jar 的机器、**打包**的机器、运行安装程序的**安装机**，以及集群模式下的**远程节点**。
下面按机器列出框架的要求；没有列出的（产品自己的 JDK、框架、运行环境等）框架不做限制。

### 安装程序模块（构建机）

| 项 | 要求 |
|---|---|
| JDK | ≥ 21（Vaadin 25 的要求）。只针对产品里的**安装程序模块**；产品本身的程序用什么 JDK 不受影响 |
| Vaadin / Spring Boot | 安装程序模块的 Vaadin、Spring Boot 版本要与框架一致（见框架 `pom.xml` 的 `vaadin.version`、`spring-boot.version`）。注意使用方父 POM 的 `dependencyManagement` / BOM 会覆盖框架带来的依赖版本，不能把它们降到框架不支持的版本。安装程序是单独的可执行 jar，不影响产品本身用的 Spring Boot / Vaadin 版本 |
| Maven | 无额外要求，满足所用插件（`vaadin-maven-plugin`、`spring-boot-maven-plugin`）的要求即可 |
| Node / npm | 构建生产包（`vaadin-maven-plugin` 的 `build-frontend`）时需要，版本由 Vaadin 决定；`PATH` 上没有合适版本时 Vaadin 会联网下载。只跑测试可以用 `-Dvaadin.skip=true` 跳过 |
| 许可 | 只用到 Vaadin 免费组件（Flow 核心组件、Aura 主题），不需要商业许可 |
| API | 只能 import `org.slackerdb.installer.*`（及 `.testing`），`internal` 包随时可能变 |

### 打包机

| 项 | 要求 |
|---|---|
| `pack.sh` | bash、tar、unzip、`sha256sum` 或 `shasum`；打 Windows 包时还要 `zip`，没有时用 Windows 10 / Server 2019+ 自带的 `tar.exe`。可以在 Linux、macOS 或 Windows（Git Bash / WSL）上为任一目标平台打包 |
| `pack.ps1` | Windows 10 / Server 2019+ 的 PowerShell 和 `tar.exe`；只能打 `windows-x64` 包，`pack.conf` 只能写单行 `KEY=value`；配置了 `HOOK` 时仍然需要 bash |
| 发布者准备的资源 | 每个目标平台的 JDK（`<RESOURCE_DIR>/<平台>/jdk`，**≥ 21**，安装程序自己用它运行），Windows 还要 WinSW（`winsw/WinSW-x64.exe`）。JDK 要与目标系统匹配，例如 musl Linux 需要 musl 版 JDK |

### 安装机（运行 `install.sh` / `install.bat` 的机器）

| 项 | 要求 |
|---|---|
| 平台 | `linux-x64`、`linux-aarch64`、`windows-x64`。macOS 等其他平台不能运行安装包 |
| Linux | bash、tar；安装程序只用包内 JDK，不需要预装 Java |
| Windows | Windows 10 / Server 2019 及以上（需要自带的 `tar.exe`）；只用包内 JDK |
| 服务注册 | Linux 需要 systemd，Windows 用包内的 WinSW；没有可用的服务托管方式时，带服务的安装在检查阶段失败 |
| 权限 | 不要求 root / 管理员。需要 root 的命令：是 root 时直接执行，有免密 `sudo -n` 时用 sudo，否则写进 root 脚本由用户事后执行 |
| Web 向导 | 用户的浏览器要能访问安装机的端口（默认 8088，可用 `--port` 修改）。向导监听所有网卡、**没有登录保护**，只应在可信网络中使用，或改用终端安装（`-f 响应文件`） |
| 浏览器 | Vaadin 支持的现代浏览器（Chrome、Edge、Firefox、Safari 的当前版本） |

### 远程节点（集群模式）

| 项 | 要求 |
|---|---|
| 平台 | 只支持 Linux。节点平台是否必须一致由产品决定：`NodesPage` 缺省要求一致，调用 `setRequireSamePlatform(false)` 后允许 `linux-x64` 与 `linux-aarch64` 混合。安装包里要有所有节点平台的 payload（`pack.sh --targets`） |
| SSH | 只用公钥认证，私钥不能带口令；不检查主机指纹；需要开启 SFTP（用于上传安装文件） |
| 命令 | `sh`、`tar`、`id`、`uname`；注册服务需要 systemd |
| 权限 | 同安装机：root、免密 sudo，或者写进 root 脚本 |
| Java | 不需要：安装程序在安装机上运行，远程节点只接收文件和执行命令 |
