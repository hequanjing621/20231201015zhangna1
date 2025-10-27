# 百度百科风格商易项目 - 视图功能清单

## 概述
本文档详细列出了百度百科风格商易项目中必须实现的关键页面和视图函数，确保学生能够全面掌握Django视图层的开发技能，同时实现完整的百科系统功能。

## 一、核心页面视图

### 1. 首页视图

**功能描述**：展示站点概览信息，包括最新词条、热门词条、精选内容等。

**视图函数**：`home`

**URL路径**：`/`

**实现要点**：
- 获取最新发布的词条（限制数量）
- 获取热门词条（按浏览量排序）
- 获取精选词条（is_featured=True）
- 获取分类列表（用于导航）
- 渲染首页模板

### 2. 词条列表页

**功能描述**：展示词条列表，支持分类筛选、排序和分页。

**视图函数**：`entry_list`

**URL路径**：
- 全部词条：`/entries/`
- 分类词条：`/category/<category_slug>/`

**实现要点**：
- 支持按分类筛选（通过URL参数）
- 支持多种排序方式（最新、最热、按标题字母）
- 实现分页功能
- 显示词条基本信息（标题、摘要、作者、发布时间、浏览量）
- 侧边栏显示热门分类

### 3. 词条详情页

**功能描述**：展示单个词条的完整内容，包括正文、相关词条和评论。

**视图函数**：`entry_detail`

**URL路径**：`/entry/<slug>/`

**实现要点**：
- 根据slug获取词条详情
- 自动增加浏览次数
- 获取相关词条信息
- 获取评论列表（支持分页）
- 提供评论表单
- 展示词条统计信息（浏览量、点赞数、评论数）
- 支持点赞功能

### 4. 词条创建页

**功能描述**：允许用户创建新的百科词条。

**视图函数**：`entry_create`

**URL路径**：`/entry/create/`

**实现要点**：
- 仅允许登录用户访问
- 使用ModelForm处理表单提交
- 支持富文本编辑器（CKEditor）
- 表单验证（标题唯一性、内容长度等）
- 自动生成slug
- 保存词条并设置默认状态（草稿或待审核）
- 创建成功后跳转到编辑页或预览页

### 5. 词条编辑页

**功能描述**：允许用户编辑已有的百科词条。

**视图函数**：`entry_edit`

**URL路径**：`/entry/<slug>/edit/`

**实现要点**：
- 权限控制（仅作者和管理员可编辑）
- 加载现有词条数据
- 支持富文本编辑
- 保存编辑并更新last_editor字段
- 支持保存为草稿或提交审核

### 6. 词条删除功能

**功能描述**：允许用户删除自己创建的词条。

**视图函数**：`entry_delete`

**URL路径**：`/entry/<slug>/delete/`

**实现要点**：
- 权限控制（仅作者和管理员可删除）
- 使用POST请求确保安全
- 确认删除机制（二次确认）
- 删除成功后跳转

### 7. 搜索页面

**功能描述**：提供全站搜索功能，支持关键词搜索和结果展示。

**视图函数**：`search`

**URL路径**：`/search/`

**实现要点**：
- 接收搜索关键词
- 在标题、内容、摘要中搜索
- 支持按相关性排序
- 实现搜索结果分页
- 显示搜索统计信息（找到多少条结果）
- 提供搜索建议（可选）

## 二、用户相关视图

### 8. 用户登录页

**功能描述**：用户登录界面。

**视图函数**：使用Django内置的`LoginView`或自定义`user_login`

**URL路径**：`/login/`

**实现要点**：
- 表单验证
- 错误信息显示
- 记住登录状态
- 登录成功后重定向

### 9. 用户注册页

**功能描述**：新用户注册界面。

**视图函数**：`user_register`

**URL路径**：`/register/`

**实现要点**：
- 表单验证（密码强度、用户名唯一性）
- 用户信息保存
- 注册成功后自动登录或提示登录

### 10. 用户个人中心

**功能描述**：用户管理自己的资料和查看个人贡献。

**视图函数**：`user_profile`

**URL路径**：`/user/profile/`

**实现要点**：
- 显示用户基本信息
- 展示用户创建的词条列表
- 展示用户的评论列表
- 提供修改个人资料功能

### 11. 用户浏览历史

**功能描述**：展示用户的词条浏览历史。

**视图函数**：`user_history`

**URL路径**：`/user/history/`

**实现要点**：
- 记录用户浏览行为
- 分页展示浏览过的词条
- 提供清空历史记录功能

## 三、互动功能视图

### 12. 评论添加视图

**功能描述**：处理用户对词条的评论提交。

**视图函数**：`add_comment`

**URL路径**：`/entry/<entry_id>/comment/`

**实现要点**：
- 仅允许登录用户评论
- 验证表单数据
- 支持回复功能（设置parent_id）
- 保存评论并刷新页面
- 处理AJAX请求（可选）

### 13. 评论删除视图

**功能描述**：允许用户删除自己的评论。

**视图函数**：`delete_comment`

**URL路径**：`/comment/<comment_id>/delete/`

**实现要点**：
- 权限控制（仅评论作者和管理员可删除）
- 支持级联删除回复
- 删除成功后刷新页面

### 14. 点赞功能视图

**功能描述**：处理用户对词条和评论的点赞。

**视图函数**：`toggle_like`

**URL路径**：
- 词条点赞：`/entry/<entry_id>/like/`
- 评论点赞：`/comment/<comment_id>/like/`

**实现要点**：
- 仅允许登录用户点赞
- 防止重复点赞（使用唯一约束）
- 实时更新点赞数
- 处理AJAX请求

## 四、后台管理视图

### 15. 管理员控制台

