---
name: exam-quiz-system
description: 初高中会考刷题练习系统制作模板。当用户要求为某个考试创建刷题系统时触发。支持分科目/分章节选题、练习与考试模式、计时作答、自动判分、错题回顾、进度保存。
agent_created: true
---

# 会考刷题练习系统制作模板

这个Skill提供制作轻量级刷题练习系统的完整工作流程。

## 何时使用这个Skill

当用户提到以下需求时，使用这个Skill：
- "做一个XX考试的刷题系统"
- "创建XX科目题库练习网页"
- "给孩子做会考/期中/期末刷题系统"

## 系统核心功能

1. **科目切换** - 地理/生物等科目自由切换，不同科目不同主题色
2. **练习模式** - 按章节/专题选题，做完即时看解析
3. **考试模式** - 随机出题 + 倒计时，模拟真实考试
4. **即时判分** - 提交后显示正确/错误，附带解析
5. **错题回顾** - 错误题目红色标记，可反复练习
6. **进度保存** - 使用浏览器localStorage保存答题记录

## 制作流程

### 步骤1：收集基本信息

询问用户（仅首次）：
- 考试名称（如：地生会考、期末考）
- 科目数量及名称（如：地理 + 生物，或单一科目）
- 题库规模（每科目多少题，分几个章节）
- 考试倒计时天数（如：距会考还有30天）

### 步骤2：准备题库数据

题库采用 JavaScript 对象结构：

```javascript
const questionBank = {
  geo: {
    name: '地理',
    color: '#2e86c1',
    icon: '🌍',
    topics: [
      {
        name: '第一章 地球与地图',
        questions: [
          {
            id: 'geo-1-1',
            q: '地球的平均半径约为？',
            options: ['A. 6371千米', 'B. 6378千米', 'C. 6357千米', 'D. 4万千米'],
            answer: 0,
            explain: '地球的平均半径约为6371千米，赤道半径6378千米，极半径6357千米。'
          },
          // 更多题目...
        ]
      }
    ]
  },
  bio: { /* 同上结构 */ }
};
```

### 步骤3：构建界面

界面布局：
- **左侧边栏**：科目切换 + 章节列表 + 练习/考试模式切换
- **主区域**：题目卡片（题目 + 选项 + 解析）
- **底部栏**：计时器 + 提交按钮 + 进度信息
- **结果弹窗**：分数 + 正确率 + 用时

### 步骤4：实现核心交互

关键JS逻辑：
- 选题：根据科目+章节筛选题目，练习模式顺序出、考试模式随机出
- 作答：点击选项高亮，提交后显示对错
- 判分：对比正确答案，累加分数
- 计时：考试模式倒计时，时间到自动提交
- 存储：localStorage保存做题记录

## 界面设计规范

### 配色方案

| 科目 | 主色 | 浅色背景 |
|------|------|---------|
| 地理 | `#2e86c1` 蓝 | `#ebf5fb` |
| 生物 | `#27ae60` 绿 | `#eafaf1` |
| 其他科目 | 自定义 | 自定义 |

### 题目卡片结构

```html
<div class="question-card">
  <div class="q-num">
    <span>第 1/20 题</span>
    <span class="tag geo">地理·地球与地图</span>
  </div>
  <div class="q-text">地球的平均半径约为？</div>
  <div class="options">
    <div class="option" onclick="selectAnswer(0)">A. 6371千米</div>
    <div class="option" onclick="selectAnswer(1)">B. 6378千米</div>
    <div class="option" onclick="selectAnswer(2)">C. 6357千米</div>
    <div class="option" onclick="selectAnswer(3)">D. 4万千米</div>
  </div>
</div>
```

## 文件结构

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>[考试名称]刷题题库</title>
    <style>
        /* 页面CSS样式 */
    </style>
</head>
<body>
    <div class="header">
        <h1>📝 [考试名称]刷题题库</h1>
        <div class="countdown-days">距考试还有 <span>30</span> 天</div>
    </div>
    <div class="main">
        <div class="sidebar">
            <!-- 左侧快捷导航 -->
            <div class="mode-section">
                <div class="mode-btn active-geo">🌍 地理练习</div>
                <div class="mode-btn">🧬 生物练习</div>
                <div class="mode-btn exam-mode">📋 模拟考试</div>
            </div>
            <div class="topic-group">
                <!-- 章节列表 -->
            </div>
        </div>
        <div class="content">
            <div class="progress-bar">
                <div class="bar"><div class="bar-fill geo" style="width:0%"></div></div>
                <span>0/20</span>
            </div>
            <!-- 题目卡片区域 -->
        </div>
    </div>
    <div class="bottom-bar">
        <div class="timer">⏱ 00:00</div>
        <div class="actions">
            <button class="btn" onclick="prevQuestion()">上一题</button>
            <button class="btn btn-submit" onclick="submitAnswer()">提交答案</button>
            <button class="btn" onclick="nextQuestion()">下一题</button>
        </div>
    </div>
    <div class="result-overlay">
        <!-- 结果弹窗 -->
    </div>
    <script>
        // 题库数据 + 核心逻辑
    </script>
</body>
</html>
```

## 输出文件

- 完整版本：`[考试名称]刷题题库.html`

## 注意事项

1. 题库内容需基于教材和考试大纲，确保准确
2. 每科目至少50道题，少于50道建议合并章节
3. 考试模式题数自动取各章节平均分配，总题数不超题库总量
4. 计时功能使用setInterval，离开页面自动暂停（利用Page Visibility API）
5. 单HTML文件，浏览器直接打开可用，无需服务器

## 改进记录

- 2026-05-14：初始版本，基于地生会考刷题系统提炼
