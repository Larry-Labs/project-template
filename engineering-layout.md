# 工程布局参考

项目目录描述目标、决策、验证和交付。工程目录描述如何构建、运行和测试。两者可以在同一个仓库里，也可以由项目主页串起多个仓库和平台。下面的目录树给出起点，已有工程先保留实际工具链识别的根目录与配置。

## 1. 选择目录边界

### 单个 Git 仓库

适合独立应用、命令行工具、库、小型 Web 或单板固件。项目首页和开发说明可以合在根 `README.md`。需要跟着代码更新、能在同一范围内共享的资料放在 `docs/`，其他资料用已有系统入口。

```text
my-project/                         # Git 根目录，也是此例的构建根目录
├── .gitignore
├── README.md                       # 用途、安装、运行、测试和项目资料入口
├── AGENTS.md                       # AI 协作规则、工程地图和验证入口
├── task/                           # 按任务记录执行、验证和交接
├── docs/
│   ├── project/                    # 项目计划和会议
│   ├── requirements/               # 需求和约束
│   ├── design/                     # 设计、接口索引、决策记录
│   ├── verification/               # 测试策略与可共享的验证说明
│   ├── releases/                   # 发布和移交
│   └── operations/                 # 运行和维护说明
├── <工具链配置文件>                 # 例如 package.json 或 CMakeLists.txt
├── <框架原生源码和测试目录>
├── scripts/                        # 可选。维护或构建辅助脚本
└── .github/workflows/              # 可选。若使用 GitHub Actions
```

已有仓库接入时，可以沿用原有的 `docs/` 命名，在 README 和 `AGENTS.md` 中指向实际位置。若工程使用 GitHub Actions，工作流 YAML 在 Git 仓库根的 `.github/workflows/`。同仓存在多个构建根时，由工作流指定各自的工作目录。[GitHub Actions 工作流](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflows)

### 一个产品包含多个工程

适合设备、手机 App 和云端配套研发，也适合前后端分开的 Web。项目主页登记每个工程的路径、仓库、负责人和发布入口。

```text
product-workspace/                  # 项目总入口，可以是文件夹或团队空间
├── README.md
├── AGENTS.md
├── task/                           # 跨工程任务从这里进入
├── docs/                           # 产品级资料，结构同上
└── engineering/                    # 可选。需要本地聚合时再建
    ├── firmware/                   # 固件构建根
    ├── hardware/                   # 电路设计工程
    ├── mechanical/                 # 结构设计工程
    ├── desktop-tool/               # 配置、烧录或调试工具
    ├── web/                        # Web 构建根
    ├── api/                        # 服务端构建根
    └── system-tests/               # 跨工程集成或实机验证的可执行代码
```

- **放在同一个 Git 仓库（monorepo）**。适合变更经常跨工程同步、能共享访问权限且由同一团队维护的情况。每个工程有自己的构建入口。跨工程的集成测试在共同根下维护。
- **各自用独立 Git 仓库**。适合权限、团队、发版周期或供应商交付范围差别较大的情况。总入口可只保存链接。本地并排检出时，`engineering/` 作为聚合目录，各仓库独立管理，版本组合写在产品发布清单。

跨仓任务选一个能被协作者访问的维护位置，任务记录链接各仓库的 Issue、变更和验证结果。各仓库的 `AGENTS.md` 保留自己的工程规则与构建命令。

## 2. Web、后端和全栈

```text
web-product/                        # 前后端同仓的示例
├── README.md
├── apps/
│   ├── web/                        # 从这里启动前端工具链
│   └── api/                        # 从这里启动后端工具链
├── packages/                       # 可选。确有复用需求的共享库
├── contracts/                      # 可选。跨服务共享、版本化的协议定义
├── tests/e2e/                      # 可选。从浏览器或客户端验证整条链路
├── infra/                          # 可选。共同部署配置或基础设施代码
└── docs/
```

单个 Next.js 全栈应用可以直接把 Next.js 工程作为仓库根。前后端独立时，API 的单元测试和数据库迁移跟随 API 工程，前端组件测试跟随前端，跨两者的登录、支付或其他业务流程测试放在共用集成测试处。协议文件由实际维护它的一侧持有，跨团队共管时可放共同的 `contracts/`。

