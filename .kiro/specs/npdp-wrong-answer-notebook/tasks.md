# 实现计划：NPDP 错题本应用

## 概述

按照分层架构自底向上实现：项目初始化 → 数据层 → 常量层 → 服务层 → 状态层 → 组件层 → 页面层。每层实现后通过测试验证，确保增量可用。

## 任务

- [ ] 1. 项目初始化与基础配置
  - [ ] 1.1 使用 Vite 创建 React + TypeScript 项目
    - 初始化项目，安装核心依赖：react, react-dom, react-router-dom, zustand, dexie, echarts, antd, uuid
    - 安装开发依赖：vitest, @testing-library/react, fast-check, jsdom, fake-indexeddb
    - 配置 vitest.config.ts，设置 jsdom 环境和测试文件匹配规则
    - 配置 tsconfig.json 的路径别名（如 `@/` 指向 `src/`）
    - _需求：6.1_

  - [ ] 1.2 搭建项目目录结构和路由配置
    - 创建 src 下的目录结构：constants/, models/, db/, services/, stores/, components/, pages/
    - 配置 React Router v6 路由：/, /questions, /questions/new, /questions/:id, /questions/:id/edit, /analysis, /review, /settings
    - 创建基础 App 布局组件，包含导航菜单
    - _需求：3.1_

- [ ] 2. 数据模型与数据库层
  - [ ] 2.1 定义核心数据模型类型
    - 在 src/models/ 下创建 TypeScript 接口：WrongAnswer, Option, ReviewSession, ExportData
    - 定义 CreateQuestionInput, UpdateQuestionInput, QuestionFilter 等输入类型
    - 定义 AreaDistribution, PointDistribution, WeakArea 等分析相关类型
    - 定义 ReviewConfig, AnswerResult, SessionSummary 等复习相关类型
    - 定义 ImportResult, ValidationResult 等导入导出相关类型
    - _需求：1.1, 5.1, 6.3, 7.2_

  - [ ] 2.2 实现 Dexie.js 数据库配置
    - 在 src/db/ 下创建 AppDatabase 类，继承 Dexie
    - 定义 wrongAnswers 表（索引：id, createdAt, *knowledgePointIds）和 reviewSessions 表（索引：id, startedAt）
    - 导出数据库单例实例
    - _需求：6.1, 6.2_

- [ ] 3. 常量层 — NPDP 知识体系树
  - [ ] 3.1 定义知识体系树数据结构和常量
    - 在 src/constants/ 下创建 KnowledgeArea 和 KnowledgePoint 接口
    - 录入七大知识领域及其子知识点的完整数据（基于需求文档中的知识体系结构参考和 NPDP 知识体系指南第2版目录）
    - 提供辅助函数：根据知识点 ID 获取所属知识领域、根据知识领域 ID 获取所有子知识点 ID
    - _需求：2.1, 2.3_

