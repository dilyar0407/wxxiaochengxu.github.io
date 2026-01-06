# 返回按钮功能说明

## 已添加返回按钮的页面

### 1. 课程详情页 (course-detail)
- **位置**：页面左上角，覆盖在课程图片上
- **样式**：半透明黑色圆形按钮，白色返回箭头图标
- **功能**：点击返回到上一页（课程列表页）
- **特点**：视觉上与图片融合，不影响页面美观

### 2. 登录页 (login)
- **位置**：页面左上角
- **样式**：白色卡片样式圆形按钮，深色返回箭头图标
- **功能**：智能返回
  - 如果有历史记录（从其他页面跳转而来），点击返回上一页
  - 如果是直接打开（无历史记录），按钮仍显示但不执行操作
- **特点**：与页面整体设计风格一致

## 其他页面的返回功能

### TabBar页面（课程列表、我的预约、个人中心）
- 这些页面是底部导航栏页面，通常不需要返回按钮
- 用户可以通过底部TabBar在这些页面间切换
- 如果需要，可以添加自定义返回按钮

### 系统默认返回按钮
- 所有非TabBar页面（如课程详情页、登录页）都会在导航栏显示系统默认的返回按钮
- 我们添加的自定义返回按钮是额外的，提供更好的用户体验

## 返回按钮设计特点

1. **视觉一致性**：
   - 使用Material Design Icons的arrow-left图标
   - 圆形按钮设计，符合现代UI规范
   - 根据页面背景选择合适的颜色和透明度

2. **交互反馈**：
   - 点击即可返回，无需额外确认
   - 使用Taro.navigateBack()实现原生返回体验

3. **智能显示**：
   - 登录页的返回按钮会检查页面历史记录
   - 只在有历史记录时才执行返回操作

## 如何为其他页面添加返回按钮

如果您想为其他页面添加返回按钮，可以参考以下代码：

```tsx
{/* 返回按钮 */}
<View
  className="absolute top-4 left-4 w-10 h-10 bg-black/50 rounded-full flex items-center justify-center"
  onClick={() => Taro.navigateBack()}
>
  <View className="i-mdi-arrow-left text-white text-2xl" />
</View>
```

### 样式变体

**浅色背景页面**：
```tsx
<View
  className="absolute top-4 left-4 w-10 h-10 bg-card rounded-full flex items-center justify-center shadow-md"
  onClick={() => Taro.navigateBack()}
>
  <View className="i-mdi-arrow-left text-foreground text-2xl" />
</View>
```

**深色背景页面**：
```tsx
<View
  className="absolute top-4 left-4 w-10 h-10 bg-white/20 rounded-full flex items-center justify-center"
  onClick={() => Taro.navigateBack()}
>
  <View className="i-mdi-arrow-left text-white text-2xl" />
</View>
```

## 注意事项

1. **位置选择**：返回按钮通常放在页面左上角，这是用户习惯的位置
2. **层级关系**：使用`absolute`定位确保按钮浮在内容之上
3. **对比度**：确保按钮与背景有足够的对比度，保证可见性
4. **点击区域**：按钮大小至少40x40px，确保易于点击
5. **避免遮挡**：注意不要遮挡重要内容

## 用户体验提升

添加自定义返回按钮的好处：
- ✅ 提供更直观的导航方式
- ✅ 减少用户寻找返回按钮的时间
- ✅ 增强页面的视觉层次感
- ✅ 提升整体用户体验