**功能描述**：后台管理概览界面。

**视图函数**：`admin_dashboard`

**URL路径**：`/admin/dashboard/`

**实现要点**：
- 仅管理员可访问
- 显示系统统计信息（词条数、用户数、评论数等）
- 显示待审核内容
- 提供快捷操作入口

### 16. 词条审核视图

**功能描述**：管理员审核待发布的词条。

**视图函数**：`entry_review`

**URL路径**：`/admin/entries/review/`

**实现要点**：
- 仅管理员可访问
- 列出待审核词条
- 支持批准和拒绝操作
- 记录审核意见

### 17. 评论审核视图

**功能描述**：管理员审核用户评论。

**视图函数**：`comment_review`

**URL路径**：`/admin/comments/review/`

**实现要点**：
- 仅管理员可访问
- 列出待审核评论
- 支持批准和拒绝操作

### 18. 分类管理视图

**功能描述**：管理员管理分类结构。

**视图函数**：`category_manage`

**URL路径**：`/admin/categories/`

**实现要点**：
- 仅管理员可访问
- 支持分类的增删改查
- 维护分类层级关系

## 五、API接口视图

### 19. 热门词条API

**功能描述**：提供热门词条数据的API接口。

**视图函数**：`api_popular_entries`

**URL路径**：`/api/popular-entries/`

**实现要点**：
- 返回JSON格式数据
- 支持自定义返回数量
- 按浏览量或点赞数排序

### 20. 搜索建议API

**功能描述**：提供搜索关键词建议的API接口。

**视图函数**：`api_search_suggestions`

**URL路径**：`/api/search-suggestions/`

**实现要点**：
- 接收搜索前缀参数
- 返回匹配的词条标题列表
- 限制返回数量

### 21. 词条详情API

**功能描述**：提供单个词条详细信息的API接口。

**视图函数**：`api_entry_detail`

**URL路径**：`/api/entry/<entry_id>/`

**实现要点**：
- 根据ID返回词条详细信息
- 包含相关词条数据
- 返回JSON格式

### 22. 分类列表API

**功能描述**：提供分类列表数据的API接口。

**视图函数**：`api_categories`

**URL路径**：`/api/categories/`

**实现要点**：
- 返回分类树结构
- 包含子分类信息
- 可选返回分类下词条数量

## 六、错误处理视图

### 23. 404错误页面

**功能描述**：处理页面未找到的错误。

**视图函数**：`page_not_found`

**URL路径**：全局错误处理

**实现要点**：
- 友好的错误提示
- 提供返回首页链接
- 显示相关推荐内容

### 24. 500错误页面

**功能描述**：处理服务器内部错误。

**视图函数**：`server_error`

**URL路径**：全局错误处理

**实现要点**：
- 友好的错误提示
- 避免暴露系统信息
- 提供联系支持选项

## 七、视图实现示例

### 词条详情页视图实现示例

```python
def entry_detail(request, slug):
    # 获取指定词条，只显示已发布状态的词条
    entry = get_object_or_404(Entry, slug=slug, status='published')
    
    # 增加浏览次数
    entry.view_count += 1
    entry.save()
    
    # 获取相关词条
    related_entries = [re.related_entry for re in RelatedEntry.objects.filter(entry=entry)]
    
    # 分页获取评论（仅显示顶级评论）
    comments_per_page = WikiConfig.objects.first().comments_per_page if WikiConfig.objects.exists() else 50
    comments = Comment.objects.filter(entry=entry, parent=None, is_approved=True)
    comment_paginator = Paginator(comments, comments_per_page)
    comment_page = request.GET.get('comment_page', 1)
    comments_on_page = comment_paginator.get_page(comment_page)
    
    # 处理评论提交
    if request.method == 'POST' and request.user.is_authenticated:
        comment_form = CommentForm(request.POST)
        if comment_form.is_valid():
            parent_id = request.POST.get('parent_id')
            content = comment_form.cleaned_data['content']
            comment = Comment.objects.create(
                entry=entry,
                user=request.user,
                content=content,
                parent_id=parent_id if parent_id else None
            )
            # 重定向到当前页面以刷新评论
            return redirect('entry_detail', slug=slug)
    else:
        comment_form = CommentForm()
    
    # 检查用户是否已点赞
    user_liked = False
    if request.user.is_authenticated:
        user_liked = EntryLike.objects.filter(user=request.user, entry=entry).exists()
    
    context = {
        'entry': entry,
        'related_entries': related_entries,
        'comments': comments_on_page,
        'comment_form': comment_form,
        'user_liked': user_liked,
    }
    
    return render(request, 'wiki/entry_detail.html', context)
```

## 八、视图开发注意事项

1. **权限控制**：确保敏感操作（如创建、编辑、删除）有适当的权限验证
2. **表单验证**：所有用户输入必须经过严格验证
3. **错误处理**：妥善处理异常情况，提供友好的错误提示
4. **性能优化**：
   - 使用select_related和prefetch_related优化数据库查询
   - 实现适当的缓存策略
   - 分页处理大量数据
5. **安全措施**：
   - 防止XSS攻击（使用Django模板自动转义）
   - 防止CSRF攻击（使用csrf_token）
   - 防止SQL注入（使用ORM）
6. **用户体验**：
   - 提供清晰的导航
   - 实现合适的分页
   - 显示操作反馈

## 总结

本视图功能清单涵盖了百度百科风格商易项目所需的全部关键页面和功能，学生通过实现这些视图，可以全面掌握Django视图层开发，构建一个功能完整、交互友好的百科系统。视图的设计遵循了Django的最佳实践，同时考虑了性能优化和用户体验，为前端开发提供了坚实的后端支持。