- [ ] 4. 服务层实现
  - [ ] 4.1 实现错题服务（QuestionService）
    - 实现 create 方法：验证题干和正确答案非空，自动生成 UUID 和 createdAt 时间戳，初始化 reviewCount 为 0
    - 实现 update 方法：更新指定字段，自动更新 updatedAt 时间戳
    - 实现 delete 方法：根据 ID 删除错题记录
    - 实现 getById 方法：根据 ID 查询单条错题
    - 实现 list 方法：支持按知识领域筛选和按时间倒序排序
    - _需求：1.1, 1.2, 1.3, 1.5, 3.2, 3.3, 3.5, 3.6_

  - [ ]* 4.2 编写错题服务属性测试
    - **属性 1：错题创建验证与完整性** — 验证题干和正确答案非空时成功创建，为空时拒绝创建，备注字段不影响结果
    - **验证需求：1.2, 1.3, 1.5**
    - **属性 2：按知识领域筛选正确性** — 筛选结果中每条错题至少关联到所选知识领域下的一个知识点
    - **验证需求：3.2**
    - **属性 3：按时间倒序排列** — 排序后每条记录的 createdAt >= 后一条记录的 createdAt
    - **验证需求：3.3**
    - **属性 4：删除后不可查询** — 删除后通过 ID 查询返回空，列表中不包含该记录
    - **验证需求：3.5**

  - [ ] 4.3 实现分析服务（AnalysisService）
    - 实现 getDistributionByArea：统计每个知识领域的错题数量
    - 实现 getDistributionByPoint：统计每个知识点的错题数量，按数量降序排列
    - 实现 getWeakAreas：识别错题数量前三的知识领域，标记占比超过 20% 的为重点复习领域
    - 实现 getTopWeakPoints：获取错题数量最多的 N 个知识点
    - _需求：4.1, 4.2, 4.3, 4.4, 4.5_

  - [ ]* 4.4 编写分析服务属性测试
    - **属性 5：知识领域统计正确性** — 各知识领域错题数量之和 >= 错题总数，知识点统计按降序排列
    - **验证需求：4.1, 4.2**
    - **属性 6：重点复习领域阈值判断** — 占比 > 20% 标记为重点，<= 20% 不标记
    - **验证需求：4.4**

  - [ ] 4.5 实现复习服务（ReviewService）
    - 实现 startSession：根据配置（按知识领域/按薄弱点/全部）生成复习题目集
    - 实现 submitAnswer：判断用户答案是否正确，更新错题的 reviewCount 和 lastReviewedAt
    - 实现 endSession：计算正确率和各知识领域表现统计
    - 按薄弱点复习时，优先排列错题数量较多的知识领域中的题目
    - _需求：5.1, 5.2, 5.3, 5.4, 5.5, 5.6_

  - [ ]* 4.6 编写复习服务属性测试
    - **属性 7：复习答案判断与正确率计算** — 答案等于正确答案标记正确，正确率 = 正确数 / 总数
    - **验证需求：5.3, 5.4**
    - **属性 8：复习次数与时间更新** — 每次复习后 reviewCount +1，lastReviewedAt 更新
    - **验证需求：5.5**
    - **属性 9：薄弱点复习优先级排序** — 错题多的知识领域题目排在前面
    - **验证需求：5.6**

  - [ ] 4.7 实现导入导出服务（ImportExportService）
    - 实现 exportToJSON：将所有错题和复习记录导出为符合 ExportData Schema 的 JSON 字符串
    - 实现 validateJSON：校验 JSON 字符串是否符合 Schema，返回具体错误位置和原因
    - 实现 importFromJSON：解析并校验 JSON，将错题数据合并到现有数据中（基于 ID 去重）
    - _需求：6.3, 6.4, 6.5, 7.1, 7.2, 7.3, 7.4_

  - [ ]* 4.8 编写导入导出服务属性测试
    - **属性 10：导出 JSON Schema 合规性** — 导出结果包含 version、exportedAt、wrongAnswers，每条记录含必填字段
    - **验证需求：6.3, 7.2**
    - **属性 11：数据导入合并完整性** — 合并后数据包含现有和导入的所有记录
    - **验证需求：6.4**
    - **属性 12：导入导出往返一致性** — 导出再导入后数据与原始数据等价
    - **验证需求：7.1, 7.3**
    - **属性 13：非法 JSON 输入拒绝与错误描述** — 非法输入返回失败，错误信息包含具体原因
    - **验证需求：6.5, 7.4**

- [ ] 5. 检查点 — 服务层验证
  - 确保所有测试通过，如有问题请向用户确认。

- [ ] 6. 状态层 — Zustand Store
  - [ ] 6.1 实现错题状态管理 Store
    - 创建 useQuestionStore，封装错题的 CRUD 操作、列表加载、筛选和排序状态
    - 在 Store 初始化时从 IndexedDB 加载数据
    - 管理当前筛选条件（知识领域）和排序方式（时间倒序）
    - _需求：1.1, 3.1, 3.2, 3.3, 6.2_

  - [ ] 6.2 实现复习会话状态管理 Store
    - 创建 useReviewStore，管理当前复习会话状态：当前题目索引、已提交答案、是否显示解析
    - 封装开始会话、提交答案、结束会话的操作
    - _需求：5.1, 5.2, 5.3, 5.4_

