---
name: knowledge-learning-system
description: 初高中知识点学习系统制作模板。当用户要求为某个科目创建学习系统时触发。包含系统架构、界面设计、交互逻辑、知识点呈现方式。适用于地理、生物、历史、道德与法治等科目。
agent_created: true
---

# 知识点学习系统制作模板

这个Skill提供制作轻量级知识点学习系统的完整工作流程。

## 何时使用这个Skill

当用户提到以下需求时，使用这个Skill：
- "做一个XX科目的学习系统"
- "创建XX知识点学习网页"
- "给孩子做XX科目的复习系统"

## 系统核心功能

1. **顺序解锁学习** - 完成前一章才能解锁下一章
2. **知识点卡片** - 文字 + SVG配图 + 重点高亮
3. **即时测试** - 每个知识点后2-3道选择题，即时反馈
4. **进度保存** - 使用浏览器localStorage保存进度，刷新不丢失
5. **语音朗读** - 每个知识点标题旁有🔊朗读按钮，使用SpeechSynthesis API
6. **完成奖励** - 完成章节后有庆祝页面🎉

## 制作流程

### 步骤1：收集基本信息

询问用户（仅首次）：
- 科目名称（如：地理、生物、历史）
- 年级（如：八年级上册、七年级下册）
- 教材版本（如：人教版、湘教版）

### 步骤2：制作Demo版本

创建一个包含1-2个章节的Demo版本，包含：
- 完整的界面设计（渐变背景、卡片布局、侧边栏导航）
- 1-2个完整知识点（含SVG配图、重点框、测试题）
- 所有交互功能（顺序解锁、进度保存、语音朗读）

**Demo文件命名**：`知识点学习系统_[科目]Demo_书杰.html`

### 步骤3：获取用户反馈

展示Demo后，询问：
- 界面是否适合初中生？
- 知识点呈现方式好吗？
- 需要增加/删除什么功能？

根据反馈调整。

### 步骤4：制作完整版本

用户确认Demo后，制作完整科目版本：
- 所有章节（通常3-6章）
- 每章2-4个知识点
- 每个知识点配SVG图
- 每节后测试题

**完整版文件命名**：`知识点学习系统_[科目]_书杰.html`

## 知识点呈现原则

### 1. 知识点结构

每个知识点（knowledge-point）包含：
```
<h2 class="kp-title">
    知识点标题
    <button class="voice-btn" onclick="speakText('kpId')">🔊 朗读</button>
</h2>

<div class="kp-content">
    <p><strong>一、小标题</strong></p>
    <p>📍 要点1</p>
    <p>🌏 要点2</p>
    
    <div class="key-point">
        <strong>💡 重点记忆：</strong><br>
        需要背诵的关键内容
    </div>
</div>

<!-- SVG配图 -->
<svg class="kp-image" viewBox="0 0 600 500">
    <!-- 示意图内容 -->
</svg>

<!-- 测试题 -->
<div class="quiz-section">
    <div class="quiz-question">📝 小测试：问题？</div>
    <div class="quiz-options">
        <div class="quiz-option" onclick="selectOption(this, false)">A. 选项A</div>
        <div class="quiz-option" onclick="selectOption(this, true)">B. 正确答案</div>
    </div>
    <button class="quiz-submit" onclick="submitQuiz(this, 'B')">提交答案</button>
    <div class="quiz-result" id="quizResultId"></div>
</div>
```

### 2. SVG配图规范

- **尺寸**：viewBox="0 0 600 500"
- **风格**：简洁明了，颜色鲜明
- **标注**：关键部分用文字标注
- **图例**：复杂图表需要图例说明

**不同科目的配图类型**：
- **地理**：地图示意图、区域对比图、行政区划图
- **生物**：细胞结构图、生理过程图、生态系统图
- **历史**：时间线图、事件关系图、人物关系图
- **道德与法治**：概念关系图、案例示意图、权利与义务图

### 3. 重点知识高亮

使用`.key-point`样式：
```html
<div class="key-point">
    <strong>💡 重点记忆：</strong><br>
    需要背诵的关键内容<br>
    可以有多行
</div>
```

### 4. 测试题设计

