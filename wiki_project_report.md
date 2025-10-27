# Django百度百科风格商易项目学习总结报告

## 1. 需求分析

### 1.1 项目概述
百度百科风格商易项目是一个知识管理平台，旨在提供商业领域知识的创建、浏览、搜索和讨论功能，类似于百度百科但专注于商业内容。

### 1.2 功能需求
- **词条管理**：创建、编辑、浏览百科词条
- **分类系统**：支持多级分类结构，便于内容组织
- **搜索功能**：全文搜索词条内容
- **评论系统**：用户可以对词条进行评论和回复
- **关联词条**：建立词条间的关联关系
- **热门推荐**：展示热门和最新词条
- **用户认证**：支持用户注册、登录和权限管理

### 1.3 技术要求
- **后端**：Django框架
- **数据库**：SQLite（开发环境）
- **前端**：Vue + React混合开发
- **富文本编辑**：CKEditor

## 2. 模块内容

### 2.1 核心Django组件

#### 2.1.1 模型层（models.py）
- **Category模型**：管理分类信息，支持层级结构
- **Entry模型**：存储词条核心数据，包含标题、内容、状态等
- **RelatedEntry模型**：管理词条间的关联关系
- **Comment模型**：处理用户评论和回复功能
- **WikiConfig模型**：管理站点配置信息

#### 2.1.2 视图层（views.py）
- **首页视图**：展示最新和热门词条
- **列表视图**：支持分类筛选的词条列表
- **详情视图**：展示单个词条的完整信息
- **搜索视图**：实现全文搜索功能
- **评论视图**：处理用户评论提交
- **API视图**：提供数据接口支持

#### 2.1.3 URL路由（urls.py）
- 配置所有页面路径映射
- 集成用户认证系统路由
- 设置API接口路由

### 2.2 项目结构
```
20231201015zhangna/
├── mysite/                  # 主应用
│   ├── __init__.py         # 应用包标识
│   ├── models.py           # 数据模型定义
│   ├── views.py            # 视图函数
│   ├── urls.py             # URL路由配置
│   ├── settings.py         # 项目配置
│   └── wsgi.py             # Web服务器入口
├── templates/              # 模板文件
│   └── wiki/              # 应用模板
├── static/                 # 静态资源
├── media/                  # 媒体文件
└── db.sqlite3              # 数据库文件
```

## 3. 数据库设计（E-R图）

### 3.1 实体关系图

```
+----------------+       +----------------+       +----------------+
|   User         |       |    Entry       |       |    Category    |
+----------------+       +----------------+       +----------------+
| id (PK)        |<----->| id (PK)        |<----->| id (PK)        |
| username       |       | title          |       | name           |
| password       |       | slug           |       | slug           |
| email          |       | content        |       | parent (FK)    |
| ...            |       | summary        |       | ...            |
+----------------+       | author (FK)    |       +----------------+
        ^                | category (FK)  |
        |                | status         |
        |                | view_count     |
        |                | create_time    |
        |                | update_time    |
        |                +----------------+
        |                         ^
        |                         |
+----------------+       +----------------+
|   Comment      |       | RelatedEntry   |
+----------------+       +----------------+
| id (PK)        |       | id (PK)        |
| content        |       | entry (FK)     |
| user (FK)      |       | related_entry  |
| entry (FK)     |       | (FK to Entry)  |
| parent (FK)    |       +----------------+
| create_time    |
+----------------+
```

### 3.2 字段说明

**User（用户表）**
- id：主键，用户唯一标识
- username：用户名
- password：密码（加密存储）
- email：电子邮箱

**Category（分类表）**
- id：主键，分类唯一标识
- name：分类名称
- slug：URL友好的别名
- parent：父分类（自关联，支持层级结构）
- create_time：创建时间
- update_time：更新时间

**Entry（词条表）**
- id：主键，词条唯一标识
- title：词条标题
- slug：URL友好的别名
- content：词条内容（富文本）
- summary：词条摘要
- author：创建者（外键关联User）
- category：所属分类（外键关联Category）
- status：状态（草稿/已发布）
- view_count：浏览次数
- create_time：创建时间
- update_time：更新时间

**Comment（评论表）**
- id：主键，评论唯一标识
- content：评论内容
- user：评论用户（外键关联User）
- entry：所属词条（外键关联Entry）
- parent：父评论（自关联，支持回复）
- create_time：评论时间

**RelatedEntry（关联词条表）**
- id：主键，关联关系唯一标识
- entry：主词条（外键关联Entry）
- related_entry：关联词条（外键关联Entry）

## 4. 功能实现

### 4.1 数据模型实现

