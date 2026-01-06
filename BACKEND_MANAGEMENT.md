# 后端管理指南

## Supabase 后端管理

您的体育课预约系统使用 Supabase 作为后端服务，所有后端功能都可以通过 Supabase 控制台进行管理。

## 访问后端管理面板

### Supabase 控制台地址
```
https://backend.appmiaoda.com/projects/supabase266221702428536832
```

### 登录信息
- 项目已自动配置并连接到您的应用
- 环境变量已自动设置在 `.env` 文件中

## 后端管理功能

### 1. 数据库管理 (Database)

#### 查看和编辑数据表
在 Supabase 控制台中，您可以：

**profiles 表（用户信息）**
- 查看所有注册用户
- 编辑用户角色（user/admin）
- 查看用户的昵称、头像等信息
- 管理用户权限

**courses 表（课程信息）**
- 添加新课程
- 编辑现有课程信息
- 修改课程时间、地点、老师
- 调整课程名额
- 更新课程图片URL
- 设置预约截止时间

**bookings 表（预约记录）**
- 查看所有预约记录
- 查看预约状态（confirmed/cancelled/completed）
- 手动修改预约状态
- 查看预约时间和取消时间

#### 执行 SQL 查询
在 SQL Editor 中可以执行自定义查询：

```sql
-- 查看所有课程及其预约情况
SELECT 
  c.name,
  c.sport_type,
  c.booked_slots,
  c.total_slots,
  COUNT(b.id) as booking_count
FROM courses c
LEFT JOIN bookings b ON c.id = b.course_id
GROUP BY c.id;

-- 查看某个用户的所有预约
SELECT 
  p.nickname,
  c.name as course_name,
  b.status,
  b.created_at
FROM bookings b
JOIN profiles p ON b.user_id = p.id
JOIN courses c ON b.course_id = c.id
WHERE p.username = '用户名';

-- 查看最热门的课程
SELECT 
  name,
  sport_type,
  booked_slots,
  total_slots,
  (booked_slots::float / total_slots * 100) as booking_rate
FROM courses
ORDER BY booking_rate DESC;
```

### 2. 认证管理 (Authentication)

#### 用户管理
- 查看所有注册用户
- 手动创建用户
- 重置用户密码
- 删除用户账号
- 查看用户登录历史

#### 认证设置
- 邮箱验证：已禁用（使用用户名登录）
- 手机验证：未启用
- 微信登录：已配置 Edge Function

### 3. Edge Functions（云函数）

#### wechat-miniprogram-login
- **功能**：处理微信小程序登录
- **状态**：已部署并激活
- **配置**：需要设置微信小程序的 AppID 和 AppSecret

#### 查看函数日志
在 Edge Functions 页面可以：
- 查看函数调用日志
- 监控函数性能
- 调试函数错误

### 4. 存储管理 (Storage)

目前系统使用外部图片URL，如果需要上传图片到 Supabase：

1. 创建存储桶（Bucket）
2. 设置访问权限
3. 上传课程图片
4. 获取图片URL并更新到 courses 表

### 5. API 文档 (API Docs)

Supabase 自动生成 REST API 文档：
- 查看所有可用的 API 端点
- 测试 API 调用
- 查看请求和响应格式

## 常见管理任务

### 添加新课程

1. 进入 Database → courses 表
2. 点击 "Insert row" 按钮
3. 填写课程信息：
   ```
   name: 课程名称
   sport_type: 运动类型（篮球/羽毛球/瑜伽/游泳/网球/健身）
   teacher: 教练名称
   location: 上课地点
   start_time: 开始时间（格式：2026-01-10 14:00:00+00）
   end_time: 结束时间
   total_slots: 总名额
   booked_slots: 已预约名额（默认0）
   image_url: 课程图片URL
   description: 课程描述
   booking_deadline: 预约截止时间
   ```
4. 点击 "Save" 保存

### 修改用户角色

1. 进入 Database → profiles 表
2. 找到要修改的用户
3. 点击该行进行编辑
4. 修改 `role` 字段为 `admin` 或 `user`
5. 保存更改

### 查看预约统计

使用 SQL Editor 执行查询：

