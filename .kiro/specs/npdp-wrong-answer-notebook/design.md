# 技术设计文档 — NPDP 错题本应用

## 概述

NPDP 错题本是一个纯前端单页应用（SPA），帮助 NPDP 备考用户录入、管理和复习在光环云课堂在线题库中做错的题目。应用将错题关联到《产品经理认证（NPDP）知识体系指南（第2版）》的章节结构，通过图表分析薄弱知识点，并提供复习辅助功能。

所有数据存储在浏览器 IndexedDB 中，无需后端服务。支持 JSON 格式的数据导入导出，确保往返一致性。

### 技术选型

| 类别 | 选择 | 理由 |
|------|------|------|
| 框架 | React 18 + TypeScript | 组件化开发，类型安全 |
| 构建工具 | Vite | 快速开发体验 |
| 路由 | React Router v6 | SPA 页面导航 |
| 状态管理 | Zustand | 轻量级，适合中小型应用 |
| 本地存储 | Dexie.js (IndexedDB) | 类型友好的 IndexedDB 封装 |
| 图表 | ECharts | 丰富的图表类型，中文支持好 |
| UI 组件 | Ant Design | 成熟的中文 UI 组件库 |
| 测试 | Vitest + fast-check | 单元测试 + 属性测试 |

## 架构

### 整体架构

应用采用分层架构，自上而下分为：

```
┌─────────────────────────────────────┐
│           页面层 (Pages)             │
│  错题录入 | 错题列表 | 分析 | 复习    │
├─────────────────────────────────────┤
│         组件层 (Components)          │
│  表单 | 列表 | 图表 | 知识树选择器    │
├─────────────────────────────────────┤
│         状态层 (Store - Zustand)     │
│  错题状态 | 复习会话状态 | UI 状态    │
├─────────────────────────────────────┤
│         服务层 (Services)            │
│  错题服务 | 分析服务 | 导入导出服务    │
├─────────────────────────────────────┤
│         数据层 (Data - Dexie.js)     │
│  IndexedDB: 错题表 | 复习记录表      │
├─────────────────────────────────────┤
│         常量层 (Constants)           │
│  NPDP 知识体系树数据                 │
└─────────────────────────────────────┘
```

### 页面路由

```mermaid
graph LR
    A["/"] --> B["/questions - 错题列表"]
    A --> C["/questions/new - 录入错题"]
    A --> D["/questions/:id - 错题详情"]
    A --> E["/questions/:id/edit - 编辑错题"]
    A --> F["/analysis - 薄弱点分析"]
    A --> G["/review - 复习会话"]
    A --> H["/settings - 数据导入导出"]
```


## 组件与接口

### 核心服务接口

```typescript
// 错题服务
interface QuestionService {
  create(input: CreateQuestionInput): Promise<WrongAnswer>;
  update(id: string, input: UpdateQuestionInput): Promise<WrongAnswer>;
  delete(id: string): Promise<void>;
  getById(id: string): Promise<WrongAnswer | undefined>;
  list(filter?: QuestionFilter): Promise<WrongAnswer[]>;
}

// 分析服务
interface AnalysisService {
  getDistributionByArea(): Promise<AreaDistribution[]>;
  getDistributionByPoint(): Promise<PointDistribution[]>;
  getWeakAreas(): Promise<WeakArea[]>;
  getTopWeakPoints(limit: number): Promise<PointDistribution[]>;
}

// 复习服务
interface ReviewService {
  startSession(config: ReviewConfig): Promise<ReviewSession>;
  submitAnswer(sessionId: string, questionId: string, answer: string): Promise<AnswerResult>;
  endSession(sessionId: string): Promise<SessionSummary>;
}

// 导入导出服务
interface ImportExportService {
  exportToJSON(): Promise<string>;
  importFromJSON(jsonString: string): Promise<ImportResult>;
  validateJSON(jsonString: string): ValidationResult;
}
```

### 知识体系树选择器组件

```typescript
interface KnowledgeTreeSelectorProps {
  value: string[];                    // 已选知识点 ID 列表
  onChange: (ids: string[]) => void;  // 选择变更回调
  multiple?: boolean;                 // 是否多选，默认 true
}
```

该组件以树形结构展示 NPDP 七大知识领域及其子知识点，支持展开/折叠和多选。

### 薄弱点分析图表组件

```typescript
interface AnalysisChartProps {
  data: AreaDistribution[];
  onAreaClick?: (areaId: string) => void;  // 点击知识领域展开明细
}
```

使用 ECharts 渲染柱状图和饼图，展示各知识领域的错题分布。

### 复习会话组件

```typescript
interface ReviewSessionProps {
  session: ReviewSession;
  onAnswer: (questionId: string, answer: string) => void;
  onComplete: () => void;
}
```