- [ ] 7. 组件层实现
  - [ ] 7.1 实现知识体系树选择器组件（KnowledgeTreeSelector）
    - 使用 Ant Design Tree 组件渲染知识体系树
    - 支持展开/折叠知识领域，多选知识点
    - 接收 value 和 onChange props
    - _需求：2.2, 2.3, 2.4_

  - [ ] 7.2 实现错题录入/编辑表单组件（QuestionForm）
    - 使用 Ant Design Form 实现表单：题干（TextArea）、选项列表（动态增减）、用户答案、正确答案、解析、备注
    - 集成 KnowledgeTreeSelector 组件
    - 实现表单验证：题干和正确答案必填，缺失时在字段旁显示提示
    - 未选知识点时弹出提示，允许跳过
    - 支持创建和编辑两种模式
    - _需求：1.1, 1.2, 1.4, 1.5, 2.2, 2.4, 2.5_

  - [ ] 7.3 实现错题列表组件（QuestionList）
    - 使用 Ant Design List/Table 展示错题列表：题干摘要、关联知识点标签、录入时间
    - 实现知识领域筛选下拉框
    - 支持点击跳转到错题详情页
    - _需求：3.1, 3.2, 3.3_

  - [ ] 7.4 实现错题详情组件（QuestionDetail）
    - 展示错题完整信息：题干、选项、用户答案（标红）、正确答案（标绿）、解析、关联知识点、备注
    - 提供编辑和删除按钮，删除时弹出确认对话框
    - _需求：3.4, 3.5, 3.6_

  - [ ] 7.5 实现薄弱点分析图表组件（AnalysisChart）
    - 使用 ECharts 渲染柱状图展示各知识领域错题分布
    - 高亮错题数量前三的知识领域
    - 标记占比超过 20% 的知识领域为重点复习领域
    - 支持点击知识领域展开知识点明细
    - _需求：4.1, 4.2, 4.3, 4.4, 4.5_

  - [ ] 7.6 实现复习会话组件（ReviewSession）
    - 逐题展示题干和选项，隐藏正确答案和解析
    - 用户提交答案后即时显示正确答案、解析和对错标记
    - 会话结束后展示正确率和各知识领域表现统计
    - _需求：5.2, 5.3, 5.4_

  - [ ] 7.7 实现数据导入导出组件（DataManager）
    - 导出按钮：点击后下载 JSON 文件
    - 导入区域：支持文件选择，解析并校验 JSON，显示导入结果或错误信息
    - _需求：6.3, 6.4, 6.5_

- [ ] 8. 页面层组装
  - [ ] 8.1 实现错题列表页（QuestionsPage）
    - 组装 QuestionList 组件，连接 useQuestionStore
    - 添加"录入新错题"入口按钮
    - _需求：3.1_

  - [ ] 8.2 实现错题录入页（NewQuestionPage）和编辑页（EditQuestionPage）
    - 组装 QuestionForm 组件，连接 useQuestionStore 的 create/update 方法
    - 提交成功后跳转到错题列表页
    - _需求：1.1, 1.2, 1.3, 1.4, 1.5, 2.2, 3.6_

  - [ ] 8.3 实现错题详情页（QuestionDetailPage）
    - 组装 QuestionDetail 组件，根据路由参数加载错题数据
    - _需求：3.4, 3.5_

  - [ ] 8.4 实现薄弱点分析页（AnalysisPage）
    - 组装 AnalysisChart 组件，连接 AnalysisService
    - _需求：4.1, 4.2, 4.3, 4.4, 4.5_

  - [ ] 8.5 实现复习页（ReviewPage）
    - 提供复习模式选择（按知识领域/按薄弱点/全部）
    - 组装 ReviewSession 组件，连接 useReviewStore
    - _需求：5.1, 5.2, 5.3, 5.4, 5.5, 5.6_

  - [ ] 8.6 实现设置页（SettingsPage）
    - 组装 DataManager 组件
    - _需求：6.3, 6.4, 6.5_

- [ ] 9. 检查点 — 全功能集成验证
  - 确保所有测试通过，如有问题请向用户确认。

## 备注

- 标记 `*` 的任务为可选任务，可跳过以加速 MVP 开发
- 每个任务标注了对应的需求编号，确保需求可追溯
- 检查点用于增量验证，确保每个阶段的代码质量
- 属性测试验证设计文档中定义的 13 个正确性属性
- 单元测试验证具体的示例和边界情况
