# UI/API自动化测试框架（通用版/企业级）

> 企业级自动化测试通用框架，该框架适用绝大部分企业，已经非常完善，该框架采用 Java 语言，集成 Selenium 4、Cucumber、TestNG、RestAssured、UI + API 混合测试、PO + BDD 分层架构、YAML 元素库、 Mock、流量录制回放、 DDT 数据驱动、重试机制、跨浏览器并发线程隔离，driver线程分配独立账号，context线程安全、token/cookie注入、故障注入、数据加解密、 Allure + ExtentReports 双报告、Selenium Grid + Docker + K8s 分布式并发执行、CI/CD（Jenkins/GitHub/GitLab CI）持续集成与交付
---

## 下载源码
[GitHub源码地址](https://github.com/junbingliu007/UI-API-AutoTest-Pro.git)

## 摘要

`src/main` 为纯通用框架层（零业务耦合），`src/test` 承载所有被测系统特定代码。

**核心能力**：

- **稳定性**：StaleElement 自动重试、SmartWait（FluentWait）、EAGER 页面加载策略、失败自动重试（AtomicInteger 线程安全）
- **可维护性**：YAML 元素仓库（不改 Java 代码即可更新定位器）、Page Object Model、不可变配置 POJO + `extra()` 动态 Map
- **可观测性**：双报告体系（Allure 步骤树 + ExtentReports 自包含 HTML）、Allure 历史趋势与 12 类缺陷分类、截图/视频
- **数据驱动**：Excel / CSV / JSON / Faker 四种数据源，DataProvider 中心化管理
- **效率**：RestAssured API 登录（UI 前置耗时降低 80%）、跨浏览器并发（ThreadLocal Driver）、CI 全自动
- **扩展性**：三层自定义异常体系、FailureHandling 策略枚举、软断言块、LocalStorage/Cookie/JWT 工具
- **测试金字塔**：UI 测试 + API 测试 + WireMock Stub 故障注入 + WireMock 录制回放 + BDD Cucumber 五层完整覆盖

**被测系统**：

| 站点 | 类型 | 说明 |
|------|------|------|
| https://mall.opencart.cn | 用户购物前端 | OpenCart 4.6 中文专业版 |
| https://seller.opencart.cn | 多商户卖家中心 | OpenCart 4.3 国际专业版 |
| https://dummyjson.com | 公开 REST API | Auth / Products / Cart / Users 四模块 |

**当前覆盖**：Mall 16 个测试类 / Seller 2 个测试类 / DummyJson 6 个 API 测试类 / WireMock 1 个测试类（5 用例，STUB/RECORD/PLAYBACK/OFF 四模式），共 **135** 个 TestNG 用例；另有 BDD Cucumber 层：5 个 feature 文件 / 17 个场景。

---

## 目录

1. [技术栈](#1-技术栈)
2. [核心特性](#2-核心特性)
3. [工程结构](#3-工程结构)
4. [快速开始](#4-快速开始)
5. [配置说明](#5-配置说明)
6. [测试套件](#6-测试套件)
7. [用例覆盖](#7-用例覆盖)
8. [Page Object 规范](#8-page-object-规范)
9. [编写新用例](#9-编写新用例)
10. [数据驱动](#10-数据驱动)
11. [断言体系](#11-断言体系)
12. [BDD Cucumber 层](#12-bdd-cucumber-层)
13. [API 测试层](#13-api-测试层)
14. [上下文与状态管理](#14-上下文与状态管理)
15. [Mock 测试层](#15-mock-测试层)
16. [报告体系](#16-报告体系)
17. [CI/CD](#17-cicd)
18. [设计原则](#18-设计原则)
19. [许可证](#19-许可证)

---

## 1. 技术栈

| 类别 | 依赖 | 版本 |
|------|------|------|
| 语言 / 构建 | Java / Maven | 17 / 3.8+ |
| 浏览器自动化 | Selenium WebDriver | 4.39.0 |
| 测试框架 | TestNG | 7.11.0 |
| BDD 框架 | Cucumber 7 (cucumber-testng) | 7.22.0 |
| API 测试 | REST-assured + json-schema-validator | 5.5.0 |
| Mock 服务（Stub + 录制回放） | WireMock | 3.10.0 |
| 报告（步骤树） | Allure Framework | 2.29 |
| 报告（HTML 自包含） | ExtentReports | 5.1 |
| 日志 | Log4j2 + SLF4J | 2.24 / 2.0 |
| Excel 解析 | Apache POI | 5.3 |
| JSON 解析 | Jackson / JsonPath | 2.18 / 2.9 |
| YAML 解析 | SnakeYAML | 2.3 |
| 视觉对比 | aShot | 1.5.4 |
| 随机数据 | DataFaker | 2.5 |
| OCR 验证码 | Tess4J | 5.11.0 |
| 数据库 | MySQL Connector/J | 9.1 |
| 通知 | JavaMail | 1.6 |
| 视频录制 | Monte Screen Recorder | 0.7.7 |

---

## 2. 核心特性

### 2.1 稳定性保障

| 特性 | 实现位置 | 说明 |
|------|----------|------|
| StaleElement 自动重试 | `BasePage.visible/clickable/allVisible` | 三种重试入口：只读操作用 `visible`，写操作用 `clickable`，多元素用 `allVisible`；重试次数通过 `ELEMENT_RETRY_COUNT` 配置 |
| SmartWait（FluentWait） | `utils/SmartWait.java` | 框架唯一等待入口，封装 `FluentWait<WebDriver>`，polling 500ms，显式忽略 `NoSuchElement` + `StaleElement`（FluentWait 本身不默认忽略任何异常）；|
| 显式等待统一封装 | `BasePage.visible/isVisible/isInvisible/hasText` | 底层均调用 SmartWait，消除硬编码 `Thread.sleep` |
| EAGER 页面加载策略 | `BrowserFactory` / `Config.pageLoadStrategy` | DOM Ready 即继续，不等图片/字体，重页面测速提升 30%+ |
| 失败自动重试 | `RetryAnalyzer`（AtomicInteger）+ `AnnotationTransformer` | 全局注入，重试次数可配，并发场景线程安全 |
| 驱动 ThreadLocal 隔离 | `DriverManager` | 并发场景每线程独立 WebDriver，彻底消除线程串扰 |
| 跨步骤上下文隔离 | `context/TestContext` | `ThreadLocal<Map>` 存储流程链步骤间传递的数据（productId / token 等）；`put/get/has/clear` API；`@AfterClass` 统一清理，`parallel="classes"` 下安全 |
| 账号池隔离 | `context/AccountPool` | 并行线程各持独立测试账号，避免购物车/登录态互污；`ConcurrentLinkedQueue` 池 + `ThreadLocal` 持有，`acquire/release/releaseAll` API，账号不足立即抛明确错误 |
| JWT token 缓存 | `utils/JwtTokenManager` | 缓存已登录 token，过期前复用，过期后惰性清除触发重新登录；`store/get/isValid/bearerHeader` API，减少重复登录开销 |

### 2.2 可维护性 / 可扩展性

| 特性 | 实现位置 | 说明 |
|------|----------|------|
| YAML 元素仓库 | `locators/LocatorRepository.java` + `*.yaml` | UI 改版只改 YAML 不动 Java；`@PageNamespace("opencart/mall/login")` 注解绑定命名空间，`loc("BTN_LOGIN")` 零拼接直接引用；`ConcurrentHashMap` 双级缓存，并发安全 |
| 不可变配置 POJO | `config/Config.java` | 所有配置在构造时一次性读入 final 字段；`extra(key)` 动态 Map 读取业务配置；三级覆盖（环境变量 → properties → 默认值） |
| 三层自定义异常 | `exceptions/` | `FrameworkException`（根）→ `ElementInteractionException`、`InvalidConfigException`、`PageNotLoadedException`、`HeadlessNotSupportedException`、`InvalidPathException`、`TargetNotValidException` |
| FailureHandling 枚举 | `enums/FailureHandling.java` | `STOP_ON_FAILURE / CONTINUE_ON_FAILURE / OPTIONAL`，断言方法按策略决定 fail/log/skip |
| 集中常量管理 | `constants/AppConstants.java`（src/test） | URL 片段、页面标题、超时、测试数据路径，消除魔法字符串 |
| POJO 数据模型 | `models/LoginCredential`、`SearchKeyword` | 比 `Map<String,String>` 更类型安全，重构时编译期提示 |

### 2.3 数据驱动

| 特性 | 实现位置 | 说明 |
|------|----------|------|
| Excel 数据驱动 | `helpers/ExcelHelpers.java` | Apache POI 读取 xlsx，支持多 Sheet，返回 `List<Map<String,String>>` |
| CSV 数据驱动 | `helpers/CsvHelpers.java` | 轻量读取，第一行为表头，直接转 TestNG DataProvider |
| JSON 数据驱动 | `helpers/JsonHelpers.java` | Jackson + JsonPath，支持路径查询，`readTree` 结果缓存 |
| 随机数据生成 | `helpers/FakerHelper.java` | DataFaker 双 Locale（中文/英文），提供姓名/手机/地址/邮箱/密码 |
| 数据库查询 | `helpers/DatabaseHelpers.java` | MySQL JDBC 封装，ThreadLocal Connection，并发安全 |
| 集中 DataProvider | `dataprovider/DataProviders.java` | Mall/Seller CSV+Excel+JSON DataProvider 统一注册，测试类通过 `dataProviderClass` 引用，DRY |

### 2.4 报告与可观测性

| 特性 | 实现位置 | 说明 |
|------|----------|------|
| 双报告体系 | `reports/AllureManager.java` + `reports/ExtentReportManager.java` | Allure 步骤树（交互式 + 趋势图）；ExtentReports（HTML 自包含，可邮件发送） |
| Allure 缺陷分类 | `allure/categories.json`（12 类） | Element Not Found / Timeout / Config Error 等，自动归类失败原因 |
| Allure 历史趋势 | CI artifact 跨构建保留 `history/` | 每次 CI 展示通过率走势，稳定性一目了然 |
| 动态 systemInfo | `AllureManager` / `ExtentReportManager` | 自动读取 config 中所有 `URL_` 前缀键写入报告环境信息，无硬编码 |
| 自定义注解元数据 | `@FrameworkAnnotation(author, category)` | `author` + `category` 自动写入两套报告，支持按作者/分类筛选 |
| 截图策略 4 档 | `TestListener` + `ScreenshotUtils` | 通过/失败/跳过/全步骤，通过 config 按需开关 |
| 视频录制 | `helpers/ScreenRecorderHelpers.java` | 每用例独立录制，Headless 环境自动跳过 |
| 报告压缩归档 | `utils/ZipUtils.java` | Suite 结束后自动打包 exports 目录 |

### 2.5 API / UI 混合测试

```
RestAssured POST /index.php?route=account/login
    → 解析 302 响应取 Session Cookie
    → WebDriver.manage().addCookie(...)
    → driver.navigate().refresh()
```

`InjectCookiesBaseUiTest.loginViaApiThenInjectCookies()` 一行代码完成 API 登录注入，登录前置耗时从 **~8s → ~1.5s**，CI 总时长降低约 80%。登录失败自动返回 `false`，调用方可回退到 UI 登录。

### 2.6 执行控制

| 特性 | 实现位置 | 说明 |
|------|----------|------|
| 多浏览器支持 | `BrowserFactory` Enum | Chrome / Edge / Firefox / Safari；Options 统一在 `BrowserOptions.java` 管理 |
| 本地 / 远程切换 | `TargetFactory` | `TARGET=remote` 自动连接 Selenium Grid，支持并发分布式执行 |
| 跨浏览器并发 | `SuiteUiParallel.xml`（`parallel="tests"`） | Chrome + Firefox + Edge 三浏览器同时跑，ThreadLocal 保证独立性 |
| 配置三级覆盖 | `Config.get()` | 环境变量 → `.properties` → 默认值，CI Secret 无缝注入 |
| 邮件通知 | `notifications/EmailNotifier.java` | Suite 结束后发送 HTML 摘要，默认关闭，按需开启 |

### 2.7 工具类体系

**通用工具（src/main）：**

| 工具类 | 能力 |
|--------|------|
| `utils/SmartWait.java` | FluentWait 封装，11 个语义化等待快捷方法 |
| `utils/StorageUtils.java` | LocalStorage / SessionStorage 全 API（getItem/setItem/removeItem/clear/size） |
| `utils/DateUtils.java` | 统一时间戳格式（getCurrentDate/DateTime/Custom） |
| `utils/BrowserInfoUtils.java` | 浏览器信息 + OS 探测（isWindows/isMac/isUnix） |
| `utils/DecodeUtils.java` | Base64 编解码、URL encode/decode |
| `utils/ScreenshotUtils.java` | 截图 + 时间戳命名 |
| `utils/ZipUtils.java` | 目录压缩归档 |
| `utils/LogUtils.java` | SLF4J + Log4j2 封装，统一日志格式 |
| `utils/CryptoHelper.java` | AES-ECB-PKCS5 加解密 / RSA-PKCS1v1.5 加解密 / SHA256withRSA 签名验签；纯 JDK 17 实现，无额外依赖 |
| `utils/JwtTokenManager.java` | JWT token 缓存（`ConcurrentHashMap`）；自动解析 `exp` 字段判断过期，惰性清除；`bearerHeader(key)` 直接生成请求头 |

---

## 3. 工程结构

```
java-automation-framework/
├── .github/workflows/maven.yml              # CI：测试 → Allure 报告 → GitHub Pages
├── docs/
│   ├── IMPROVEMENT_LOG.md                   # 工程改进记录（多轮优化 backlog）
│   ├── FRAMEWORK_ARCH.md                    # 框架架构说明（分层、模块依赖、并发设计）
│   ├── PAGE_OBJECT_GUIDE.md                 # Page Object 开发指南（BasePage + YAML 定位器）
│   ├── ASSERTION_GUIDE.md                   # 断言使用指南（硬断言/软断言/FailureHandling）
│   ├── REPORT_GUIDE.md                      # 测试报告使用指南（Allure + ExtentReports）
│   ├── UTILS_GUIDE.md                       # 工具类参考手册
│   ├── DATA_DRIVEN_GUIDE.md                 # 数据驱动测试指南（CSV/Excel/JSON/Faker）
│   ├── BDD_GUIDE.md                         # BDD Cucumber 使用说明
│   ├── WIREMOCK_GUIDE.md                    # WireMock 使用指南（Stub + 录制回放）
│   ├── CONTEXT_GUIDE.md                     # 测试上下文管理指南（TestContext / AccountPool / JwtTokenManager）
│   └── CI_GUIDE.md                          # GitHub Actions CI/CD 操作指引
├── pom.xml
└── src/
    ├── main/java/com/automation/            # 框架层（零业务耦合）
    │   ├── annotations/FrameworkAnnotation.java
    │   ├── api/ApiSpecFactory.java           # RestAssured 通用 Spec 工厂（json / urlEncoded / wiremock）
    │   ├── pages/
    │   │   ├── BasePage.java                 # 核心基类（visible/clickable/allVisible 三重试入口）
    │   │   └── PageNamespace.java            # @PageNamespace 注解，绑定 YAML 命名空间
    │   ├── assertions/AssertHelper.java      # 硬断言 / 软断言 / FailureHandling 三策略
    │   ├── config/
    │   │   ├── Config.java                   # 不可变配置 POJO + extra() 动态 Map
    │   │   └── ConfigLoader.java             # 双重检查单例加载器
    │   ├── context/
    │   │   ├── TestContext.java              # 线程局部测试上下文
    │   │   └── AccountPool.java             # 并行账号池（ConcurrentLinkedQueue + ThreadLocal）
    │   ├── driver/
    │   │   ├── BrowserFactory.java           # 浏览器 Enum + Driver 构建
    │   │   ├── BrowserOptions.java           # Chrome/Edge/Firefox Options 集中管理
    │   │   ├── DriverManager.java            # ThreadLocal<WebDriver>，并发安全
    │   │   └── TargetFactory.java            # local / remote Grid 切换
    │   ├── enums/
    │   │   ├── AuthorType.java
    │   │   ├── CategoryType.java             # SMOKE / REGRESSION
    │   │   └── FailureHandling.java          # STOP_ON_FAILURE / CONTINUE / OPTIONAL
    │   ├── exceptions/                       # 7 种自定义异常（FrameworkException 为根）
    │   ├── helpers/                          # Excel / CSV / JSON / Faker / DB / 录屏
    │   ├── listeners/
    │   │   ├── AnnotationTransformer.java
    │   │   ├── RetryAnalyzer.java            # AtomicInteger 线程安全重试
    │   │   └── TestListener.java             # 完整生命周期：截图 / 报告 / 通知
    │   ├── locators/LocatorRepository.java   # YAML 元素仓库（ConcurrentHashMap 缓存）
    │   ├── network/NetworkInterceptor.java   # CDP 网络拦截/Mock（Chrome DevTools）
    │   ├── notifications/EmailNotifier.java
    │   ├── pages/BasePage.java               # visible/clickable/allVisible 重试模板 + 全套交互封装
    │   ├── reports/
    │   │   ├── AllureManager.java            # 环境信息 + categories.json + 截图附件
    │   │   └── ExtentReportManager.java
    │   ├── utils/                            # SmartWait / StorageUtils / DateUtils /
    │   │   │                                 # BrowserInfoUtils / DecodeUtils /
    │   │   │                                 # ElTableHelper / CaptchaHelper /
    │   │   │                                 # IframeUtils / JwtTokenManager /
    │   │   │                                 # TreeMenuUtils / FileUploadHelper /
    │   │   │                                 # FileDownloadHelper / DictSelectHelper /
    │   │   │                                 # LogUtils / ZipUtils /
    │   │   └──                               # CryptoHelper（AES/RSA/SHA256withRSA）
    │   └── visual/VisualAssert.java          # aShot 像素对比视觉回归
    └── test/
        ├── java/com/automation/
        │   ├── base/                         # 测试基类
        │   │   ├── BaseUiTest.java           # UI 测试基类（navigateTo/getPageTitle 等）
        │   │   ├── BaseApiTest.java          # 纯 API 测试基类（不启 WebDriver）
        │   │   ├── BaseMockTest.java         # WireMock 统一基类（STUB/RECORD/PLAYBACK/OFF 四模式）
        │   │   └── InjectCookiesBaseUiTest.java   # Mall Cookie 注入登录态基类（@BeforeMethod 自动注入）
        │   ├── bdd/
        │   │   ├── runner/CucumberRunner.java
        │   │   └── steps/
        │   │       ├── CucumberHooks.java
        │   │       ├── opencart/mall/        # ScenarioContext + 4 个 Steps 类
        │   │       └── opencart/seller/      # ScenarioContext + 2 个 Steps 类
        │   ├── mock/                         # WireMock（test scope 依赖）
        │   │   ├── MockManager.java          # WireMock 生命周期管理（STUB/RECORD/PLAYBACK/OFF 四模式）
        │   │   └── stubs/dummyjson/
        │   │       └── AuthProductCartStubs.java  # DummyJson Stub 注册工厂
        │   ├── pages/
        │   │   └── opencart/
        │   │       ├── OpenCartBasePage.java # 中间层：openMall() / openSeller() 路由封装
        │   │       ├── mall/                 # 16 个 Mall Page Object
        │   │       └── seller/               # 6 个 Seller Page Object
        │   ├── support/
        │   │   ├── api/opencart/ApiClient.java          # Cookie 登录客户端
        │   │   ├── constants/AppConstants.java
        │   │   ├── dataprovider/DataProviders.java
        │   │   └── model/
        │   │       ├── LoginCredential.java
        │   │       └── SearchKeyword.java
        │   └── testcases/
        │       ├── api/dummyjson/            # 6 个 DummyJson API 测试类
        │       │   ├── AuthTest.java                 # 认证模块（7 用例）
        │       │   ├── ProductTest.java              # 商品模块（6 用例）
        │       │   ├── CartTest.java                 # 购物车模块（4 用例）
        │       │   ├── DummyJsonUserTest.java         # 用户模块（4 用例）
        │       │   ├── AuthFlowTest.java              # Token 全生命周期链路（4 用例，ITestContext 传递）
        │       │   └── CartFlowTest.java              # 购物车 CRUD 链路（4 用例，ITestContext 传递）
        │       ├── mock/
        │       │   └── dummyjson/
        │       │       └── AuthProductCartTest.java  # WireMock 四模式测试（5 用例）
        │       └── ui/opencart/
        │           ├── mall/                 # 16 个 Mall UI 测试类（含链路测试）
        │           └── seller/               # 2 个 Seller UI 测试类
        └── resources/
            ├── __files/stubs/dummyjson/      # WireMock Stub 响应体 JSON 文件
            ├── allure/categories.json        # 12 类 Allure 缺陷分类
            ├── config/
            │   ├── config.properties         # 本地配置（已加入 .gitignore）
            │   └── config.properties.template
            ├── recordings/                   # WireMock 录制文件（git 管理，playback 加载）
            │   └── dummyjson/mappings/
            ├── features/                     # BDD Gherkin 用例
            │   ├── opencart/mall/            # login / search / product
            │   └── opencart/seller/          # login / account
            ├── locators/                     # YAML 元素仓库
            │   ├── opencart/mall/            # 15 个 YAML
            │   └── opencart/seller/          # 4 个 YAML
            ├── schemas/                      # JSON Schema（API 响应结构校验）
            │   └── dummyjson/
            │       ├── login.json
            │       ├── products.json
            │       ├── product-detail.json
            │       ├── cart.json
            │       └── user.json
            ├── suites/
            │   ├── SuiteAll.xml              # 全站全量
            │   ├── SuiteSmoke.xml            # 全站冒烟（SMOKE 组）
            │   ├── SuiteUiParallel.xml          # 跨浏览器并发
            │   ├── opencart/
            │   │   ├── SuiteCucumber.xml     # BDD 独立套件
            │   │   ├── mall/                 # SuiteMall / SuiteMallSmoke / SuiteMallRegression
            │   │   └── seller/               # SuiteSeller / SuiteSellerSmoke / SuiteSellerRegression
            │   └── dummyjson/
            │       ├── SuiteApi.xml          # DummyJson API 全量套件
            │       └── SuiteMock.xml        # WireMock 四模式套件（stub/record/playback/off）
            ├── testdata/
            │   ├── opencart/mall/            # login_invalid.csv / login.xlsx / products.xlsx / data.json
            │   └── opencart/seller/          # login_invalid.csv / login.xlsx
            └── visual-baselines/             # aShot 视觉基准截图
```

---

## 4. 快速开始

### 4.1 环境要求

- JDK 17+
- Maven 3.8+
- Chrome / Edge / Firefox（WebDriver Manager 自动下载匹配驱动，无需手动安装）
- Allure CLI（可选，本地查看 Allure 报告）：`brew install allure`

### 4.2 配置账号

```bash
cp src/test/resources/config/config.properties.template \
   src/test/resources/config/config.properties
```

编辑 `config.properties`，填写被测账号：

```properties
# OpenCart
MALL_TEST_EMAIL      = your_email@example.com
MALL_TEST_PASSWORD   = your_password
SELLER_TEST_ACCOUNT  = your_seller_account
SELLER_TEST_PASSWORD = your_seller_password
```

> 未填写账号时，登录成功类用例自动 `Skip`，其余用例（无效账号验证、搜索等）正常执行。

### 4.3 安装依赖

```bash
mvn clean install -DskipTests
```

### 4.4 运行测试

```bash
# 全站全量套件
mvn clean test

# 全站冒烟（仅 SMOKE 组，约 1~2 分钟）
mvn clean test -Dsuite.xml=src/test/resources/suites/SuiteSmoke.xml

# Mall 单站冒烟
mvn clean test -Dsuite.xml=src/test/resources/suites/opencart/mall/SuiteMallSmoke.xml

# Mall 单站回归
mvn clean test -Dsuite.xml=src/test/resources/suites/opencart/mall/SuiteMallRegression.xml

# Seller 单站全量
mvn clean test -Dsuite.xml=src/test/resources/suites/opencart/seller/SuiteSeller.xml

# DummyJson API 测试（全量）
mvn clean test -Dsuite.xml=src/test/resources/suites/dummyjson/SuiteApi.xml

# WireMock 四模式测试
mvn clean test -Dsuite.xml=src/test/resources/suites/dummyjson/SuiteMock.xml

# BDD Cucumber 套件
mvn clean test -Dsuite.xml=src/test/resources/suites/opencart/SuiteCucumber.xml

# 跨浏览器并发（Chrome + Firefox + Edge 同时跑）
mvn clean test -Dsuite.xml=src/test/resources/suites/SuiteUiParallel.xml

# 无头模式
mvn clean test -DHEADLESS=true

# 指定浏览器
mvn clean test -DBROWSER=firefox

# CI 常用（Smoke + 无头）
mvn clean test -Dsuite.xml=src/test/resources/suites/SuiteSmoke.xml -DHEADLESS=true
```

### 4.5 查看报告

```bash
# ExtentReport（HTML 自包含，可直接发送查看）
open exports/ExtentReports/ExtentReports.html

# Allure 本地服务（实时交互报告）
mvn allure:report
allure serve target/allure-results
```

---

## 5. 配置说明

主配置文件：`src/test/resources/config/config.properties`

> 所有配置项均支持**环境变量覆盖**：`System.getenv(key)` → properties → 默认值。

### 5.1 运行控制

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `TARGET` | `local` | `local` / `remote`（Selenium Grid） |
| `BROWSER` | `chrome` | `chrome` / `edge` / `firefox` / `safari` |
| `HEADLESS` | `false` | 无头模式，CI 建议 `true` |
| `PAGE_LOAD_STRATEGY` | `EAGER` | `EAGER` / `NORMAL` / `NONE` |
| `ELEMENT_RETRY_COUNT` | `3` | StaleElement 最大重试次数 |
| `RETRY_TEST_FAIL` | `1` | 用例失败最大重试次数（0=不重试） |
| `REMOTE_URL` / `REMOTE_PORT` | `localhost` / `4444` | Grid 地址（TARGET=remote 时生效） |

### 5.2 被测系统 URL

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `URL_MALL` | `https://mall.opencart.cn` | OpenCart Mall 站 |
| `URL_SELLER` | `https://seller.opencart.cn` | OpenCart Seller 站 |

### 5.3 等待时间（秒）

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `WAIT_EXPLICIT` | `30` | SmartWait 默认超时（框架唯一等待超时，隐式等待已移除） |

### 5.4 截图与录制

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `SCREENSHOT_PASSED_TCS` | `no` | 通过时截图 |
| `SCREENSHOT_FAILED_TCS` | `yes` | 失败时截图（建议保持开启） |
| `SCREENSHOT_SKIPPED_TCS` | `no` | 跳过时截图 |
| `SCREENSHOT_ALL_STEPS` | `no` | 每个 Allure Step 截图 |
| `VIDEO_RECORD` | `no` | 视频录制，Headless 自动跳过 |

### 5.5 测试账号

```properties
# 单账号（兼容旧格式，单线程场景直接使用）
MALL_TEST_EMAIL      = buyer@example.com
MALL_TEST_PASSWORD   = password
SELLER_TEST_ACCOUNT  = seller_account
SELLER_TEST_PASSWORD = password

# 账号池（并行测试推荐，格式：user1:pwd1,user2:pwd2，数量 >= thread-count）
MALL_TEST_ACCOUNTS    = user1@test.com:pwd1,user2@test.com:pwd2,user3@test.com:pwd3
SELLER_TEST_ACCOUNTS  = seller1:pwd1,seller2:pwd2,seller3:pwd3
```

> 配置了 `*_TEST_ACCOUNTS` 时，`AccountPool` 优先使用账号池；未配置时自动降级读取旧单账号 key，存量代码零改动。

### 5.6 WireMock 录制回放

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `MOCK_SERVER_MODE` | `playback` | `record`（录制）/ `playback`（回放）/ `off`（直连） |
| `MOCK_SERVER_EXPECTATIONS_DIR` | `src/test/resources/recordings` | 录制文件根目录 |

**三种模式说明：**
- `record`：启动 WireMock 代理，转发到真实服务器并持久化 mapping 文件到 `recordings/{systemName}/mappings/`
- `playback`：加载录制文件，完全离线运行，延迟 <5ms，CI 默认使用此模式
- `off`：跳过 WireMock，测试直连真实服务器

详见 [`docs/WIREMOCK_GUIDE.md`](docs/WIREMOCK_GUIDE.md)。

### 5.7 邮件通知（默认关闭）

```properties
SEND_EMAIL_TO_USERS = no
EMAIL_HOST          = 发件箱服务器地址
EMAIL_PORT          = 发件箱服务器端口号
EMAIL_USERNAME      = 发件箱账号
EMAIL_PASSWORD      = 发件箱应用密码（非登陆密码）
EMAIL_TO            = 收件箱账号
```

> **应用密码**：登录邮箱账户 → 安全 → 高级安全选项 → 应用密码，生成后填入 `EMAIL_PASSWORD`。

### 5.8 数据文件路径

```properties
CSV_MALL_LOGIN_INVALID   = src/test/resources/testdata/opencart/mall/login_invalid.csv
CSV_SELLER_LOGIN_INVALID = src/test/resources/testdata/opencart/seller/login_invalid.csv
EXCEL_MALL_LOGIN         = src/test/resources/testdata/opencart/mall/login.xlsx
EXCEL_MALL_PRODUCTS      = src/test/resources/testdata/opencart/mall/products.xlsx
EXCEL_SELLER_LOGIN       = src/test/resources/testdata/opencart/seller/login.xlsx
JSON_MALL_DATA           = src/test/resources/testdata/opencart/mall/data.json
```

---

## 6. 测试套件

框架提供三层 Suite 结构：

| 层级 | 文件路径 | 用途 |
|------|----------|------|
| 全站 | `suites/SuiteAll.xml` | 全量执行，含所有系统所有用例 |
| 全站 | `suites/SuiteSmoke.xml` | 仅 `SMOKE` 组，CI 快速冒烟（约 2 分钟） |
| 全站 | `suites/SuiteUiParallel.xml` | Chrome + Firefox + Edge 并发，`parallel="tests"` |
| OpenCart | `suites/opencart/SuiteCucumber.xml` | BDD Cucumber 独立套件 |
| Mall | `suites/opencart/mall/SuiteMall.xml` | Mall 全量 |
| Mall | `suites/opencart/mall/SuiteMallSmoke.xml` | Mall 仅 SMOKE 组 |
| Mall | `suites/opencart/mall/SuiteMallRegression.xml` | Mall 仅 REGRESSION 组 |
| Seller | `suites/opencart/seller/SuiteSeller.xml` | Seller 全量 |
| Seller | `suites/opencart/seller/SuiteSellerSmoke.xml` | Seller 仅 SMOKE 组 |
| Seller | `suites/opencart/seller/SuiteSellerRegression.xml` | Seller 仅 REGRESSION 组 |
| DummyJson | `suites/dummyjson/SuiteApi.xml` | DummyJson API 全量套件 |
| DummyJson | `suites/dummyjson/SuiteMock.xml` | WireMock 四模式套件（stub/record/playback/off） |

CI 流水线默认跑 `SuiteSmoke.xml`，可通过 `-Dsuite.xml=...` 灵活切换。

---

## 7. 用例覆盖

### Mall 购物前端（84 用例）

| 测试类 | 主要场景 | 组 |
|--------|----------|----|
| `LoginTest` | 首页加载 / 登录页元素 / 错误密码 / 正确账号跳转 / CSV 无效账号 / Excel 数据驱动 / Faker 随机账号 | SMOKE + REGRESSION |
| `AccountTest` | 账户中心页加载 / 用户名显示 / 编辑账号 / 修改密码 / 收货地址 / 愿望清单 / 订单历史 / 退出登录等 | SMOKE + REGRESSION |
| `SearchTest` | 首页商品数 > 0 / 首页标题 / JSON 驱动有结果关键词 / 无结果关键词 / 搜索结果数 ≥ 1 / softAssertAll 多字段 | SMOKE + REGRESSION |
| `ProductDetailTest` | 商品名称非空 / 价格非空 / softAssert 同时验证 / 默认数量加购 / 数量=2 加购 / URL 包含 product | SMOKE + REGRESSION |
| `CartTest` | 搜索商品加购提示 / 点购物车跳转 / 数量=3 加购 / 加购后 URL / softAssert 提示+URL | SMOKE + REGRESSION |
| `LoggedInCartTest` | 登录态加购后购物车有商品 / 购物车商品数 > 0 / 结算按钮可见 / URL 包含 checkout/cart | SMOKE + REGRESSION |
| `ApiLoginTest` | API Cookie 注入后访问账户页 / API 登录后可搜索 / 错误凭证回退 UI / UI 等价对比 | REGRESSION |
| `NetworkTest` | CDP 网络拦截演示 | REGRESSION |
| `VisualTest` | aShot 视觉回归演示 | REGRESSION |
| `FlashSaleTest` | 秒杀页加载 / 商品数非负 / 倒计时可见 / URL 包含 flash | SMOKE + REGRESSION |
| `GroupBuyTest` | 拼团页加载 / 商品数非负 / 成团人数可见 / 拼团价可见 | SMOKE + REGRESSION |
| `BargainTest` | 砍价页加载 / 商品数非负 / 现价可见 / URL 包含 bargain | SMOKE + REGRESSION |
| `BlogTest` | 博客页加载 / 文章数非负 / 标题非空 / URL 包含 blog | SMOKE + REGRESSION |
| `ExtensionTest` | 商品对比页路由 / 空对比处理 / 联盟页加载 / 联盟登录链接 / softAssert 多字段 | SMOKE + REGRESSION |
| `ProductFlowTest` | 搜索进入详情页提取 product_id → 直链打开验证商品名一致 → URL 参数校验（ITestContext 跨用例传递，3 步链路） | REGRESSION |
| `AddToCartFlowTest` | 登录态：搜索记录商品 → 加购验证成功提示 → 打开购物车验证有商品 → 验证购物车商品名与详情页一致（ITestContext 跨用例传递，4 步链路） | REGRESSION |

### Seller 商户中心（17 用例）

| 测试类 | 主要场景 | 组 |
|--------|----------|----|
| `LoginTest` | 登录页加载 / 错误密码 / 正确账号跳转 Dashboard / CSV+Excel+Faker 数据驱动 | SMOKE + REGRESSION |
| `AccountTest` | 账户中心页加载 / 用户名显示 / 编辑账号 / 修改密码 / 收货地址 / 愿望清单 / 订单历史 / 退出登录等 | SMOKE + REGRESSION |

### DummyJson API 测试（29 用例）

| 测试类 | 主要场景 | 用例数 |
|--------|----------|--------|
| `AuthTest` | 正确账号登录 Schema 校验 / Token 链式传递（login→`/auth/me`）/ 错误密码→4xx / 无 Token→401 / Token 刷新 / 空用户名→4xx / 空密码→4xx | 7 |
| `ProductTest` | 商品列表 Schema 校验 / 数据驱动商品详情（id=1/5/10）/ 关键词搜索 / 分类过滤 / 分页参数 / 不存在 id→404 | 6 |
| `CartTest` | 新增购物车（POST）/ 获取购物车 / 更新购物车 / 删除购物车（isDeleted=true）| 4 |
| `DummyJsonUserTest` | 用户列表分页 / 用户详情 Schema 校验 / 用户搜索 / 不存在 id→404 | 4 |
| `AuthFlowTest` | 登录存储 Token → 用 accessToken 访问 `/auth/me` → 用 refreshToken 刷新 → 用新 Token 再访问（ITestContext 跨用例传递，4 步链路） | 4 |
| `CartFlowTest` | 新建购物车存动态 id → 验证查询能力 → 更新购物车 → 删除购物车（ITestContext 跨用例传递，4 步链路） | 4 |

### WireMock 测试（5 用例）

| 测试类 | 模式 | 主要场景 | 用例数 |
|--------|------|----------|--------|
| `AuthProductCartTest` | STUB / RECORD / PLAYBACK / OFF | 登录 Schema / Token 链式传递 / 商品列表 Schema / 商品详情 / 购物车 CRUD 链 | 5 |

`MOCK_SERVER_MODE` 配置项一键切换四种模式，测试代码零修改。

---

## 8. Page Object 规范

所有 Page Object 继承链：`XxxPage → OpenCartBasePage → BasePage`

```java
@PageNamespace("opencart/mall/product_detail")   // 绑定 YAML 命名空间
public class ProductDetailPage extends OpenCartBasePage {

    // loc("KEY") 等价于 find("opencart/mall/product_detail.KEY")
    // 无需在类中声明 NS 常量，注解即命名空间

    @Step("设置购买数量: {qty}")
    public ProductDetailPage setQuantity(int qty) {
        type(loc("QTY_INPUT"), String.valueOf(qty));
        return this;
    }

    @Step("加入购物车")
    public ProductDetailPage addToCart() {
        click(loc("BTN_ADD_TO_CART"));
        visible(loc("ALERT_SUCCESS"));   // 等待结果出现，不用 sleep
        return this;
    }

    public boolean isAddToCartSuccessful() {
        return isVisible(loc("ALERT_SUCCESS"));
    }

    public String getProductName() {
        return getText(loc("LBL_NAME"));
    }
}
```

**规范要点：**
- 加 `@PageNamespace("命名空间")` 注解，用 `loc("KEY")` 引用定位器，无需手写 `NS` 常量
- 使用 `BasePage` 封装方法（`click/type/visible` 等），内置 StaleElement 重试，**不直接调用 `driver`**
- **不在 Page Object 里写断言**，断言留给测试类
- `openMall(route)` / `openSeller(route)` 路由由 `OpenCartBasePage` 提供，直接调用即可

### BasePage 核心方法速查

| 方法 | 说明 |
|------|------|
| `click(By)` | 等待可点击后点击，内置 StaleElement 重试 |
| `type(By, String)` | 清空后输入 |
| `typeWithoutClear(By, String)` | 不清空直接追加输入 |
| `safeClick(By)` | 吞掉超时/交互异常的安全点击 |
| `getText(By)` | 获取文本 |
| `safeText(By)` | 超时时返回空串，不抛异常 |
| `safeTexts(By)` | 获取所有匹配元素文本列表，异常返回空列表 |
| `getAttribute(By, String)` | 获取属性值 |
| `visible(By)` | 等待可见，返回 WebElement |
| `visible(By, Duration)` | 自定义超时等待可见 |
| `isVisible(By)` | 是否可见（boolean，不抛异常） |
| `isInvisible(By)` | 等待元素消失，返回 boolean |
| `hasText(By, String)` | 等待元素含指定文本，返回 boolean |
| `urlContains(String)` | 等待并判断 URL 含片段，返回 boolean |
| `untilUrl(String)` | 等待 URL 包含片段（断言式，超时抛异常） |
| `countElements(By)` | 匹配元素数量 |
| `countAtLeast(By, int)` | 等待元素数量达到最小值，返回 boolean |
| `findAll(By)` | 返回所有可见元素列表 |
| `firstText(By)` | 获取第一个匹配元素文本 |
| `firstNonBlankText(By)` | 获取第一个非空文本 |
| `find(String key)` | YAML 仓库全路径查找，返回 `By` |
| `loc(String key)` | YAML 仓库命名空间内查找（依赖 @PageNamespace） |
| `navigate(String url)` | 导航到 URL |
| `currentUrl() / title()` | 获取当前 URL / 页面标题 |
| `refresh() / back()` | 刷新 / 后退 |
| `hover/doubleClick/rightClick/dragAndDrop` | Actions 封装 |
| `pressKey(Keys) / keyCombination(Keys, String)` | 键盘操作 |
| `select/selectByValue/selectByIndex` | 原生下拉框 |
| `switchToFrame/exitOneFrame/switchToDefault` | Frame 切换（IframeUtils 委托） |
| `switchToNewWindow/closeAndSwitchBack` | 窗口切换 |
| `acceptAlert/dismissAlert/getAlertText` | Alert 处理 |
| `scrollTo/scrollToTop/scrollToBottom` | 滚动 |
| `jsClick/jsSetValue/executeJs` | JavaScript 执行 |
| `slowDownToast/restoreSetTimeout` | Toast 延迟劫持（防止短暂提示消失） |
| `watchForInsert/waitForElementInserted` | MutationObserver 监听 DOM 插入 |
| `uploadByInput/uploadByElUpload` | 文件上传 |

---

## 9. 编写新用例

### 9.1 普通 UI 用例

```java
@Feature("Mall 商品搜索")
public class MallNewFeatureTest extends BaseUiTest {

    @FrameworkAnnotation(author = {AuthorType.BING}, category = {CategoryType.REGRESSION})
    @Test(description = "搜索「手机」应返回结果", groups = {"REGRESSION"})
    @Story("商品搜索")
    @Description("搜索关键词「手机」，验证结果页有商品卡片")
    public void searchShouldReturnResults() {
        MallSearchResultPage result = new MallHomePage().open().search("手机");
        AssertHelper.assertTrue(result.hasResults(), "搜索「手机」应有结果");
    }
}
```

### 9.2 需要登录的用例（OpenCart Mall）

```java
// 继承 InjectCookiesBaseUiTest，@BeforeMethod 自动注入 API Cookie 登录态
public class AccountTest extends InjectCookiesBaseUiTest {

    @Test(description = "登录后访问账户页", groups = {"REGRESSION"})
    public void accountPageShouldLoadAfterApiLogin() {
        // InjectCookiesBaseUiTest 的 @BeforeMethod 已完成 API 登录 + Cookie 注入
        // 前置耗时 ~1.5s（vs UI 登录 ~8s）
        navigateTo(ConfigLoader.get().extra("URL_MALL") + "/index.php?route=account/account");
        AssertHelper.assertContains(getCurrentUrl(), "account", "应进入账户页");
    }
}
```

### 9.3 注册新测试类

在对应 Suite XML 中添加 `<class>` 条目：

```xml
<!-- suites/opencart/mall/SuiteMall.xml -->
<class name="com.automation.testcases.opencart.mall.MallNewFeatureTest"/>
```

---

## 10. 数据驱动

### 10.1 CSV DataProvider

```java
@Test(dataProvider = "mallInvalidLoginCsv",
      dataProviderClass = DataProviders.class,
      groups = {"REGRESSION"})
public void loginWithCsvData(Map<String, String> row) {
    String email    = row.getOrDefault("email", "");
    String password = row.getOrDefault("password", "");
    // ...
}
```

CSV 格式（第一行为表头）：

```csv
case_id,email,password,scenario
L01,,wrongpass,邮箱为空
L02,invalid@test.com,,密码为空
L03,sql'; DROP TABLE users; --,password,SQL注入
```

### 10.2 Excel DataProvider

```java
@Test(dataProvider = "mallInvalidLoginExcel",
      dataProviderClass = DataProviders.class)
public void loginWithExcelData(Map<String, String> row) {
    // row.get("email"), row.get("password") ...
}
```

### 10.3 JSON DataProvider

```java
@DataProvider(name = "searchKeywords")
public Object[][] searchKeywords() {
    JsonNode keywords = JsonHelpers.readTree(
        ConfigLoader.get().extra("JSON_MALL_DATA"))
            .path("search").path("keywords");
    List<Object[]> rows = new ArrayList<>();
    for (JsonNode node : keywords) {
        rows.add(new Object[]{node.path("keyword").asText(),
                              node.path("scenario").asText()});
    }
    return rows.toArray(new Object[0][]);
}
```

### 10.4 Faker 随机数据

```java
String email    = FakerHelper.email();       // 随机英文邮箱
String password = FakerHelper.password();    // 8~16 位混合
String name     = FakerHelper.chineseName(); // 中文姓名
String phone    = FakerHelper.phone();       // 中国手机号
String address  = FakerHelper.address();     // 中文地址
```

### 10.5 中心化 DataProvider（DRY）

`DataProviders.java` 统一注册所有 DataProvider，测试类通过 `dataProviderClass` 引用，消除重复定义：

```java
@Test(dataProvider = "mallInvalidLoginCsv",
      dataProviderClass = DataProviders.class,
      groups = {"REGRESSION"})
public void loginWithCsvData(Map<String, String> row) { ... }
```

---

## 11. 断言体系

框架提供三种断言策略，全部与 Allure 步骤树集成：

### 11.1 硬断言（默认，fail-fast）

```java
AssertHelper.assertTrue(condition, "商品名称不应为空");
AssertHelper.assertEquals(actual, expected, "标题应匹配");
AssertHelper.assertContains(url, "account", "URL 应包含 account");
AssertHelper.assertMatches(price, "¥[\\d,.]+", "价格格式应匹配");
```

### 11.2 软断言（collect-all，一次性报告所有失败）

```java
AssertHelper.softAssertAll(soft -> {
    soft.assertTrue(!name.isBlank(), "商品名称不应为空，实际=\"" + name + "\"");
    soft.assertTrue(!price.isBlank(), "价格不应为空，实际=\"" + price + "\"");
    soft.assertContains(url, "product", "URL 应包含 product");
});
// 块内所有失败汇总后统一抛出，不在第一个失败处终止
```

### 11.3 FailureHandling 策略（按场景切换）

```java
// 关键步骤：失败立即中止
AssertHelper.assertTrue(condition, "关键断言", FailureHandling.STOP_ON_FAILURE);

// 探测性步骤：失败收集到 ThreadLocal SoftAssert，用例跑完后统一判定
AssertHelper.assertTrue(condition, "可选验证", FailureHandling.CONTINUE_ON_FAILURE);

// 参考性检查：失败仅 warn，不影响用例结果
AssertHelper.assertTrue(condition, "参考断言", FailureHandling.OPTIONAL);
```

---

## 12. BDD Cucumber 层

BDD 层是 TestNG testcases 的**补充**，而非替代——核心用户故事写 feature，数据驱动/技术细节写 testcases。

### 12.1 目录结构

```
features/
  opencart/mall/login.feature      # 6 场景：登录/退出/账户子页
  opencart/mall/search.feature     # 3 场景：有效搜索/无效搜索/首页商品数
  opencart/mall/product.feature    # 2 场景：商品详情/加购
  opencart/seller/login.feature    # 3 场景：Seller 登录/退出
  opencart/seller/account.feature  # 3 场景：Seller 账户子页

bdd/steps/
  CucumberHooks.java               # Driver 初始化/销毁 + 失败截图
  opencart/mall/
    ScenarioContext.java           # PicoContainer 场景上下文（页面对象共享）
    HomeSteps.java                 # 首页、搜索
    AuthSteps.java                 # 登录
    AccountSteps.java              # 账户页导航
    ProductSteps.java              # 商品详情
  opencart/seller/
    ScenarioContext.java
    AuthSteps.java
    AccountSteps.java
```

### 12.2 运行

```bash
# 运行全部 BDD 场景
mvn test -Dsuite.xml=src/test/resources/suites/opencart/SuiteCucumber.xml

# 按 Tag 过滤
mvn test -Dsuite.xml=src/test/resources/suites/opencart/SuiteCucumber.xml \
  -Dcucumber.filter.tags="@smoke"
```

报告：`target/cucumber-reports/cucumber.html` + Allure 结果（同 TestNG 通道）。

### 12.3 选型参考

| 写 feature（BDD） | 写 testcases（TestNG） |
|---|---|
| 核心用户故事（登录、搜索、下单）| 数据驱动边界值（100 组账号）|
| 验收标准 / 冒烟核心路径 | 技术细节（网络拦截、视觉回归）|
| 产品/业务需要 review 的场景 | 纯技术验证，无业务语义 |

详见 [`docs/BDD_GUIDE.md`](docs/BDD_GUIDE.md)。

---

## 13. API 测试层

框架提供独立 API 测试层，不启动 WebDriver，3 秒级执行。

### 13.1 DummyJson API 测试

```java
public class DummyJsonApiTest extends BaseApiTest {

    @Test(description = "商品列表 Schema 校验")
    public void productListSchemaShouldMatch() {
        given(ApiSpecFactory.json("https://dummyjson.com"))
            .when().get("/products")
            .then().statusCode(200)
            .body(matchesJsonSchemaInClasspath("schemas/dummyjson/products.json"));
    }

    @Test(description = "登录后 Token 链式传递")
    public void tokenChainShouldWork() {
        String token = given(ApiSpecFactory.json("https://dummyjson.com"))
            .body("{\"username\":\"emilys\",\"password\":\"emilyspass\"}")
            .when().post("/auth/login")
            .then().statusCode(200)
            .extract().path("accessToken");

        given(ApiSpecFactory.json("https://dummyjson.com"))
            .header("Authorization", "Bearer " + token)
            .when().get("/auth/me")
            .then().statusCode(200);
    }
}
```

### 13.2 ApiSpecFactory 通用规格

```java
// JSON API（自动启用请求/响应日志）
ApiSpecFactory.json("https://dummyjson.com")

// URL-encoded 表单（OpenCart 登录）
ApiSpecFactory.urlEncoded("https://mall.opencart.cn")

// WireMock 本地 Mock 服务
ApiSpecFactory.wiremock(port)
```

---

## 14. 上下文与状态管理

框架通过三个协作类解决并行测试中的状态隔离问题，每个线程持有独立账号、独立上下文数据、独立 token，互不干扰。

| 类 | 位置 | 职责 |
|---|---|---|
| `TestContext` | `context/TestContext.java` | `ThreadLocal<Map>` 步骤间数据传递；`put/get/has/clear` |
| `AccountPool` | `context/AccountPool.java` | 账号资源池调度；`ConcurrentLinkedQueue` + `ThreadLocal` 持有；`acquire/releaseAll` |
| `JwtTokenManager` | `utils/JwtTokenManager.java` | JWT token 缓存复用；解析 `exp` 过期自动失效；`store/isValid/bearerHeader` |

### 14.1 步骤间数据传递（TestContext）

```java
// Step 1：存储动态 ID
TestContext.put("orderId", resp.jsonPath().getString("data.id"));

// Step 2：取出使用，无需方法参数传递
String orderId = TestContext.get("orderId");
```

`@AfterClass` 自动调用 `TestContext.clear()`，防止线程池复用时数据污染。

### 14.2 并行账号独占（AccountPool）

```properties
# config.properties — 账号数量 >= thread-count
MALL_TEST_ACCOUNTS = buyer01:pwd1,buyer02:pwd2,buyer03:pwd3
```

```java
@BeforeClass
public void setUp() {
    Account account = AccountPool.acquire("MALL");
    loginPage.login(account.username(), account.password());
}

@AfterClass
public void tearDown() {
    AccountPool.releaseAll();  // 归还所有 namespace 账号，防止泄漏
}
```

### 14.3 JWT token 缓存（JwtTokenManager）

```java
// 登录后缓存
String token = loginApi.login(username, password);
JwtTokenManager.store(username, token);

// 后续请求：有效则复用，过期则重新登录
if (!JwtTokenManager.isValid(username)) {
    JwtTokenManager.store(username, loginApi.login(username, password));
}
given().header("Authorization", JwtTokenManager.bearerHeader(username))
       .get("/api/orders");
```

### 14.4 三者协作模式

```
Thread-1: acquire("MALL") → buyer01
          isValid(buyer01)? 否 → login → store(buyer01, tokenA)
          @Test: TestContext.put("orderId", "O001")
          @Test: TestContext.get("orderId") → "O001"（线程隔离）
          @AfterClass: releaseAll() + TestContext.clear()

Thread-2: acquire("MALL") → buyer02（独立账号，不与 Thread-1 冲突）
          ...
```

详见 [`docs/CONTEXT_GUIDE.md`](docs/CONTEXT_GUIDE.md)。

---

## 15. Mock 测试层

框架通过 `BaseMockTest` 统一管理 WireMock，一个基类支持四种模式，测试代码零修改：

| 模式 | 配置值 | 说明 |
|------|--------|------|
| stub | `MOCK_SERVER_MODE = stub` | 程序化 stub，完全离线，CI 默认 |
| record | `MOCK_SERVER_MODE = record` | 代理录制，请求转发真实服务器并持久化为 mapping JSON |
| playback | `MOCK_SERVER_MODE = playback` | 加载录制文件离线回放，延迟 <5ms |
| off | `MOCK_SERVER_MODE = off` | 不启 WireMock，`spec()` 直连真实服务器 |

### 15.1 编写 WireMock 测试

```java
@Feature("DummyJson - WireMock")
public class AuthProductCartTest extends BaseMockTest {

    @Override protected String systemName()    { return "dummyjson"; }
    @Override protected String targetBaseUrl() { return "https://dummyjson.com"; }
    @Override protected String realBaseUrl()   { return "https://dummyjson.com"; }

    @Override
    protected void registerStubs(WireMockServer server) {
        AuthProductCartStubs.registerAll(server);  // stub 模式时调用
    }

    @Test(description = "登录应返回 accessToken")
    public void loginShouldReturnAccessToken() {
        given().spec(spec())   // spec() 自动按模式指向 WireMock 或真实服务器
                .body("{\"username\":\"emilys\",\"password\":\"emilyspass\"}")
        .when().post("/auth/login")
        .then().statusCode(200)
               .body("accessToken", notNullValue());
    }
}
```

### 15.2 Stub 注册工厂

```java
public final class AuthProductCartStubs {

    public static void registerAll(WireMockServer s) {
        registerLogin(s);
        registerAuthMe(s);
        registerProducts(s);
        registerCartAdd(s);
    }

    public static void registerLogin(WireMockServer s) {
        s.stubFor(post(urlEqualTo("/auth/login"))
                .withRequestBody(matchingJsonPath("$.username"))
                .willReturn(aResponse()
                        .withStatus(200)
                        .withHeader("Content-Type", "application/json")
                        .withBodyFile("stubs/dummyjson/login.json")));
    }
}
```

stub 响应体 JSON 文件放在 `src/test/resources/__files/stubs/<系统名>/` 下，WireMock 约定目录。

### 15.3 录制与回放

**录制**（需联网，产物提交 git）：

```properties
MOCK_SERVER_MODE = record
```

```bash
mvn test -Dsuite.xml=src/test/resources/suites/dummyjson/SuiteApi.xml
# 产物 → src/test/resources/recordings/dummyjson/mappings/*.json
```

**回放**（完全离线）：

```properties
MOCK_SERVER_MODE = playback
```

### 15.4 新增系统接入（3 步）

```java
// Step 1：继承 BaseMockTest，实现三个方法
public class NewServiceTest extends BaseMockTest {
    @Override protected String systemName()    { return "newservice"; }
    @Override protected String targetBaseUrl() { return "https://api.newservice.com"; }
    @Override protected String realBaseUrl()   { return "https://api.newservice.com"; }
    @Override protected void registerStubs(WireMockServer s) { NewServiceStubs.registerAll(s); }
}
```

```java
// Step 2：创建 Stub 工厂 mock/stubs/newservice/NewServiceStubs.java
// Step 3：创建 Suite XML 并指向测试类
```

### 15.5 Mock 分层架构

| 层 | 测什么 | 工具 |
|---|---|---|
| UI 测试 + 浏览器内拦截 | 完整用户流程 + 前端 loading/错误显示 | Selenium BiDi/DevTools |
| 独立 API 测试 | 接口功能、Schema、链式传递 | RestAssured + 真实站 |
| WireMock stub | 离线场景 / 故障注入 / 边界条件 | WireMock（stub 模式） |
| WireMock playback | 贴近真实数据的离线回归 | WireMock（playback 模式） |

---

## 16. 报告体系

### 16.1 Allure 报告

- **原始数据**：`target/allure-results/`（含 `environment.properties`、`categories.json`、`history/`）
- **本地生成**：`mvn allure:report` → `target/site/allure-maven-plugin/`
- **本地服务**：`allure serve target/allure-results`
- **CI 自动部署**：push 到 `main` 后自动发布到 GitHub Pages
- **历史趋势**：CI artifact 跨构建保留 `allure-results-history`（30 天），趋势图持续累积

**Allure 缺陷分类（12 类）：**

| 类别 | 匹配条件 |
|------|----------|
| Ignored tests | skipped |
| Infrastructure problems | WebDriverException / SessionNotCreatedException |
| Element Not Found | NoSuchElementException / ElementInteractionException |
| Timeout / Wait Failure | TimeoutException / StaleElementReferenceException |
| Click / Interaction Failure | ElementClickInterceptedException |
| JavaScript Error | JavascriptException |
| Configuration Error | InvalidConfigException |
| Page Load Failure | PageNotLoadedException / ERR_CONNECTION |
| Assertion Failures | AssertionError |
| Product defects | failed（业务缺陷） |
| Test defects | broken（框架/脚本问题） |

### 16.2 ExtentReports

- **路径**：`exports/ExtentReports/ExtentReports.html`
- 自包含 HTML，无需服务器，可直接发送邮件附件
- 按作者（`AuthorType`）、分类（`SMOKE / REGRESSION`）筛选
- 动态读取 config 中所有 `URL_` 前缀键写入 systemInfo，无硬编码

---

## 17. CI/CD

GitHub Actions 流水线（`.github/workflows/maven.yml`）在每次 push / PR 到 `main` 时自动触发：

```
push / PR → ubuntu-latest + JDK 17 (corretto) + Chrome
  ↓
Cache: Maven 依赖 + Allure CLI（pom.xml hash 作为 key）
  ↓
Download: allure-results-history artifact（保留上次历史，构建趋势图）
  ↓
Run: mvn clean test -Dsuite.xml=SuiteSmoke.xml -DHEADLESS=true
  ↓
Upload: allure-results-history（30 天，overwrite）
  ↓
Generate: mvn allure:report
  ↓
Upload Artifacts（14 天保留）：
  - extent-report
  - allure-report
  - failure-screenshots（仅失败时）
  ↓
Deploy（仅 push main）: peaceiris/actions-gh-pages → gh-pages 分支（keep_files=true）
```

**传入测试账号（无需提交代码库）：**

在 GitHub → Settings → Secrets 中配置：

```
MALL_TEST_EMAIL       MALL_TEST_PASSWORD
SELLER_TEST_ACCOUNT   SELLER_TEST_PASSWORD
```

在 `maven.yml` 通过 `env:` 注入（Config 优先读取环境变量）：

```yaml
- name: Run smoke tests
  env:
    MALL_TEST_EMAIL: ${{ secrets.MALL_TEST_EMAIL }}
    MALL_TEST_PASSWORD: ${{ secrets.MALL_TEST_PASSWORD }}
  run: mvn clean test -Dsuite.xml=src/test/resources/suites/SuiteSmoke.xml -DHEADLESS=true
```

---

## 18. 设计原则

| 原则 | 落地方式 |
|------|----------|
| **KISS** | Config 单一职责；Page Object 不耦合断言；BasePage 不知道业务逻辑；SmartWait 封装复杂性 |
| **DRY** | 等待/重试/截图统一进 `BasePage`；断言统一进 `AssertHelper`；Browser Options 统一进 `BrowserOptions`；DataProvider 集中在 `DataProviders.java` |
| **YAGNI** | 视频/邮件/数据库/Zip 默认关闭，按需 config 开启；`src/main` 零业务词汇，业务配置通过 `extra(key)` 读取 |
| **SOLID-S** | `BrowserFactory / DriverManager / TargetFactory / TestListener / AllureManager` 各司其职，互不耦合；`InjectCookiesBaseUiTest` 与 `BaseUiTest` 职责分离；`BaseMockTest` 统一四模式，不再拆分两个基类 |
| **SOLID-O** | `BrowserFactory` 用 Enum，新增浏览器只加枚举值不改现有代码；`LocatorRepository` 外部 YAML 扩展不改 Java；`@PageNamespace` 注解扩展命名空间无需修改 `BasePage` |
| **SOLID-D** | 测试层依赖 Page Object 抽象，不直接依赖 Selenium API；Config 通过 `ConfigLoader.get()` 注入；业务 API 客户端在 `src/test`，框架层不感知具体被测系统；`OpenCartBasePage` 隔离业务路由，`BasePage` 保持纯净 |

**框架分层原则：**

```
src/main  ← 纯通用框架层（零业务词汇）
  ├── 驱动管理、等待策略、断言、报告、工具类
  ├── pages/BasePage（三重试入口：visible/clickable/allVisible）
  │         + PageNamespace（@PageNamespace 注解 + loc() 绑定机制）
  ├── listeners/（TestListener / RetryAnalyzer / AnnotationTransformer）
  └── ApiSpecFactory（通用 RestAssured Spec 工厂：json / urlEncoded / wiremock）

src/test  ← 被测系统特定代码
  ├── mock/（MockManager + Stub 注册工厂，test scope 依赖）
  ├── support/api/opencart/ApiClient（业务 API 客户端）
  ├── base/（BaseMockTest / InjectCookiesBaseUiTest）
  ├── pages/opencart/OpenCartBasePage（中间层：openMall / openSeller 路由）
  │         └── mall/ seller/（各系统 Page Object，均标注 @PageNamespace）
  └── testcases/ / bdd/ / support/（测试类 / BDD Steps / DataProviders / 常量 / 模型）
```

---

## 19. 许可证

[MIT License](LICENSE) © 2026 junbingliu

# 免费获取精简版/基础版
[免费下载链接](https://blog.csdn.net/m0_37606579/article/details/161111082?fromshare=blogdetail&sharetype=blogdetail&sharerId=161111082&sharerefer=PC&sharesource=&sharefrom=from_link)（CSDN）