逐题展示错题，隐藏答案，用户提交后即时反馈。

## 数据模型

### 错题记录 (WrongAnswer)

```typescript
interface WrongAnswer {
  id: string;                    // UUID
  stem: string;                  // 题干（必填）
  options: Option[];             // 选项列表
  userAnswer: string;            // 用户选择的答案
  correctAnswer: string;         // 正确答案（必填）
  explanation: string;           // 题目解析
  knowledgePointIds: string[];   // 关联知识点 ID 列表
  notes: string;                 // 个人备注（可选）
  createdAt: number;             // 录入时间戳
  updatedAt: number;             // 更新时间戳
  reviewCount: number;           // 复习次数
  lastReviewedAt: number | null; // 最近复习时间
}

interface Option {
  label: string;  // 选项标签，如 "A", "B", "C", "D"
  content: string; // 选项内容
}
```

### 复习会话 (ReviewSession)

```typescript
interface ReviewSession {
  id: string;
  questionIds: string[];         // 本次复习的题目 ID 列表
  answers: Record<string, string>; // 用户本次作答 { questionId: answer }
  results: Record<string, boolean>; // 作答结果 { questionId: isCorrect }
  startedAt: number;
  completedAt: number | null;
}
```

### 知识体系树 (KnowledgeTree)

```typescript
interface KnowledgeArea {
  id: string;           // 如 "chapter-1"
  name: string;         // 如 "新产品开发战略"
  chapter: number;      // 章节号
  children: KnowledgePoint[];
}

interface KnowledgePoint {
  id: string;           // 如 "chapter-1-1"
  name: string;         // 如 "创新战略"
  parentId: string;     // 父知识领域 ID
}
```

知识体系树作为静态常量内置于应用中，不存储在 IndexedDB。

### IndexedDB 数据库结构

使用 Dexie.js 定义：

```typescript
class AppDatabase extends Dexie {
  wrongAnswers!: Table<WrongAnswer, string>;
  reviewSessions!: Table<ReviewSession, string>;

  constructor() {
    super('npdp-wrong-answer-notebook');
    this.version(1).stores({
      wrongAnswers: 'id, createdAt, *knowledgePointIds',
      reviewSessions: 'id, startedAt'
    });
  }
}
```

### JSON 导入导出 Schema

```typescript
interface ExportData {
  version: string;              // Schema 版本号，如 "1.0"
  exportedAt: number;           // 导出时间戳
  wrongAnswers: WrongAnswer[];  // 错题数据
  reviewSessions: ReviewSession[]; // 复习记录
}
```

导入时进行 Schema 校验：检查 `version` 字段存在、`wrongAnswers` 为数组、每条记录包含必填字段（`id`、`stem`、`correctAnswer`、`createdAt`）。


## 正确性属性

*正确性属性是在系统所有有效执行中都应成立的特征或行为——本质上是对系统应做什么的形式化陈述。属性是人类可读规格说明与机器可验证正确性保证之间的桥梁。*

### 属性 1：错题创建验证与完整性

*对于任意* 错题录入输入，当题干和正确答案均非空时，系统应成功创建错题记录，且该记录包含有效的 `createdAt` 时间戳；当题干或正确答案为空时，系统应拒绝创建。备注字段无论是否提供，均不影响创建结果。

**验证需求：1.2, 1.3, 1.5**

### 属性 2：按知识领域筛选正确性

*对于任意* 错题集合和任意选定的知识领域，按该知识领域筛选后的结果中，每条错题都应至少关联到该知识领域下的一个知识点。

**验证需求：3.2**

### 属性 3：按时间倒序排列

*对于任意* 错题集合，按录入时间排序后，列表中每条记录的 `createdAt` 时间戳应大于或等于其后一条记录的时间戳。

**验证需求：3.3**

### 属性 4：删除后不可查询

*对于任意* 已存在的错题记录，执行删除操作后，通过该错题 ID 查询应返回空结果，且错题列表中不再包含该记录。

**验证需求：3.5**

### 属性 5：知识领域统计正确性

*对于任意* 错题集合，各知识领域的错题数量统计之和应大于或等于错题总数（因一题可关联多个知识点），且知识点统计结果应按错题数量降序排列。

**验证需求：4.1, 4.2**

### 属性 6：重点复习领域阈值判断

*对于任意* 错题分布，当某知识领域的错题数量占总错题数量的比例超过 20% 时，该领域应被标记为重点复习领域；比例不超过 20% 时，不应被标记。

**验证需求：4.4**

### 属性 7：复习答案判断与正确率计算

*对于任意* 复习会话中的题目和用户答案，当用户答案等于正确答案时应标记为正确，否则标记为错误。会话完成后的正确率应等于正确题数除以总题数。