**核心模型代码示例**：
```python
# 词条模型
class Entry(models.Model):
    STATUS_CHOICES = (
        ('draft', '草稿'),
        ('published', '已发布'),
    )
    
    title = models.CharField(max_length=200, verbose_name='词条标题')
    slug = models.SlugField(max_length=200, unique=True, verbose_name='URL别名')
    content = RichTextField(verbose_name='词条内容')
    summary = models.TextField(max_length=500, blank=True, verbose_name='词条摘要')
    author = models.ForeignKey(User, on_delete=models.CASCADE, verbose_name='创建者')
    category = models.ForeignKey(Category, on_delete=models.CASCADE, verbose_name='所属分类')
    status = models.CharField(max_length=10, choices=STATUS_CHOICES, default='draft', verbose_name='状态')
    view_count = models.IntegerField(default=0, verbose_name='浏览次数')
    create_time = models.DateTimeField(auto_now_add=True, verbose_name='创建时间')
    update_time = models.DateTimeField(auto_now=True, verbose_name='更新时间')
    
    class Meta:
        verbose_name = '词条'
        verbose_name_plural = '词条管理'
        ordering = ['-update_time']
    
    def __str__(self):
        return self.title
```

### 4.2 视图功能实现

**词条详情视图代码**：
```python
def entry_detail(request, slug):
    # 获取指定词条
    entry = get_object_or_404(Entry, slug=slug, status='published')
    
    # 增加浏览次数
    entry.view_count += 1
    entry.save()
    
    # 获取相关词条
    related_entries = [re.related_entry for re in RelatedEntry.objects.filter(entry=entry)]
    
    # 获取评论（仅显示顶级评论）
    comments = Comment.objects.filter(entry=entry, parent=None).order_by('create_time')
    
    context = {
        'entry': entry,
        'related_entries': related_entries,
        'comments': comments,
    }
    
    return render(request, 'wiki/entry_detail.html', context)
```

### 4.3 URL路由配置

**核心路由配置**：
```python
urlpatterns = [
    # 首页
    path('', views.home, name='home'),
    
    # 词条列表
    path('entries/', views.entry_list, name='entry_list'),
    
    # 分类词条列表
    path('category/<slug:category_slug>/', views.entry_list, name='entry_list_by_category'),
    
    # 词条详情
    path('entry/<slug:slug>/', views.entry_detail, name='entry_detail'),
    
    # 搜索
    path('search/', views.search, name='search'),
    
    # 添加评论
    path('entry/<int:entry_id>/comment/', views.add_comment, name='add_comment'),
    
    # API接口
    path('api/popular-entries/', views.api_popular_entries, name='api_popular_entries'),
]
```

## 5. 核心功能代码分析

### 5.1 词条展示功能实现

**功能说明**：展示百科词条的详细内容，包括基本信息、正文、相关词条和评论。

**核心代码**：
```python
def entry_detail(request, slug):
    # 获取指定词条
    entry = get_object_or_404(Entry, slug=slug, status='published')
    
    # 增加浏览次数
    entry.view_count += 1
    entry.save()
    
    # 获取相关词条
    related_entries = [re.related_entry for re in RelatedEntry.objects.filter(entry=entry)]
    
    # 获取评论（仅显示顶级评论）
    comments = Comment.objects.filter(entry=entry, parent=None).order_by('create_time')
    
    context = {
        'entry': entry,
        'related_entries': related_entries,
        'comments': comments,
    }
    
    return render(request, 'wiki/entry_detail.html', context)
```

**调用流程**：
1. 用户通过URL访问词条详情页 `/entry/词条别名/`
2. URL路由解析，调用 `entry_detail` 视图函数
3. 视图函数查询数据库获取词条信息
4. 更新词条浏览次数
5. 查询相关词条和评论数据
6. 渲染模板并返回HTML响应

**流程示例图**：
```
+------------------+       +------------------+       +------------------+
|                  |       |                  |       |                  |
|   用户浏览器      |------>|   Django路由     |------>| entry_detail视图 |
|                  |       |                  |       |                  |
+------------------+       +------------------+       +--------+---------+
                                                              |
                                                              v
+------------------+       +------------------+       +------------------+
|                  |<------|                  |<------|                  |
|   模板渲染        |       |   数据库操作     |       |  数据处理        |
|                  |       |                  |       |                  |
+------------------+       +------------------+       +------------------+
```

## 6. 项目运行与测试

### 6.1 安装依赖
```bash
pip install django ckeditor
```

### 6.2 数据库迁移
```bash
python manage.py makemigrations
python manage.py migrate
```

### 6.3 创建管理员账户
```bash
python manage.py createsuperuser
```

### 6.4 启动开发服务器
```bash
python manage.py runserver
```

## 7. 总结与展望

### 7.1 完成的工作
- 设计并实现了完整的数据模型
- 实现了核心视图功能
- 配置了URL路由系统
- 设置了项目基础配置

### 7.2 改进方向
- 添加用户权限管理
- 优化搜索功能，支持高级搜索
- 实现词条编辑历史记录
- 增强前端交互体验
- 添加词条版本控制

### 7.3 学习心得
通过本次项目实践，深入理解了Django框架的MVT架构模式，掌握了数据模型设计、视图函数实现和URL路由配置等核心概念。同时，也学习了如何设计一个完整的Web应用，包括数据库设计、业务逻辑实现和用户界面规划等方面。