| 技术栈 | 构建根内常见路径 |
| --- | --- |
| Next.js | 根 `package.json`、`next.config.*`（有定制时）、`public/`（有静态资源时）。App Router 选 `app/` 或 `src/app/`。Pages Router 使用自己的 `pages/` 布局。[Next.js](https://nextjs.org/docs/app/getting-started/project-structure) |
| Vite + React / Vue / Svelte | 根 `index.html` 是默认应用入口之一，应用源码按所选脚手架放置，常见为 `src/`。配置、静态资源和测试按实际工具链增加。[Vite](https://vite.dev/guide/) |
| Java + Maven | `pom.xml`、`src/main/java/`、`src/main/resources/`、`src/test/java/`。Spring Boot 项目通常把主应用类放在业务包之上的根包。[Maven](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html) · [Spring Boot](https://docs.spring.io/spring-boot/reference/using/structuring-your-code.html) |
| Python 服务或可安装库 | 以 `pyproject.toml` 为配置入口，`src/<包名>/` 和直接在根目录下放包都是可用布局。测试可在 `tests/`。采用 `src` 布局时，用安装后的包做开发和测试。[Python Packaging](https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/) |
| Go 服务或命令行 | 模块根 `go.mod`。小项目可以从根 `main.go` 起步，多个可执行入口常放 `cmd/<命令名>/`，内部包可放 `internal/`，单元测试通常同包放 `*_test.go`。[Go](https://go.dev/doc/modules/layout) |

以 Next.js App Router 和独立后端为例，可以在 `apps/` 下这样展开。后端目录名称以实际框架和迁移工具为准。

```text
apps/
├── web/
│   ├── package.json
│   ├── public/                     # 静态资源
│   └── src/
│       ├── app/                    # 路由、页面和布局
│       ├── features/               # 按业务组织的功能代码
│       ├── components/             # 跨功能复用的 UI
│       └── lib/                    # 前端通用逻辑和服务调用
└── api/
    ├── <后端构建或依赖配置>
    ├── <应用源码目录>              # API、业务逻辑和持久化代码
    ├── <迁移工具约定路径>          # 数据库结构变更和相应代码一起审查
    └── <框架约定的测试路径>
```

发布 Web 项目时，记录前端制品、API 镜像或包、迁移批次和对应的端到端测试报告。分别发版时，写清楚允许搭配的版本和迁移执行顺序。

## 3. 嵌入式和软硬件联合研发

```text
engineering/
├── hardware/
│   ├── controller/                 # 主板原生 EDA 工程和工程依赖
│   ├── io-board/                   # 独立子板原生 EDA 工程
│   └── libraries/                  # 项目专用符号、封装和模型，按实际工具配置
├── mechanical/                     # 外壳、结构图和装配源文件
├── firmware/                       # 选用下面一种工具链布局
├── host-tools/                     # 校准、烧录、调试、生产测试工具
└── system-tests/
    ├── fixtures/                   # 测试夹具配置与可共享用例数据
    └── hil/                        # 连接实物硬件的自动化测试代码
```

固件可以按需在工具链允许的源码位置拆 `app/`（产品功能）、`drivers/`（设备驱动）、`protocols/`（通信）、`bsp/`（板级初始化或适配）。只有独立构建或升级需求时再拆出 `bootloader/` 工程，并在交付清单记录引导程序和应用固件的组合。

| 工具链 | 保留的原生工程骨架 |
| --- | --- |
| STM32CubeMX / STM32CubeIDE | 保留 `.ioc` 和目标 IDE、CMake 或 Makefile 生成的布局。`Core/`、`Drivers/` 等以实际生成结果为准。说明用哪个工具版本重新生成，以及自编代码放在哪些文件。[ST](https://wiki.st.com/stm32mcu/wiki/Getting_started_with_STM32Cube_MCU_Package) |
| ESP-IDF | 固件根 `CMakeLists.txt`，通常有 `main/`，复用模块可放 `components/`。按项目需要保留 `sdkconfig.defaults` 等配置输入和依赖锁定信息。[ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-guides/build-system.html) |
| Zephyr | 应用根 `CMakeLists.txt`、通常用 `prj.conf` 配置功能，源码常在 `src/`。板型差异按需通过 overlay 和板级配置表达。采用 west 管理多仓时，按实际项目的 manifest 安排版本和位置。[Zephyr](https://docs.zephyrproject.org/latest/develop/application/index.html) |
| PlatformIO | 固件根 `platformio.ini`。默认约定包括 `src/`、`include/`、`lib/`、`test/`，按实际配置为准。[PlatformIO](https://docs.platformio.org/en/latest/core/userguide/project/cmd_init.html) |
| 嵌入式 Linux / Yocto | 板级支持包（BSP）、镜像、配方和配置按工具链分层。自有 `meta-*` 层维护自己的配方与配置，通过清单或工程文档记录上游层版本和构建入口。[Yocto Layers](https://docs.yoctoproject.org/dev/dev-manual/layers.html) |

**硬件文件按板卡和实际 EDA 工程归属。** 例如 KiCad 的 `.kicad_pro`、`.kicad_sch`、`.kicad_pcb` 和工程依赖一起维护。使用 Altium 或嘉立创 EDA 时沿用工具原生的工程与库引用方式。正式投产时，根据工厂需要整理 Gerber 或其他制造格式、钻孔、物料清单（BOM）、贴装坐标和装配说明。验证按样机阶段和板卡版本记录，正式版本以 `docs/releases/` 中的发布清单为入口。[KiCad 文件说明](https://docs.kicad.org/9.0/en/kicad/kicad.html#kicad-files-and-folders) · [NASA 系统工程手册](https://science.nasa.gov/wp-content/uploads/2023/04/nasa_systems_engineering_handbook_0.pdf)

例如一块控制板从样机做到试产，`docs/requirements/` 记录电气与环境要求，`docs/design/` 链接板卡、结构和固件工程，`docs/verification/` 保存首次上电、接口联调、环境试验和复验结论。`docs/releases/` 对同一试产批次登记板卡修订版、物料清单、生产包、烧录配置、固件版本和测试报告。需要长期拿到的波形、台架日志或照片随报告链接保存。

## 4. 其他主流工程

| 类型 | 常见工程入口和资料位置 |
| --- | --- |
| C / C++ | `CMakeLists.txt`，可选共享的 `CMakePresets.json`。源码、公开头文件和测试可按项目组织在 `src/`、`include/`、`tests/`。工具链文件可放 `cmake/` 并从配置中引用。[CMake Presets](https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html) |
| Rust 库、服务或 CLI | `Cargo.toml`，典型入口是 `src/lib.rs` 或 `src/main.rs`，可选 `tests/` 和 `examples/`。[Cargo](https://doc.rust-lang.org/cargo/guide/project-layout.html) |
| .NET 服务或桌面 | 从工程的 `.csproj` 或解决方案文件进入。项目较多时可按团队惯例在 `src/` 和 `tests/` 下组织项目并加入解决方案。[.NET CLI](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-sln) |
| Android | 保留 Gradle 项目与模块结构。典型 `app/src/main/` 包含应用源码、资源和 Manifest，`app/src/test/` 与 `app/src/androidTest/` 分别存放相应测试。[Android](https://developer.android.com/build/android-build-structure) |
| iOS / Flutter | 原生 iOS 保留 Xcode 生成的项目、工作区和目标配置。Flutter 从 `flutter create` 生成的根开始，保留各目标平台工程，并按生成结果组织 Dart 源码与测试。[Xcode](https://developer.apple.com/documentation/xcode/creating-an-xcode-project-for-an-app) · [Flutter CLI](https://docs.flutter.dev/reference/flutter-cli) |
| 数据 / ML | 按需设 `src/`、`notebooks/`、`pipelines/`、`tests/`，把数据集和模型大文件存到对应存储。每次拟发布结果记录数据版本、训练配置、代码版本、实验记录和模型制品。 |
| 基础设施 / 多环境 | 每个服务维护自己的部署输入，团队共用基础设施可以独立成仓。可按工具和职责安排 `modules/`、`environments/`。`docs/operations/` 记录环境入口、监控、故障处理和恢复方法。 |

## 5. 接入已有工程时的检查

1. 从现有工程确认 Git 根、实际构建目录和工具链版本，把构建、运行、测试、烧录等命令写在工程 README。
2. 把需要一起修改和审查的源码、迁移、协议、测试脚本放在相应工程中，项目模板记录查找入口。分别按工具链管理应提交的生成文件和可以重建的缓存。
3. 项目资料共享前，检查目录和工程仓库访问范围。真实环境变量、签名密钥、生产数据和个人数据使用公司指定位置。
4. 接入若涉及移动实际工程，从新路径执行一次构建、测试和相关打包。软硬件项目还要检查 EDA 依赖解析、生成工具路径和烧录入口。