**验证需求：5.3, 5.4**

### 属性 8：复习次数与时间更新

*对于任意* 错题记录，每完成一次复习后，该错题的 `reviewCount` 应递增 1，`lastReviewedAt` 应更新为本次复习的时间。

**验证需求：5.5**

### 属性 9：薄弱点复习优先级排序

*对于任意* 错题集合，当用户选择按薄弱点复习时，生成的复习题目集中，来自错题数量较多的知识领域的题目应排在来自错题数量较少的知识领域的题目之前。

**验证需求：5.6**

### 属性 10：导出 JSON Schema 合规性

*对于任意* 有效的错题数据集合，导出的 JSON 字符串应符合预定义的 ExportData Schema：包含 `version` 字段、`exportedAt` 时间戳、`wrongAnswers` 数组，且每条错题记录包含所有必填字段。

**验证需求：6.3, 7.2**

### 属性 11：数据导入合并完整性

*对于任意* 现有错题数据集合和任意有效的导入数据集合，导入合并后的数据应包含现有数据和导入数据中的所有错题记录。

**验证需求：6.4**

### 属性 12：导入导出往返一致性

*对于任意* 有效的错题数据集合，将数据导出为 JSON 后再导入，产生的错题记录应与原始数据在所有字段上等价。

**验证需求：7.1, 7.3**

### 属性 13：非法 JSON 输入拒绝与错误描述

*对于任意* 不符合预定义 Schema 的 JSON 输入，解析器应返回失败结果，且错误信息应包含具体的错误位置或原因描述。

**验证需求：6.5, 7.4**


## 错误处理

### 数据验证错误

| 场景 | 处理方式 |
|------|----------|
| 题干为空 | 表单字段旁显示"请输入题干"提示，阻止提交 |
| 正确答案为空 | 表单字段旁显示"请选择正确答案"提示，阻止提交 |
| 未关联知识点 | 弹出提示"建议关联知识点以便分析"，允许跳过 |

### 数据导入错误

| 场景 | 处理方式 |
|------|----------|
| JSON 解析失败 | 显示"文件格式错误，请确认为有效的 JSON 文件" |
| Schema 不匹配 | 显示具体的字段缺失或类型错误信息，如"缺少必填字段: stem" |
| 版本不兼容 | 显示"数据版本不兼容，当前支持版本: 1.0" |
| 文件过大 | 限制导入文件大小（建议 10MB），超出时提示 |

### IndexedDB 错误

| 场景 | 处理方式 |
|------|----------|
| 存储空间不足 | 提示用户清理浏览器数据或导出备份 |
| 数据库打开失败 | 提示用户检查浏览器隐私设置，提供降级到 localStorage 的选项 |
| 读写操作失败 | 重试一次，仍失败则显示错误提示并建议刷新页面 |

### 复习会话错误

| 场景 | 处理方式 |
|------|----------|
| 无可复习的错题 | 显示"暂无错题可复习，请先录入错题" |
| 会话中途刷新 | 自动保存当前进度到 IndexedDB，刷新后恢复 |

## 测试策略

### 属性测试（Property-Based Testing）

使用 `fast-check` 库进行属性测试，每个属性测试至少运行 100 次迭代。

属性测试覆盖设计文档中定义的 13 个正确性属性，重点关注：

- **数据验证逻辑**：错题创建的输入验证（属性 1）
- **筛选与排序逻辑**：知识领域筛选、时间排序（属性 2, 3）
- **统计计算逻辑**：知识领域分布统计、阈值判断（属性 5, 6）
- **复习逻辑**：答案判断、正确率计算、优先级排序（属性 7, 8, 9）
- **序列化往返**：JSON 导入导出的往返一致性（属性 10, 11, 12, 13）

每个属性测试需标注对应的设计属性编号：
```
// Feature: npdp-wrong-answer-notebook, Property 12: 导入导出往返一致性
```

### 单元测试

使用 Vitest 进行单元测试，覆盖：

- 表单组件渲染和交互
- 知识体系树选择器的展开/折叠行为
- 错题详情页的字段展示
- 复习会话的 UI 状态切换（隐藏/显示答案）
- 图表组件的数据映射
- 删除确认对话框的交互

### 集成测试

- IndexedDB 数据持久化：创建、读取、更新、删除操作
- 应用重新加载后数据恢复
- 文件导入导出的端到端流程

### 测试工具配置

```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
    include: ['src/**/*.{test,spec}.{ts,tsx}'],
  },
});
```

属性测试使用 `fast-check` 的 `fc.assert` 和 `fc.property`，配置最少 100 次迭代：
```typescript
fc.assert(
  fc.property(arbitraryWrongAnswer, (wa) => {
    // 属性断言
  }),
  { numRuns: 100 }
);
```