- 每个知识点后2-3道选择题
- 正确答案用`onclick="selectOption(this, true)"`
- 错误答案用`onclick="selectOption(this, false)"`
- 提交按钮用`onclick="submitQuiz(this, '正确答案字母')"`

**正确答案字母**：A=65, B=66, C=67, D=68（ASCII码）

## 科目适配指南

### 地理
- 配图：地图、行政区划图、地形图、气候图
- 重点：地理位置、行政区划、地形、气候
- 测试：选择题为主，考查记忆和理解

### 生物
- 配图：细胞结构、生理过程、遗传图解
- 重点：概念理解、过程记忆、实验现象
- 测试：选择题 + 简单判断题

### 历史
- 配图：时间线、事件关系图、人物画像
- 重点：时间顺序、事件因果、人物贡献
- 测试：选择题，考查时间和事件对应

### 道德与法治
- 配图：概念关系图、权利义务的图示
- 重点：概念理解、法律条文、案例分析
- 测试：选择题 + 案例分析题

### 英语（特殊）
- 配图：单词配图、语法示意图
- 重点：单词记忆、语法理解、听说训练
- 特殊功能：语音朗读更重要，可以集成TTS API
- 测试：听力题 + 选择题

## 文件结构模板

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>知识点学习系统 - [科目] [年级]</title>
    <style>
        /* 复制Demo版本的CSS样式 */
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>📚 [科目]知识点学习系统</h1>
            <p>[教材版本] [年级]</p>
            <div class="progress-bar">
                <div class="progress-fill" id="progressBar">0%</div>
            </div>
        </div>

        <div class="content">
            <div class="sidebar" id="sidebar">
                <!-- 章节列表，用JavaScript生成 -->
            </div>

            <div class="main-content" id="mainContent">
                <!-- 知识点内容，用JavaScript生成或静态写入 -->
            </div>
        </div>
    </div>

    <script>
        // 复制Demo版本的JavaScript
        // 修改知识点数据
    </script>
</body>
</html>
```

## JavaScript核心逻辑

### 1. 知识点数据结构中

```javascript
const knowledgeData = {
    chapters: [
        {
            id: 1,
            title: "第一章 章节标题",
            knowledgePoints: [
                {
                    id: 'kp1-1',
                    title: '1.1 知识点标题',
                    content: '知识点内容HTML',
                    svg: 'SVG图形HTML',
                    quiz: {
                        question: '测试题问题？',
                        options: ['A. 选项A', 'B. 选项B', 'C. 选项C', 'D. 选项D'],
                        correctAnswer: 'B'
                    }
                },
                // 更多知识点...
            ]
        },
        // 更多章节...
    ]
};
```

### 2. 进度管理

```javascript
let progress = JSON.parse(localStorage.getItem('[科目]Progress')) || {
    completedChapters: [],
    currentChapter: 1,
    quizScores: {}
};

function saveProgress() {
    localStorage.setItem('[科目]Progress', JSON.stringify(progress));
}
```

### 3. 语音朗读

```javascript
function speakText(kpId) {
    const kpElement = document.getElementById(kpId);
    const text = kpElement.querySelector('.kp-content').textContent;
    
    if ('speechSynthesis' in window) {
        const utterance = new SpeechSynthesisUtterance(text);
        utterance.lang = 'zh-CN';
        utterance.rate = 0.9;
        speechSynthesis.speak(utterance);
    } else {
        alert('您的浏览器不支持语音朗读功能，请使用Chrome或Edge浏览器');
    }
}
```

## 注意事项

1. **SVG配图**：如果不擅长画SVG，可以用简单的示意图，或者用emoji + 文字代替
2. **知识点内容**：基于教材和网上资料整理，确保准确
3. **测试题难度**：适中，不要太简单也不要太难
4. **浏览器兼容**：语音朗读功能在Chrome/Edge上效果最好
5. **文件大小**：如果知识点很多，可以考虑分章节做成多个HTML文件

## 输出文件

- **Demo版本**：`C:\Users\lenovo\WorkBuddy\知识点学习系统_[科目]Demo_书杰.html`
- **完整版本**：`C:\Users\lenovo\WorkBuddy\知识点学习系统_[科目]_书杰.html`

## 改进记录

- 2026-05-07：初始版本，基于地理Demo版提炼
- 待改进：英语科目的TTS API集成（更标准的发音）