```sql
-- 按运动类型统计预约数
SELECT 
  c.sport_type,
  COUNT(b.id) as total_bookings,
  COUNT(CASE WHEN b.status = 'confirmed' THEN 1 END) as confirmed,
  COUNT(CASE WHEN b.status = 'cancelled' THEN 1 END) as cancelled
FROM courses c
LEFT JOIN bookings b ON c.id = b.course_id
GROUP BY c.sport_type;

-- 查看今日预约
SELECT 
  p.nickname,
  c.name,
  c.start_time,
  b.status
FROM bookings b
JOIN profiles p ON b.user_id = p.id
JOIN courses c ON b.course_id = c.id
WHERE DATE(c.start_time) = CURRENT_DATE
ORDER BY c.start_time;
```

### 手动完成课程

当课程结束后，可以批量更新预约状态：

```sql
-- 将已过期的课程预约标记为已完成
UPDATE bookings
SET status = 'completed'
WHERE course_id IN (
  SELECT id FROM courses 
  WHERE end_time < NOW()
)
AND status = 'confirmed';
```

## 环境变量配置

### 微信小程序登录配置

在 Supabase 控制台的 Settings → Edge Functions → Secrets 中配置：

1. `WECHAT_MINIPROGRAM_LOGIN_APP_ID`
   - 值：您的微信小程序 AppID
   - 获取方式：微信公众平台 → 开发 → 开发设置

2. `WECHAT_MINIPROGRAM_LOGIN_APP_SECRET`
   - 值：您的微信小程序 AppSecret
   - 获取方式：微信公众平台 → 开发 → 开发设置

### 更新环境变量

```bash
# 在 Supabase 控制台中更新，或使用命令行：
# （注意：本环境不支持命令行操作，请使用控制台）
```

## 数据备份

### 导出数据

1. 进入 Database → 选择表
2. 点击右上角的 "..." 菜单
3. 选择 "Export as CSV"
4. 下载备份文件

### 导入数据

1. 准备 CSV 文件
2. 进入对应的表
3. 点击 "Import data"
4. 上传 CSV 文件

## 监控和日志

### 查看系统日志

在 Supabase 控制台中：
- **Database Logs**：查看数据库查询日志
- **Edge Function Logs**：查看云函数执行日志
- **Auth Logs**：查看用户认证日志

### 性能监控

- 查看 API 调用次数
- 监控数据库连接数
- 查看存储使用情况
- 监控带宽使用

## 安全建议

1. **定期检查用户权限**
   - 确保只有授权用户拥有管理员权限
   - 定期审查用户列表

2. **保护敏感信息**
   - 不要在代码中硬编码密钥
   - 使用环境变量存储敏感配置

3. **监控异常活动**
   - 定期查看日志
   - 关注异常的 API 调用

4. **数据备份**
   - 定期导出重要数据
   - 保存数据库迁移文件

## 技术支持

### 数据库迁移文件位置
```
supabase/migrations/
└── [timestamp]_create_sports_booking_system.sql
```

### Edge Function 代码位置
```
supabase/functions/
└── wechat-miniprogram-login/
    └── index.ts
```

### 本地数据库 API 代码
```
src/db/
├── types.ts    # 类型定义
└── api.ts      # API 封装
```

## 快速链接

- **Supabase 控制台**: https://backend.appmiaoda.com/projects/supabase266221702428536832
- **数据库管理**: 控制台 → Database → Tables
- **用户管理**: 控制台 → Authentication → Users
- **云函数管理**: 控制台 → Edge Functions
- **SQL 编辑器**: 控制台 → SQL Editor
- **API 文档**: 控制台 → API Docs

## 常见问题

### Q: 如何重置管理员密码？
A: 在 Authentication → Users 中找到管理员账号，点击 "Reset Password"

### Q: 如何增加课程名额？
A: 在 Database → courses 表中，找到对应课程，修改 `total_slots` 字段

### Q: 如何查看某个用户的所有预约？
A: 使用 SQL Editor 执行查询（参考上面的 SQL 示例）

### Q: 如何手动取消预约？
A: 在 Database → bookings 表中，找到对应预约，将 `status` 改为 `cancelled`，并设置 `cancelled_at` 为当前时间

### Q: 如何批量导入课程？
A: 准备 CSV 文件，在 courses 表中使用 Import 功能批量导入

---

**提示**：所有后端管理操作都在 Supabase 控制台中完成，无需编写额外代码。如有疑问，请参考 Supabase 官方文档。
