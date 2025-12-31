# CodePulse 软件说明文档（第2部分）

**版本**: 2.0.0  
**技术文档**  

---

## 📋 目录

### 第2部分（本文档）
6. [技术架构](#6-技术架构)
7. [开发指南](#7-开发指南)
8. [API文档](#8-api文档)
9. [性能优化](#9-性能优化)
10. [安全性说明](#10-安全性说明)

---

## 6. 技术架构

### 6.1 整体架构

#### 6.1.1 架构设计原则
- **模块化**: 功能模块独立，低耦合
- **可扩展**: 易于添加新功能
- **可维护**: 代码结构清晰，注释完整
- **高性能**: 优化关键路径，提升用户体验

#### 6.1.2 分层架构

```
┌─────────────────────────────────────────────────┐
│              Presentation Layer                  │
│              (UI/Pages/Components)               │
├─────────────────────────────────────────────────┤
│              Business Logic Layer                │
│              (Services/Managers)                 │
├─────────────────────────────────────────────────┤
│              Data Access Layer                   │
│         (Storage/Cache/Network)                  │
├─────────────────────────────────────────────────┤
│              Utility Layer                       │
│         (Utils/Logger/Router)                    │
├─────────────────────────────────────────────────┤
│              HarmonyOS Platform                  │
└─────────────────────────────────────────────────┘
```

### 6.2 核心模块设计

#### 6.2.1 UI层（Presentation Layer）

**页面结构**:
```typescript
// 页面基础结构
@Entry
@Component
struct PageName {
  // 状态管理
  @State private dataList: Array<Type> = []
  @State private isLoading: boolean = false
  
  // 生命周期
  aboutToAppear() {
    this.loadData()
  }
  
  // 数据加载
  private async loadData() {
    // 实现逻辑
  }
  
  // UI构建
  build() {
    Column() {
      // UI组件
    }
  }
}
```

**组件分类**:
- **通用组件** (`components/common/`)
  - `LoadingComponent.ets` - 加载组件
  - `ErrorComponent.ets` - 错误显示
  - `EmptyComponent.ets` - 空状态
  - `RefreshLayout.ets` - 下拉刷新
  - `CodeFileViewer.ets` - 代码查看器
  - `AdvancedMarkdownViewer.ets` - Markdown渲染

- **业务组件** (`components/repository/`, `components/user/`)
  - `RepositoryListItem.ets` - 仓库列表项
  - `UserProfileCard.ets` - 用户信息卡片
  - `DownloadTaskItem.ets` - 下载任务项

#### 6.2.2 业务逻辑层（Business Logic Layer）

**服务架构**:

**1. API服务** (`services/api/GitHubApiService.ets`)
```typescript
export class GitHubApiService {
  private static instance: GitHubApiService
  private httpClient: HttpClient
  
  // 单例模式
  static getInstance(): GitHubApiService {
    if (!GitHubApiService.instance) {
      GitHubApiService.instance = new GitHubApiService()
    }
    return GitHubApiService.instance
  }
  
  // API方法
  async searchRepositories(query: string): Promise<Repository[]>
  async getRepository(owner: string, repo: string): Promise<Repository>
  async getUserProfile(username: string): Promise<User>
  async getTrendingRepositories(): Promise<Repository[]>
}
```

**2. 收藏管理服务** (`services/favorite/FavoriteManager.ets`)
```typescript
export class FavoriteManager {
  private static instance: FavoriteManager
  private storageManager: StorageManager
  
  // CRUD操作
  async addFavorite(item: FavoriteItem): Promise<void>
  async removeFavorite(id: string): Promise<void>
  async updateFavorite(item: FavoriteItem): Promise<void>
  async queryFavorites(options?: QueryOptions): Promise<FavoriteItem[]>
  
  // 分类管理
  async getCategories(): Promise<FavoriteCategory[]>
  async addCategory(category: FavoriteCategory): Promise<void>
  async removeCategory(categoryName: string): Promise<void>
  
  // 统计功能
  async getStatistics(): Promise<FavoriteStatistics>
  async recordVisit(id: string): Promise<void>
}
```

**3. 离线管理服务** (`services/offline/OfflineManager.ets`)
```typescript
export class OfflineManager {
  private static instance: OfflineManager
  
  // 内容管理
  async saveOfflineContent(content: OfflineContent): Promise<void>
  async removeOfflineContent(id: string): Promise<void>
  async queryOfflineContents(options?: QueryOptions): Promise<OfflineContent[]>
  
  // 文件操作
  async downloadContent(url: string, path: string): Promise<void>
  async readContent(id: string): Promise<string>
  
  // 统计功能
  async getStatistics(): Promise<OfflineStatistics>
  async recordReadTime(id: string, duration: number): Promise<void>
}
```

**4. 统计分析服务** (`services/analytics/StatisticsService.ets`)
```typescript
export class StatisticsService {
  private static instance: StatisticsService
  
  // 综合统计
  async getComprehensiveStatistics(): Promise<ComprehensiveStatistics>
  
  // GitHub统计
  async getUserStatistics(username: string): Promise<UserStatistics>
  
  // 收藏分析
  async getFavoriteAnalytics(): Promise<FavoriteAnalytics>
  async calculateLanguageStats(): Promise<LanguageStatItem[]>
  
  // 离线分析
  async getOfflineAnalytics(): Promise<OfflineAnalytics>
  async getReadingTrend(): Promise<ReadingTrend[]>
}
```

**5. 缓存服务** (`services/cache/CacheManager.ets`)
```typescript
export class CacheManager {
  private static instance: CacheManager
  
  // 缓存操作
  async set<T>(key: string, value: T, ttl?: number): Promise<void>
  async get<T>(key: string): Promise<T | null>
  async has(key: string): Promise<boolean>
  async remove(key: string): Promise<void>
  async clear(): Promise<void>
  
  // 缓存策略
  async setWithExpiry(key: string, value: any, seconds: number): Promise<void>
  async isExpired(key: string): Promise<boolean>
}
```

**6. 下载服务** (`services/download/DownloadManager.ets`)
```typescript
export class DownloadManager {
  private static instance: DownloadManager
  private downloadQueue: DownloadTask[] = []
  
  // 任务管理
  async addTask(task: DownloadTask): Promise<string>
  async pauseTask(taskId: string): Promise<void>
  async resumeTask(taskId: string): Promise<void>
  async cancelTask(taskId: string): Promise<void>
  async removeTask(taskId: string): Promise<void>
  
  // 队列管理
  async getTaskList(): Promise<DownloadTask[]>
  async clearCompleted(): Promise<void>
  
  // 监听器
  onProgress(taskId: string, callback: ProgressCallback): void
  onComplete(taskId: string, callback: CompleteCallback): void
  onError(taskId: string, callback: ErrorCallback): void
}
```

#### 6.2.3 数据访问层（Data Access Layer）

**存储架构**:

**1. 本地存储** (`utils/storage/StorageManager.ets`)
```typescript
export class StorageManager {
  private static instance: StorageManager
  private preferences: preferences.Preferences
  
  // 初始化
  async init(): Promise<void>
  
  // 基础操作
  async save<T>(key: string, value: T): Promise<void>
  async load<T>(key: string): Promise<T | null>
  async remove(key: string): Promise<void>
  async clear(): Promise<void>
  
  // 批量操作
  async saveBatch(data: Record<string, any>): Promise<void>
  async loadBatch(keys: string[]): Promise<Record<string, any>>
  
  // 加密存储（敏感数据）
  async saveEncrypted(key: string, value: string): Promise<void>
  async loadEncrypted(key: string): Promise<string | null>
}
```

**2. 文件操作** (`utils/FileUtil.ets`)
```typescript
export class FileUtil {
  // 文件读写
  static async readFile(path: string): Promise<string>
  static async writeFile(path: string, content: string): Promise<void>
  static async deleteFile(path: string): Promise<void>
  static async exists(path: string): Promise<boolean>
  
  // 目录操作
  static async createDir(path: string): Promise<void>
  static async listDir(path: string): Promise<string[]>
  static async deleteDir(path: string): Promise<void>
  
  // 文件信息
  static async getFileSize(path: string): Promise<number>
  static async getFileInfo(path: string): Promise<FileInfo>
  
  // 文件类型
  static getFileType(filename: string): FileType
  static isTextFile(filename: string): boolean
  static isImageFile(filename: string): boolean
}
```

**3. 网络请求** (`utils/HttpClient.ets`)
```typescript
export class HttpClient {
  private static instance: HttpClient
  private baseUrl: string = 'https://api.github.com'
  
  // HTTP方法
  async get<T>(url: string, params?: Record<string, any>): Promise<T>
  async post<T>(url: string, data?: any): Promise<T>
  async put<T>(url: string, data?: any): Promise<T>
  async delete<T>(url: string): Promise<T>
  
  // 请求配置
  setHeader(key: string, value: string): void
  setTimeout(timeout: number): void
  
  // 拦截器
  addRequestInterceptor(interceptor: RequestInterceptor): void
  addResponseInterceptor(interceptor: ResponseInterceptor): void
  
  // 错误处理
  private handleError(error: any): never
}
```

#### 6.2.4 工具层（Utility Layer）

**1. 路由管理** (`utils/RouterUtil.ets`)
```typescript
export class RouterUtil {
  // 页面跳转
  static toPage(path: RoutePath, params?: Record<string, any>): void
  static replacePage(path: RoutePath, params?: Record<string, any>): void
  static back(): void
  static backWithParams(params: Record<string, any>): void
  
  // 页面栈管理
  static clear(): void
  static getStackLength(): number
  static canGoBack(): boolean
  
  // 参数获取
  static getParams<T>(): T
  static getParam<T>(key: string): T | undefined
}

// 路由路径枚举
export enum RoutePath {
  INDEX = 'pages/Index',
  TRENDING = 'pages/TrendingPage',
  FAVORITES = 'pages/FavoritesPage',
  REPOSITORY_DETAIL = 'pages/RepositoryDetailPage',
  USER_PROFILE = 'pages/UserProfilePage',
  SETTINGS = 'pages/SettingsPage',
  STATISTICS = 'pages/StatisticsPage',
  OFFLINE_CONTENTS = 'pages/OfflineContentsPage',
  OFFLINE_READER = 'pages/OfflineReaderPage'
}
```

**2. 日志工具** (`utils/logger/Logger.ets`)
```typescript
export class Logger {
  private domain: number = 0x0001
  private tag: string = 'CodePulse'
  
  // 日志级别
  debug(message: string, ...args: any[]): void
  info(message: string, ...args: any[]): void
  warn(message: string, ...args: any[]): void
  error(message: string, ...args: any[]): void
  
  // 创建子Logger
  child(tag: string): Logger
}

// 使用示例
const logger = new Logger()
const apiLogger = logger.child('API')
apiLogger.info('Fetching repositories')
```

**3. Toast工具** (`utils/ToastUtil.ets`)
```typescript
export class ToastUtil {
  private static instance: ToastUtil
  
  static getInstance(): ToastUtil
  
  // Toast显示
  success(message: string, duration?: number): void
  error(message: string, duration?: number): void
  info(message: string, duration?: number): void
  warning(message: string, duration?: number): void
  
  // 对话框
  showDialog(options: DialogOptions): void
  showConfirm(options: ConfirmOptions): Promise<boolean>
  
  // 菜单
  showActionMenu(options: MenuOptions): Promise<number>
}
```

### 6.3 数据模型

#### 6.3.1 GitHub数据模型 (`models/GitHubModels.ets`)

```typescript
// 仓库模型
export interface Repository {
  id: number
  name: string
  fullName: string
  owner: Owner
  description: string
  htmlUrl: string
  language: string
  stargazersCount: number
  forksCount: number
  watchersCount: number
  openIssuesCount: number
  topics: string[]
  createdAt: string
  updatedAt: string
  pushedAt: string
  size: number
  defaultBranch: string
  license?: License
  homepage?: string
  isPrivate: boolean
  isFork: boolean
}

// 用户模型
export interface User {
  id: number
  login: string
  name: string
  avatarUrl: string
  bio: string
  company: string
  location: string
  email: string
  blog: string
  twitterUsername: string
  publicRepos: number
  publicGists: number
  followers: number
  following: number
  createdAt: string
  updatedAt: string
}

// 仓库所有者
export interface Owner {
  id: number
  login: string
  avatarUrl: string
  htmlUrl: string
  type: 'User' | 'Organization'
}

// 许可证
export interface License {
  key: string
  name: string
  spdxId: string
  url: string
}

// 文件内容
export interface FileContent {
  name: string
  path: string
  sha: string
  size: number
  url: string
  htmlUrl: string
  gitUrl: string
  downloadUrl: string
  type: 'file' | 'dir'
  content?: string
  encoding?: string
}
```

#### 6.3.2 本地数据模型 (`models/LocalModels.ets`)

```typescript
// 收藏项
export interface FavoriteItem {
  id: string
  repositoryId: number
  name: string
  fullName: string
  owner: string
  description: string
  language: string
  stars: number
  forks: number
  category: string
  tags: string[]
  addTime: number
  lastVisitTime: number
  visitCount: number
  notes: string
}

// 收藏分类
export interface FavoriteCategory {
  name: string
  icon: string
  count: number
  color: string
  createdTime: number
}

// 收藏统计
export interface FavoriteStatistics {
  totalCount: number
  categoryCount: number
  tagCount: number
  totalVisits: number
  languageDistribution: LanguageStats[]
  categoryDistribution: CategoryStats[]
  recentAdded: FavoriteItem[]
  mostVisited: FavoriteItem[]
}

// 离线内容
export interface OfflineContent {
  id: string
  repositoryId: number
  repositoryName: string
  contentType: 'readme' | 'code' | 'file'
  fileName: string
  filePath: string
  localPath: string
  size: number
  downloadTime: number
  lastReadTime: number
  readCount: number
  readDuration: number
  language?: string
}

// 离线统计
export interface OfflineStatistics {
  totalCount: number
  totalSize: number
  totalReadTime: number
  readCount: number
  contentTypeDistribution: ContentTypeStats[]
  recentRead: OfflineContent[]
  mostRead: OfflineContent[]
}

// 下载任务
export interface DownloadTask {
  id: string
  url: string
  fileName: string
  filePath: string
  totalSize: number
  downloadedSize: number
  status: 'waiting' | 'downloading' | 'paused' | 'completed' | 'failed'
  startTime: number
  endTime?: number
  error?: string
  speed: number
}
```

### 6.4 状态管理

#### 6.4.1 应用级状态

```typescript
// 全局状态存储
export class AppStorage {
  // 主题模式
  @StorageLink('themeMode') static themeMode: 'light' | 'dark' | 'auto' = 'auto'
  
  // 用户Token
  @StorageLink('githubToken') static githubToken: string = ''
  
  // 用户信息
  @StorageLink('currentUser') static currentUser: User | null = null
  
  // 设置项
  @StorageLink('fontSize') static fontSize: number = 16
  @StorageLink('downloadPath') static downloadPath: string = '/Download/CodePulse'
}
```

#### 6.4.2 页面级状态

```typescript
@Component
struct PageComponent {
  // 本地状态
  @State private data: any[] = []
  @State private isLoading: boolean = false
  @State private error: string = ''
  
  // 从父组件接收
  @Prop parentData: any
  
  // 双向绑定
  @Link selectedItem: any
  
  // 全局状态
  @StorageLink('themeMode') themeMode: string = 'auto'
}
```

### 6.5 错误处理

#### 6.5.1 错误类型定义

```typescript
export enum ErrorCode {
  NETWORK_ERROR = 1000,
  API_ERROR = 2000,
  STORAGE_ERROR = 3000,
  PERMISSION_ERROR = 4000,
  FILE_ERROR = 5000,
  UNKNOWN_ERROR = 9999
}

export interface AppError {
  code: ErrorCode
  message: string
  detail?: any
  timestamp: number
}
```

#### 6.5.2 全局错误处理

```typescript
export class ErrorHandler {
  static handle(error: any): void {
    const appError = this.parseError(error)
    
    // 记录日志
    Logger.error('Error occurred', appError)
    
    // 显示错误提示
    this.showErrorToast(appError)
    
    // 上报错误（如有）
    this.reportError(appError)
  }
  
  private static parseError(error: any): AppError {
    // 解析错误
    return {
      code: ErrorCode.UNKNOWN_ERROR,
      message: error.message || 'Unknown error',
      detail: error,
      timestamp: Date.now()
    }
  }
  
  private static showErrorToast(error: AppError): void {
    const toast = ToastUtil.getInstance()
    toast.error(error.message)
  }
}
```

---

## 7. 开发指南

### 7.1 环境搭建

#### 7.1.1 安装DevEco Studio
1. 下载DevEco Studio（4.0+）
2. 安装HarmonyOS SDK
3. 配置环境变量

#### 7.1.2 克隆项目
```bash
git clone https://github.com/yourname/codepulse.git
cd codepulse
```

#### 7.1.3 安装依赖
```bash
# 使用ohpm安装依赖
ohpm install
```

#### 7.1.4 配置签名
1. 在AppGallery Connect创建应用
2. 生成证书和Profile
3. 配置`build-profile.json5`

### 7.2 项目结构

```
codepulse/
├── AppScope/                    # 应用级配置
│   ├── app.json5               # 应用配置
│   └── resources/              # 应用资源
├── entry/                      # 主模块
│   ├── src/
│   │   ├── main/
│   │   │   ├── ets/           # TypeScript代码
│   │   │   │   ├── components/ # 组件
│   │   │   │   ├── pages/     # 页面
│   │   │   │   ├── services/  # 服务
│   │   │   │   ├── models/    # 模型
│   │   │   │   ├── utils/     # 工具
│   │   │   │   └── constants/ # 常量
│   │   │   ├── resources/     # 资源文件
│   │   │   └── module.json5   # 模块配置
│   │   ├── ohosTest/          # 测试代码
│   │   └── mock/              # Mock数据
│   ├── build-profile.json5    # 构建配置
│   └── oh-package.json5       # 依赖配置
├── build-profile.json5        # 项目构建配置
├── hvigorfile.ts             # 构建脚本
└── oh-package.json5          # 项目依赖
```

### 7.3 开发规范

#### 7.3.1 命名规范

**文件命名**:
- 组件文件: `ComponentName.ets`（PascalCase）
- 页面文件: `PageName.ets`
- 工具类: `UtilName.ets`
- 服务类: `ServiceName.ets`

**变量命名**:
```typescript
// 常量: UPPER_SNAKE_CASE
const MAX_RETRY_COUNT = 3

// 变量/函数: camelCase
let userName = 'Alice'
function getUserInfo() {}

// 类/接口: PascalCase
class UserManager {}
interface UserData {}

// 私有成员: _camelCase
private _userId: string
```

#### 7.3.2 代码风格

**缩进**: 2个空格

**注释**:
```typescript
/**
 * 获取用户信息
 * @param userId 用户ID
 * @returns Promise<User> 用户信息
 * @throws Error 网络错误
 */
async function getUserInfo(userId: string): Promise<User> {
  // 实现逻辑
}
```

**组件结构**:
```typescript
@Component
export struct ComponentName {
  // 1. 状态属性
  @State private data: any = null
  
  // 2. 计算属性
  get displayName(): string {
    return this.data?.name || ''
  }
  
  // 3. 生命周期
  aboutToAppear() {}
  aboutToDisappear() {}
  
  // 4. 事件处理
  private handleClick() {}
  
  // 5. 私有方法
  private loadData() {}
  
  // 6. 构建器
  @Builder
  buildHeader() {}
  
  // 7. UI构建
  build() {
    Column() {
      // UI代码
    }
  }
}
```

#### 7.3.3 Git提交规范

```
<type>(<scope>): <subject>

<body>

<footer>
```

**类型(type)**:
- `feat`: 新功能
- `fix`: 修复bug
- `docs`: 文档更新
- `style`: 代码格式
- `refactor`: 重构
- `test`: 测试
- `chore`: 构建/工具

**示例**:
```
feat(favorite): 添加收藏分类功能

- 支持自定义分类
- 支持分类图标选择
- 支持分类排序

Closes #123
```

### 7.4 调试技巧

#### 7.4.1 日志调试
```typescript
import { Logger } from '../utils/logger/Logger'

const logger = new Logger().child('ComponentName')

logger.debug('Debug message', { data: someData })
logger.info('Info message')
logger.warn('Warning message')
logger.error('Error message', error)
```

#### 7.4.2 断点调试
1. 在DevEco Studio中设置断点
2. 启动调试模式（Debug）
3. 查看变量值、调用栈

#### 7.4.3 性能分析
1. 使用DevEco Studio的Profiler
2. 分析CPU、内存、网络
3. 优化性能瓶颈

### 7.5 测试

#### 7.5.1 单元测试
```typescript
import { describe, it, expect } from '@ohos/hypium'
import { FavoriteManager } from '../../main/ets/services/favorite/FavoriteManager'

export default function FavoriteManagerTest() {
  describe('FavoriteManager', () => {
    it('should add favorite successfully', async () => {
      const manager = FavoriteManager.getInstance()
      const item = {
        id: '1',
        repositoryId: 123,
        name: 'test-repo',
        // ...
      }
      
      await manager.addFavorite(item)
      const favorites = await manager.queryFavorites()
      
      expect(favorites.length).toBe(1)
      expect(favorites[0].id).toBe('1')
    })
  })
}
```

#### 7.5.2 UI测试
```typescript
import { Driver, ON } from '@ohos/UiTest'

describe('Index Page UI Test', () => {
  it('should display trending button', async () => {
    let driver = await Driver.create()
    let trendingBtn = await driver.findComponent(ON.text('热门'))
    expect(await trendingBtn.isEnabled()).assertTrue()
  })
})
```

### 7.6 构建与发布

#### 7.6.1 调试构建
```bash
# 清理
hvigorw clean

# 编译
hvigorw assembleHap

# 安装到设备
hdc install entry-default-unsigned.hap
```

#### 7.6.2 发布构建
```bash
# 发布模式构建
hvigorw --mode project -p product=default -p buildMode=release assembleApp

# 输出位置
# entry/build/default/outputs/default/entry-default-signed.hap
```

#### 7.6.3 发布流程
1. 更新版本号（`app.json5`, `module.json5`）
2. 更新版本说明
3. 构建签名版本
4. 上传到AppGallery Connect
5. 填写发布信息
6. 提交审核
7. 发布

---

## 8. API文档

### 8.1 GitHub API

#### 8.1.1 基础信息
- **Base URL**: `https://api.github.com`
- **认证方式**: Personal Access Token
- **速率限制**: 
  - 未认证: 60次/小时
  - 认证: 5000次/小时

#### 8.1.2 常用接口

**搜索仓库**:
```
GET /search/repositories
Parameters:
  - q: 搜索关键词
  - sort: 排序方式(stars, forks, updated)
  - order: 排序顺序(asc, desc)
  - per_page: 每页数量(1-100)
  - page: 页码

Response: {
  total_count: number
  items: Repository[]
}
```

**获取仓库详情**:
```
GET /repos/{owner}/{repo}

Response: Repository
```

**获取仓库README**:
```
GET /repos/{owner}/{repo}/readme

Response: {
  name: string
  path: string
  content: string (base64)
  encoding: 'base64'
}
```

**获取文件内容**:
```
GET /repos/{owner}/{repo}/contents/{path}

Response: FileContent | FileContent[]
```

**获取用户信息**:
```
GET /users/{username}

Response: User
```

**获取用户仓库**:
```
GET /users/{username}/repos
Parameters:
  - type: all, owner, member
  - sort: created, updated, pushed, full_name
  - direction: asc, desc

Response: Repository[]
```

**获取热门趋势**:
```
(第三方API)
GET https://github-trending-api.now.sh/repositories
Parameters:
  - language: 编程语言
  - since: daily, weekly, monthly

Response: Repository[]
```

### 8.2 本地API

#### 8.2.1 收藏管理API

**FavoriteManager**:
```typescript
// 添加收藏
addFavorite(item: FavoriteItem): Promise<void>

// 删除收藏
removeFavorite(id: string): Promise<void>

// 更新收藏
updateFavorite(item: Partial<FavoriteItem> & { id: string }): Promise<void>

// 查询收藏
queryFavorites(options?: {
  category?: string
  language?: string
  searchKeyword?: string
  sortBy?: 'addTime' | 'visitTime' | 'visitCount' | 'stars'
  sortOrder?: 'asc' | 'desc'
}): Promise<FavoriteItem[]>

// 获取单个收藏
getFavorite(id: string): Promise<FavoriteItem | null>

// 获取分类列表
getCategories(): Promise<FavoriteCategory[]>

// 添加分类
addCategory(category: FavoriteCategory): Promise<void>

// 删除分类
removeCategory(name: string): Promise<void>

// 记录访问
recordVisit(id: string): Promise<void>

// 获取统计
getStatistics(): Promise<FavoriteStatistics>
```

#### 8.2.2 离线管理API

**OfflineManager**:
```typescript
// 保存离线内容
saveOfflineContent(content: OfflineContent): Promise<void>

// 删除离线内容
removeOfflineContent(id: string): Promise<void>

// 查询离线内容
queryOfflineContents(options?: {
  contentType?: 'readme' | 'code' | 'file'
  searchKeyword?: string
}): Promise<OfflineContent[]>

// 读取内容
readContent(id: string): Promise<string>

// 记录阅读时长
recordReadTime(id: string, duration: number): Promise<void>

// 获取统计
getStatistics(): Promise<OfflineStatistics>
```

#### 8.2.3 统计分析API

**StatisticsService**:
```typescript
// 获取综合统计
getComprehensiveStatistics(): Promise<ComprehensiveStatistics>

// 获取用户统计
getUserStatistics(username: string): Promise<UserStatistics>

// 获取收藏分析
getFavoriteAnalytics(): Promise<FavoriteAnalytics>

// 计算语言统计
calculateLanguageStats(): Promise<LanguageStatItem[]>

// 获取Top仓库
getTopRepositories(sortBy: 'stars' | 'visits' | 'readTime', limit: number): Promise<RepositoryStatItem[]>

// 获取离线分析
getOfflineAnalytics(): Promise<OfflineAnalytics>
```

---

## 9. 性能优化

### 9.1 启动优化

**延迟加载**:
```typescript
// 非关键模块延迟初始化
aboutToAppear() {
  // 立即加载关键数据
  this.loadCriticalData()
  
  // 延迟加载非关键数据
  setTimeout(() => {
    this.loadNonCriticalData()
  }, 500)
}
```

**预加载**:
```typescript
// 预加载下一页数据
private async preloadNextPage() {
  const nextPage = this.currentPage + 1
  const data = await this.apiService.getData(nextPage)
  this.cache.set(`page_${nextPage}`, data)
}
```

### 9.2 列表优化

**虚拟滚动**:
```typescript
List() {
  LazyForEach(this.dataSource, (item: Item) => {
    ListItem() {
      ItemComponent({ data: item })
    }
  })
}
.cachedCount(5) // 缓存5个
```

**图片优化**:
```typescript
Image(url)
  .objectFit(ImageFit.Cover)
  .width(100)
  .height(100)
  .interpolation(ImageInterpolation.Low) // 低质量插值，提升性能
```

### 9.3 内存优化

**及时释放**:
```typescript
aboutToDisappear() {
  // 清理资源
  this.subscription?.unsubscribe()
  this.timer && clearTimeout(this.timer)
}
```

**大对象优化**:
```typescript
// 使用对象池
class ObjectPool<T> {
  private pool: T[] = []
  
  acquire(): T {
    return this.pool.pop() || this.create()
  }
  
  release(obj: T): void {
    this.reset(obj)
    this.pool.push(obj)
  }
}
```

### 9.4 网络优化

**请求合并**:
```typescript
// 批量请求
async fetchMultiple(ids: string[]): Promise<Data[]> {
  const promises = ids.map(id => this.fetchOne(id))
  return Promise.all(promises)
}
```

**请求缓存**:
```typescript
async fetchWithCache<T>(key: string, fetcher: () => Promise<T>, ttl: number = 3600): Promise<T> {
  // 检查缓存
  const cached = await this.cache.get<T>(key)
  if (cached) {
    return cached
  }
  
  // 请求数据
  const data = await fetcher()
  
  // 缓存数据
  await this.cache.set(key, data, ttl)
  
  return data
}
```

### 9.5 渲染优化

**条件渲染**:
```typescript
build() {
  Column() {
    if (this.isLoading) {
      LoadingComponent()
    } else if (this.error) {
      ErrorComponent()
    } else if (this.data.length === 0) {
      EmptyComponent()
    } else {
      DataList({ data: this.data })
    }
  }
}
```

**Builder优化**:
```typescript
@Builder
buildItem(item: Item) {
  // 复用Builder减少重复代码
  Row() {
    Text(item.name)
  }
}

build() {
  List() {
    ForEach(this.items, (item: Item) => {
      ListItem() {
        this.buildItem(item)
      }
    })
  }
}
```

---

## 10. 安全性说明

### 10.1 数据加密

#### 10.1.1 Token加密存储
```typescript
// 加密存储GitHub Token
async saveToken(token: string): Promise<void> {
  const encrypted = await this.encrypt(token)
  await this.storage.save('github_token', encrypted)
}

// 解密读取Token
async loadToken(): Promise<string> {
  const encrypted = await this.storage.load('github_token')
  return await this.decrypt(encrypted)
}

private async encrypt(text: string): Promise<string> {
  // 使用AES加密
  // 实现细节...
}

private async decrypt(encrypted: string): Promise<string> {
  // AES解密
  // 实现细节...
}
```

### 10.2 网络安全

#### 10.2.1 HTTPS通信
- 所有API请求使用HTTPS
- 验证服务器证书
- 防止中间人攻击

#### 10.2.2 请求签名
```typescript
private signRequest(url: string, params: any): string {
  const timestamp = Date.now()
  const nonce = this.generateNonce()
  const signature = this.generateSignature(url, params, timestamp, nonce)
  
  return signature
}
```

### 10.3 权限控制

#### 10.3.1 最小权限原则
- 仅申请必需权限
- 使用时申请权限
- 说明权限用途

#### 10.3.2 权限检查
```typescript
async requestStoragePermission(): Promise<boolean> {
  const hasPermission = await this.checkPermission('ohos.permission.WRITE_USER_STORAGE')
  
  if (hasPermission) {
    return true
  }
  
  // 请求权限
  const result = await this.requestPermission('ohos.permission.WRITE_USER_STORAGE')
  return result === PermissionStatus.GRANTED
}
```

### 10.4 输入验证

```typescript
function validateInput(input: string): boolean {
  // 防止注入攻击
  const pattern = /^[a-zA-Z0-9_-]+$/
  return pattern.test(input)
}

function sanitizeInput(input: string): string {
  // 清理输入
  return input.trim().replace(/[<>]/g, '')
}
```

### 10.5 代码混淆

**构建配置**:
```json5
{
  "buildOption": {
    "arkOptions": {
      "obfuscation": {
        "ruleOptions": {
          "enable": true,
          "files": ["obfuscation-rules.txt"]
        }
      }
    }
  }
}
```

### 10.6 数据备份

```typescript
// 导出数据
async exportData(): Promise<string> {
  const data = {
    favorites: await this.favoriteManager.queryFavorites(),
    settings: await this.loadSettings(),
    version: APP_VERSION
  }
  
  return JSON.stringify(data)
}

// 导入数据
async importData(jsonData: string): Promise<void> {
  const data = JSON.parse(jsonData)
  
  // 验证版本
  if (!this.validateVersion(data.version)) {
    throw new Error('Incompatible data version')
  }
  
  // 恢复数据
  await this.restoreData(data)
}
```

---

## 📝 附录

### A. 常见问题

**Q: 如何获取GitHub Token?**  
A: 登录GitHub → Settings → Developer settings → Personal access tokens → Generate new token

**Q: Token需要哪些权限?**  
A: repo(可选), read:user, read:org(可选)

**Q: 如何清除缓存?**  
A: 设置 → 存储管理 → 清理缓存

**Q: 如何备份数据?**  
A: 设置 → 数据管理 → 导出数据

### B. 更新日志

**v2.0.0 (2025-10-28)**
- 新增收藏系统
- 新增离线阅读
- 新增数据统计
- UI/UX优化
- 品牌升级

**v1.0.0 (2025)**
- 初始发布

### C. 贡献指南

欢迎贡献代码！请遵循以下流程：
1. Fork项目
2. 创建功能分支
3. 提交代码
4. 发起Pull Request

### D. 许可证

本项目采用 MIT License

---

**文档版本**: 2.0  
**更新日期**: 2025年10月28日

