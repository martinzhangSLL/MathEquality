# 课堂随机点名系统 - 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 构建一个单文件 HTML 课堂随机点名系统，包含班级管理、学号权重设置、加权随机抽取功能

**Architecture:** 单页 HTML 应用，纯前端无后端。JavaScript 模块化组织（DataStore 数据层、UI 渲染层、抽选控制层），CSS 使用 CSS Variables 管理主题色

**Tech Stack:** 纯 HTML + CSS + JavaScript，无框架依赖

---

## 文件结构

```
MathEquality/
├── index.html          # 单文件应用，包含所有 HTML/CSS/JS
└── data.json           # 可选，默认数据文件（用户导出生成）
```

---

## 任务分解

### Task 1: 项目骨架和 CSS 变量

**Files:**
- Create: `index.html`

- [ ] **Step 1: 创建 HTML 骨架**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>课堂随机点名系统</title>
  <style>
    /* CSS Variables - 活力橙/蓝/灰主题 */
    :root {
      --color-available: #FF9800;  /* 可用-橙色 */
      --color-used: #2196F3;       /* 已用-蓝色 */
      --color-selected: #FFEB3B;    /* 选中-高亮黄 */
      --bg-dark: #1E1E1E;          /* 主区域背景 */
      --bg-panel: #2D2D2D;         /* 抽屉面板背景 */
      --text-primary: #FFFFFF;
      --text-secondary: #B0B0B0;
      --shadow: 0 2px 8px rgba(0,0,0,0.3);
      --radius: 8px;
      --transition: 0.3s ease;
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      font-family: 'Segoe UI', system-ui, sans-serif;
      background: var(--bg-dark);
      color: var(--text-primary);
      min-height: 100vh;
      overflow-x: hidden;
    }
  </style>
</head>
<body>
  <div id="app"></div>
  <script></script>
</body>
</html>
```

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "feat: 创建项目骨架，定义 CSS 变量和主题色"
```

---

### Task 2: DataStore 数据层

**Files:**
- Modify: `index.html` (在 `<script>` 中添加 DataStore 模块)

- [ ] **Step 1: 添加 DataStore 模块**

在 `<script>` 中添加以下代码：

```javascript
// DataStore - 数据管理层
const DataStore = {
  STORAGE_KEY: 'classroom-selector-data',

  // 默认数据结构
  getDefaultData() {
    return {
      classes: [],
      currentClassId: null,
      version: 1
    };
  },

  // 从 localStorage 加载数据
  load() {
    try {
      const raw = localStorage.getItem(this.STORAGE_KEY);
      if (raw) {
        return JSON.parse(raw);
      }
    } catch (e) {
      console.warn('加载数据失败:', e);
    }
    return this.getDefaultData();
  },

  // 保存数据到 localStorage
  save(data) {
    try {
      localStorage.setItem(this.STORAGE_KEY, JSON.stringify(data));
    } catch (e) {
      console.error('保存数据失败:', e);
    }
  },

  // 生成 UUID
  generateId() {
    return 'cls_' + Date.now() + '_' + Math.random().toString(36).substr(2, 9);
  },

  // 创建班级
  createClass(name, studentCount) {
    const data = this.load();
    const students = [];
    for (let i = 1; i <= studentCount; i++) {
      students.push({
        id: i,
        name: i + '号',
        weight: 1,
        initialWeight: 1
      });
    }
    const newClass = {
      id: this.generateId(),
      name: name,
      studentCount: studentCount,
      students: students
    };
    data.classes.push(newClass);
    this.save(data);
    return newClass;
  },

  // 更新班级
  updateClass(classId, name, studentCount) {
    const data = this.load();
    const cls = data.classes.find(c => c.id === classId);
    if (cls) {
      cls.name = name;
      // 如果学号数量变化，需要重建学生数组
      if (cls.studentCount !== studentCount) {
        const oldStudents = cls.students;
        cls.studentCount = studentCount;
        cls.students = [];
        for (let i = 1; i <= studentCount; i++) {
          const old = oldStudents.find(s => s.id === i);
          cls.students.push({
            id: i,
            name: i + '号',
            weight: old ? old.weight : 1,
            initialWeight: old ? old.initialWeight : 1
          });
        }
      }
      this.save(data);
    }
    return cls;
  },

  // 删除班级
  deleteClass(classId) {
    const data = this.load();
    data.classes = data.classes.filter(c => c.id !== classId);
    if (data.currentClassId === classId) {
      data.currentClassId = data.classes[0]?.id || null;
    }
    this.save(data);
  },

  // 获取所有班级
  getAllClasses() {
    return this.load().classes;
  },

  // 获取当前班级
  getCurrentClass() {
    const data = this.load();
    return data.classes.find(c => c.id === data.currentClassId) || null;
  },

  // 设置当前班级
  setCurrentClass(classId) {
    const data = this.load();
    data.currentClassId = classId;
    this.save(data);
  },

  // 更新学号权重
  updateStudentWeight(classId, studentId, weight) {
    const data = this.load();
    const cls = data.classes.find(c => c.id === classId);
    if (cls) {
      const student = cls.students.find(s => s.id === studentId);
      if (student) {
        student.weight = weight;
        student.initialWeight = weight;
        this.save(data);
      }
    }
  },

  // 抽取后权重减1
  decrementWeight(classId, studentId) {
    const data = this.load();
    const cls = data.classes.find(c => c.id === classId);
    if (cls) {
      const student = cls.students.find(s => s.id === studentId);
      if (student && student.weight > 0) {
        student.weight -= 1;
        this.save(data);
      }
    }
  },

  // 重置当前班级权重
  resetCurrentClass() {
    const data = this.load();
    const cls = data.classes.find(c => c.id === data.currentClassId);
    if (cls) {
      cls.students.forEach(s => {
        s.weight = s.initialWeight;
      });
      this.save(data);
    }
  },

  // 导出数据为 JSON 字符串
  exportData() {
    const data = this.load();
    return JSON.stringify(data, null, 2);
  },

  // 从 JSON 导入数据
  importData(jsonStr) {
    try {
      const data = JSON.parse(jsonStr);
      if (data.classes && Array.isArray(data.classes)) {
        this.save(data);
        return true;
      }
    } catch (e) {
      console.error('导入数据失败:', e);
    }
    return false;
  },

  // 尝试从 data.json 加载初始数据
  async tryLoadFromDataJson() {
    const data = this.load();
    // 如果已有数据，无需加载
    if (data.classes && data.classes.length > 0) {
      return false;
    }

    try {
      const response = await fetch('./data.json');
      if (response.ok) {
        const externalData = await response.json();
        if (externalData.classes && Array.isArray(externalData.classes)) {
          this.save(externalData);
          return true;
        }
      }
    } catch (e) {
      // data.json 不存在或加载失败，忽略
    }
    return false;
  }
};
```

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "feat: 添加 DataStore 数据管理层，实现 localStorage 持久化和 CRUD 操作"
```

---

### Task 3: UI 渲染层 - 布局和抽屉面板

**Files:**
- Modify: `index.html` (添加布局 HTML 结构)

- [ ] **Step 1: 添加布局 HTML 和 CSS**

在 `<style>` 中添加：

```css
/* 布局 */
.app-container {
  display: flex;
  min-height: 100vh;
}

.main-area {
  flex: 1;
  display: flex;
  flex-direction: column;
  padding: 20px;
}

/* 顶部栏 */
.top-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.top-bar h1 {
  font-size: 1.5rem;
  font-weight: 600;
}

.settings-btn {
  background: var(--bg-panel);
  border: 1px solid #444;
  color: var(--text-primary);
  padding: 8px 16px;
  border-radius: var(--radius);
  cursor: pointer;
  transition: var(--transition);
}

.settings-btn:hover {
  background: #3D3D3D;
}

/* 抽屉面板 */
.drawer-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0,0,0,0.5);
  opacity: 0;
  visibility: hidden;
  transition: var(--transition);
  z-index: 100;
}

.drawer-overlay.open {
  opacity: 1;
  visibility: visible;
}

.drawer-panel {
  position: fixed;
  top: 0;
  left: -320px;
  width: 320px;
  height: 100%;
  background: var(--bg-panel);
  box-shadow: var(--shadow);
  transition: left 0.3s ease;
  z-index: 101;
  overflow-y: auto;
}

.drawer-panel.open {
  left: 0;
}

.drawer-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 20px;
  border-bottom: 1px solid #444;
}

.drawer-header h2 {
  font-size: 1.1rem;
}

.drawer-close {
  background: none;
  border: none;
  color: var(--text-primary);
  font-size: 1.5rem;
  cursor: pointer;
}

.drawer-content {
  padding: 20px;
}

.drawer-section {
  margin-bottom: 24px;
}

.drawer-section h3 {
  font-size: 0.9rem;
  color: var(--text-secondary);
  margin-bottom: 12px;
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* 表单元素 */
.form-group {
  margin-bottom: 12px;
}

.form-group label {
  display: block;
  margin-bottom: 6px;
  font-size: 0.9rem;
}

.form-group input {
  width: 100%;
  padding: 10px 12px;
  background: #1E1E1E;
  border: 1px solid #444;
  border-radius: var(--radius);
  color: var(--text-primary);
  font-size: 0.95rem;
}

.form-group input:focus {
  outline: none;
  border-color: var(--color-available);
}

/* 按钮样式 */
.btn {
  padding: 10px 16px;
  border: none;
  border-radius: var(--radius);
  cursor: pointer;
  font-size: 0.9rem;
  transition: var(--transition);
}

.btn-primary {
  background: var(--color-available);
  color: #000;
}

.btn-primary:hover {
  background: #FFB74D;
}

.btn-secondary {
  background: #444;
  color: var(--text-primary);
}

.btn-secondary:hover {
  background: #555;
}

.btn-danger {
  background: #e53935;
  color: #fff;
}

.btn-danger:hover {
  background: #f44336;
}

/* 班级列表 */
.class-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.class-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px;
  background: #1E1E1E;
  border-radius: var(--radius);
  cursor: pointer;
  transition: var(--transition);
}

.class-item:hover {
  background: #3D3D3D;
}

.class-item.active {
  border: 2px solid var(--color-available);
}

.class-item-name {
  font-weight: 500;
}

.class-item-count {
  font-size: 0.85rem;
  color: var(--text-secondary);
}

.class-item-actions {
  display: flex;
  gap: 8px;
}

.class-item-actions button {
  padding: 4px 8px;
  font-size: 0.8rem;
  background: #444;
  border: none;
  border-radius: 4px;
  color: var(--text-primary);
  cursor: pointer;
}

/* 操作按钮组 */
.action-buttons {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}

.action-buttons .btn {
  flex: 1;
  min-width: 100px;
}
```

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "feat: 添加布局 CSS 和抽屉面板样式"
```

---

### Task 4: UI 渲染层 - 学号网格

**Files:**
- Modify: `index.html` (添加网格相关 HTML 和 CSS)

- [ ] **Step 1: 添加网格 CSS**

在 `<style>` 中添加：

```css
/* 学号网格区域 */
.student-grid-container {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.current-class-label {
  font-size: 1.1rem;
  margin-bottom: 16px;
  color: var(--text-secondary);
}

.current-class-label strong {
  color: var(--color-available);
}

/* 自适应网格 */
.student-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(60px, 1fr));
  gap: 12px;
  padding: 20px;
  background: rgba(255,255,255,0.02);
  border-radius: var(--radius);
  margin-bottom: 20px;
}

/* 学号方格 */
.student-cell {
  aspect-ratio: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: var(--radius);
  font-size: 1.2rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.15s ease;
  user-select: none;
}

.student-cell.available {
  background: var(--color-available);
  color: #000;
  box-shadow: 0 2px 4px rgba(255, 152, 0, 0.3);
}

.student-cell.used {
  background: var(--color-used);
  color: #fff;
  box-shadow: 0 2px 4px rgba(33, 150, 243, 0.3);
}

.student-cell.selected {
  background: var(--color-selected) !important;
  color: #000 !important;
  box-shadow: 0 0 20px rgba(255, 235, 59, 0.8);
  transform: scale(1.1);
  z-index: 10;
}

.student-cell:not(.available):not(.used):not(.selected) {
  background: #444;
  color: var(--text-primary);
}

.student-cell:hover:not(.selected) {
  transform: scale(1.05);
}

/* 控制栏 */
.control-bar {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 16px;
  padding: 20px;
  background: rgba(255,255,255,0.02);
  border-radius: var(--radius);
}

.control-bar .btn {
  min-width: 120px;
  padding: 14px 24px;
  font-size: 1.1rem;
  font-weight: 600;
}

.btn-start {
  background: #4CAF50;
  color: #fff;
}

.btn-start:hover {
  background: #66BB6A;
}

.btn-end {
  background: #f44336;
  color: #fff;
}

.btn-end:hover {
  background: #e57373;
}

.btn-reset {
  background: #444;
  color: var(--text-primary);
}

/* 无班级提示 */
.no-class-tip {
  text-align: center;
  padding: 60px 20px;
  color: var(--text-secondary);
}

.no-class-tip p {
  margin-bottom: 16px;
}

/* 权重设置弹窗 */
.weight-modal {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) scale(0.9);
  background: var(--bg-panel);
  padding: 24px;
  border-radius: var(--radius);
  box-shadow: 0 4px 20px rgba(0,0,0,0.5);
  z-index: 200;
  opacity: 0;
  visibility: hidden;
  transition: all 0.2s ease;
}

.weight-modal.open {
  opacity: 1;
  visibility: visible;
  transform: translate(-50%, -50%) scale(1);
}

.weight-modal h3 {
  margin-bottom: 16px;
  font-size: 1rem;
}

.weight-modal input {
  width: 80px;
  padding: 8px 12px;
  text-align: center;
  font-size: 1.2rem;
}

.weight-modal-buttons {
  display: flex;
  gap: 12px;
  margin-top: 20px;
  justify-content: flex-end;
}
```

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "feat: 添加学号网格 CSS 样式和动画效果"
```

---

### Task 5: UI 渲染层 - App 渲染器

**Files:**
- Modify: `index.html` (添加 App 渲染器和事件绑定)

- [ ] **Step 1: 添加 App 渲染器**

在 `<script>` 末尾添加：

```javascript
// App - UI 渲染层
const App = {
  isDrawing: false,
  drawInterval: null,
  selectedStudentId: null,

  // 渲染整个应用
  render() {
    const container = document.getElementById('app');
    container.innerHTML = `
      <div class="app-container">
        <div class="main-area">
          <div class="top-bar">
            <h1>🎯 课堂随机点名</h1>
            <button class="settings-btn" onclick="App.toggleDrawer()">⚙️ 设置</button>
          </div>
          <div class="student-grid-container" id="grid-container">
            ${this.renderGrid()}
          </div>
          <div class="control-bar">
            ${this.renderControls()}
          </div>
        </div>
      </div>

      <div class="drawer-overlay" id="drawer-overlay" onclick="App.closeDrawer()"></div>
      <div class="drawer-panel" id="drawer-panel">
        <div class="drawer-header">
          <h2>⚙️ 设置</h2>
          <button class="drawer-close" onclick="App.closeDrawer()">&times;</button>
        </div>
        <div class="drawer-content">
          ${this.renderDrawerContent()}
        </div>
      </div>

      <div class="weight-modal" id="weight-modal">
        <h3>设置权重</h3>
        <div class="form-group">
          <input type="number" id="weight-input" min="0" value="1">
        </div>
        <div class="weight-modal-buttons">
          <button class="btn btn-secondary" onclick="App.closeWeightModal()">取消</button>
          <button class="btn btn-primary" onclick="App.saveWeight()">保存</button>
        </div>
      </div>
    `;

    // 如果有当前班级，自动打开设置
    const currentClass = DataStore.getCurrentClass();
    if (!currentClass && DataStore.getAllClasses().length === 0) {
      this.openDrawer();
    }
  },

  // 渲染学号网格
  renderGrid() {
    const currentClass = DataStore.getCurrentClass();

    if (!currentClass) {
      return `
        <div class="no-class-tip">
          <p>📚 还没有创建班级</p>
          <button class="btn btn-primary" onclick="App.openDrawer()">去创建班级</button>
        </div>
      `;
    }

    const students = currentClass.students || [];
    const className = currentClass.name;

    return `
      <div class="current-class-label">
        当前班级：<strong>${className}</strong>，共 ${students.length} 名学生
      </div>
      <div class="student-grid">
        ${students.map(s => this.renderStudentCell(s)).join('')}
      </div>
    `;
  },

  // 渲染单个学号方格
  renderStudentCell(student) {
    let stateClass = 'available';
    if (student.weight <= 0) {
      stateClass = 'used';
    }
    if (this.selectedStudentId === student.id && this.isDrawing) {
      stateClass = 'selected';
    }

    return `
      <div class="student-cell ${stateClass}"
           data-id="${student.id}"
           onclick="App.onCellClick(${student.id}, event)">
        ${student.name}
      </div>
    `;
  },

  // 渲染控制按钮
  renderControls() {
    const currentClass = DataStore.getCurrentClass();
    const disabled = currentClass ? '' : 'disabled';
    const hasStudents = currentClass && currentClass.students.some(s => s.weight > 0);

    return `
      <button class="btn btn-start" onclick="App.startDraw()" ${disabled} ${!hasStudents ? 'disabled' : ''}>
        ${this.isDrawing ? '停止' : '开始'}
      </button>
      <button class="btn btn-reset" onclick="App.resetWeights()" ${disabled}>
        🔄 重置
      </button>
      <button class="btn btn-secondary" onclick="App.exportData()" ${disabled}>
        📤 导出
      </button>
      <button class="btn btn-secondary" onclick="App.importData()" ${disabled}>
        📥 导入
      </button>
    `;
  },

  // 渲染抽屉内容
  renderDrawerContent() {
    const classes = DataStore.getAllClasses();
    const currentClass = DataStore.getCurrentClass();

    return `
      <div class="drawer-section">
        <h3>🏫 班级管理</h3>
        <div class="form-group">
          <label>班级名称</label>
          <input type="text" id="class-name-input" placeholder="例如：初一(1)班">
        </div>
        <div class="form-group">
          <label>学号数量</label>
          <input type="number" id="class-count-input" placeholder="例如：30" min="1">
        </div>
        <div class="action-buttons">
          <button class="btn btn-primary" onclick="App.createClass()">➕ 新建</button>
        </div>
      </div>

      <div class="drawer-section">
        <h3>📋 班级列表</h3>
        <div class="class-list">
          ${classes.length === 0 ? '<p style="color:var(--text-secondary)">暂无班级</p>' : ''}
          ${classes.map(cls => `
            <div class="class-item ${cls.id === currentClass?.id ? 'active' : ''}"
                 onclick="App.selectClass('${cls.id}')">
              <div>
                <div class="class-item-name">${cls.name}</div>
                <div class="class-item-count">${cls.studentCount} 名学生</div>
              </div>
              <div class="class-item-actions">
                <button onclick="event.stopPropagation(); App.editClass('${cls.id}')">✏️</button>
                <button onclick="event.stopPropagation(); App.deleteClass('${cls.id}')">🗑️</button>
              </div>
            </div>
          `).join('')}
        </div>
      </div>

      <div class="drawer-section">
        <h3>💡 使用说明</h3>
        <p style="font-size:0.85rem; color:var(--text-secondary); line-height:1.6;">
          1. 创建或选择一个班级<br>
          2. 点击方格可设置权重<br>
          3. 点击"开始"进行抽取<br>
          4. 抽中的学号权重-1<br>
          5. 权重为0时不再参与抽取
        </p>
      </div>
    `;
  },

  // 切换抽屉
  toggleDrawer() {
    const overlay = document.getElementById('drawer-overlay');
    const panel = document.getElementById('drawer-panel');
    overlay.classList.toggle('open');
    panel.classList.toggle('open');
  },

  openDrawer() {
    document.getElementById('drawer-overlay').classList.add('open');
    document.getElementById('drawer-panel').classList.add('open');
  },

  closeDrawer() {
    document.getElementById('drawer-overlay').classList.remove('open');
    document.getElementById('drawer-panel').classList.remove('open');
    this.render();
  },

  // 班级管理
  createClass() {
    const nameInput = document.getElementById('class-name-input');
    const countInput = document.getElementById('class-count-input');
    const name = nameInput.value.trim();
    const count = parseInt(countInput.value, 10);

    if (!name) {
      alert('请输入班级名称');
      return;
    }
    if (!count || count < 1) {
      alert('请输入有效的学号数量');
      return;
    }

    const newClass = DataStore.createClass(name, count);
    DataStore.setCurrentClass(newClass.id);
    nameInput.value = '';
    countInput.value = '';
    this.render();
  },

  editClass(classId) {
    const cls = DataStore.getAllClasses().find(c => c.id === classId);
    if (!cls) return;

    const name = prompt('修改班级名称：', cls.name);
    if (name === null) return;

    const count = prompt('修改学号数量：', cls.studentCount);
    if (count === null) return;

    DataStore.updateClass(classId, name, parseInt(count, 10));
    this.render();
  },

  deleteClass(classId) {
    if (!confirm('确定要删除这个班级吗？')) return;
    DataStore.deleteClass(classId);
    this.render();
  },

  selectClass(classId) {
    DataStore.setCurrentClass(classId);
    this.render();
  },

  // 学号方格点击 - 设置权重
  currentEditingStudentId: null,

  onCellClick(studentId, event) {
    // 如果正在抽取中，不响应点击
    if (this.isDrawing) return;

    const currentClass = DataStore.getCurrentClass();
    if (!currentClass) return;

    const student = currentClass.students.find(s => s.id === studentId);
    if (!student) return;

    this.currentEditingStudentId = studentId;
    document.getElementById('weight-input').value = student.weight;
    document.getElementById('weight-modal').classList.add('open');
  },

  closeWeightModal() {
    document.getElementById('weight-modal').classList.remove('open');
    this.currentEditingStudentId = null;
  },

  saveWeight() {
    const weight = parseInt(document.getElementById('weight-input').value, 10);
    if (isNaN(weight) || weight < 0) {
      alert('请输入有效的权重值（≥0）');
      return;
    }

    const currentClass = DataStore.getCurrentClass();
    if (currentClass && this.currentEditingStudentId !== null) {
      DataStore.updateStudentWeight(currentClass.id, this.currentEditingStudentId, weight);
    }

    this.closeWeightModal();
    this.render();
  },

  // 导出数据
  exportData() {
    const json = DataStore.exportData();
    const blob = new Blob([json], { type: 'application/json' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'classroom-data.json';
    a.click();
    URL.revokeObjectURL(url);
  },

  // 导入数据
  importData() {
    const input = document.createElement('input');
    input.type = 'file';
    input.accept = '.json';
    input.onchange = (e) => {
      const file = e.target.files[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = (e) => {
        const content = e.target.result;
        if (DataStore.importData(content)) {
          alert('导入成功！');
          this.render();
        } else {
          alert('导入失败，请检查文件格式！');
        }
      };
      reader.readAsText(file);
    };
    input.click();
  },

  // 重置权重
  resetWeights() {
    if (!confirm('确定要重置所有学号的权重吗？')) return;
    DataStore.resetCurrentClass();
    this.render();
  },

  // 开始抽取
  startDraw() {
    if (this.isDrawing) {
      this.stopDraw();
      return;
    }

    const currentClass = DataStore.getCurrentClass();
    if (!currentClass) return;

    const availableStudents = currentClass.students.filter(s => s.weight > 0);
    if (availableStudents.length === 0) {
      alert('没有可参与抽取的学生！');
      return;
    }

    this.isDrawing = true;
    this.renderControls();

    // 抽取动画 - 由快渐慢
    let currentIndex = 0;
    let remainingSteps = 15; // 总步数
    let intervalTime = 50;    // 初始间隔(ms)

    const animate = () => {
      // 更新当前高亮
      currentIndex = (currentIndex + 1) % availableStudents.length;
      this.selectedStudentId = availableStudents[currentIndex].id;

      // 更新方格高亮
      document.querySelectorAll('.student-cell').forEach(cell => {
        cell.classList.remove('selected');
        if (parseInt(cell.dataset.id) === this.selectedStudentId) {
          cell.classList.add('selected');
        }
      });

      remainingSteps--;

      if (remainingSteps <= 0) {
        // 抽取结束
        this.stopDraw();
        this.confirmSelection(availableStudents[currentIndex]);
        return;
      }

      // 指数衰减控制速度
      intervalTime = 50 + (3000 - 50) * (1 - Math.exp(-remainingSteps / 5));

      this.drawInterval = setTimeout(animate, intervalTime);
    };

    animate();
  },

  // 停止抽取
  stopDraw() {
    this.isDrawing = false;
    if (this.drawInterval) {
      clearTimeout(this.drawInterval);
      this.drawInterval = null;
    }

    // 移除选中状态
    document.querySelectorAll('.student-cell.selected').forEach(cell => {
      cell.classList.remove('selected');
    });

    this.selectedStudentId = null;
    this.renderControls();
  },

  // 确认选中结果
  confirmSelection(student) {
    const currentClass = DataStore.getCurrentClass();
    if (currentClass && student) {
      DataStore.decrementWeight(currentClass.id, student.id);
    }

    // 显示结果
    setTimeout(() => {
      alert(`🎉 抽中学号：${student.name}`);
      this.render();
    }, 100);
  }
};

// 初始化
document.addEventListener('DOMContentLoaded', async () => {
  // 尝试从 data.json 加载初始数据
  await DataStore.tryLoadFromDataJson();

  // 如果没有当前班级但有数据，设置第一个班级为当前
  const data = DataStore.load();
  if (!data.currentClassId && data.classes.length > 0) {
    DataStore.setCurrentClass(data.classes[0].id);
  }

  App.render();
});
```

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "feat: 添加 App UI 渲染器和交互逻辑"
```

---

### Task 6: 验收自检

**Files:**
- Verify: `index.html`

- [ ] **Step 1: 对照验收标准检查实现**

验收标准：
- [ ] 可创建、编辑、删除班级
- [ ] 可设置学号数量，方格正确生成
- [ ] 可点击方格设置权重
- [ ] 点击开始后，学号轮换高亮，由快渐慢，2-3秒停止
- [ ] 选中后权重减1，权重为0的方格变蓝色
- [ ] 点击重置，所有权重恢复初始值
- [ ] 刷新页面后，数据从 localStorage 恢复
- [ ] 支持导出/导入 JSON 备份
- [ ] 界面配色符合活力橙/蓝/灰方案
- [ ] 首次加载时，若 localStorage 为空且存在 data.json，自动加载数据

- [ ] **Step 2: 手动测试关键流程**

1. 创建班级 → 检查方格生成
2. 点击方格 → 检查权重弹窗
3. 点击开始 → 检查动画效果
4. 停止 → 检查权重变化
5. 重置 → 检查权重恢复
6. 导出 → 检查文件生成
7. 刷新页面 → 检查数据恢复

---

### Task 7: 添加示例 data.json

**Files:**
- Create: `data.json`

- [ ] **Step 1: 创建示例数据文件**

```json
{
  "classes": [
    {
      "id": "demo_class_001",
      "name": "初一(1)班",
      "studentCount": 30,
      "students": [
        { "id": 1, "name": "1号", "weight": 1, "initialWeight": 1 },
        { "id": 2, "name": "2号", "weight": 1, "initialWeight": 1 },
        { "id": 3, "name": "3号", "weight": 1, "initialWeight": 1 },
        { "id": 4, "name": "4号", "weight": 1, "initialWeight": 1 },
        { "id": 5, "name": "5号", "weight": 1, "initialWeight": 1 },
        { "id": 6, "name": "6号", "weight": 1, "initialWeight": 1 },
        { "id": 7, "name": "7号", "weight": 1, "initialWeight": 1 },
        { "id": 8, "name": "8号", "weight": 1, "initialWeight": 1 },
        { "id": 9, "name": "9号", "weight": 1, "initialWeight": 1 },
        { "id": 10, "name": "10号", "weight": 1, "initialWeight": 1 },
        { "id": 11, "name": "11号", "weight": 1, "initialWeight": 1 },
        { "id": 12, "name": "12号", "weight": 1, "initialWeight": 1 },
        { "id": 13, "name": "13号", "weight": 1, "initialWeight": 1 },
        { "id": 14, "name": "14号", "weight": 1, "initialWeight": 1 },
        { "id": 15, "name": "15号", "weight": 1, "initialWeight": 1 },
        { "id": 16, "name": "16号", "weight": 1, "initialWeight": 1 },
        { "id": 17, "name": "17号", "weight": 1, "initialWeight": 1 },
        { "id": 18, "name": "18号", "weight": 1, "initialWeight": 1 },
        { "id": 19, "name": "19号", "weight": 1, "initialWeight": 1 },
        { "id": 20, "name": "20号", "weight": 1, "initialWeight": 1 },
        { "id": 21, "name": "21号", "weight": 1, "initialWeight": 1 },
        { "id": 22, "name": "22号", "weight": 1, "initialWeight": 1 },
        { "id": 23, "name": "23号", "weight": 1, "initialWeight": 1 },
        { "id": 24, "name": "24号", "weight": 1, "initialWeight": 1 },
        { "id": 25, "name": "25号", "weight": 1, "initialWeight": 1 },
        { "id": 26, "name": "26号", "weight": 1, "initialWeight": 1 },
        { "id": 27, "name": "27号", "weight": 1, "initialWeight": 1 },
        { "id": 28, "name": "28号", "weight": 1, "initialWeight": 1 },
        { "id": 29, "name": "29号", "weight": 1, "initialWeight": 1 },
        { "id": 30, "name": "30号", "weight": 1, "initialWeight": 1 }
      ]
    }
  ]
}
```

- [ ] **Step 2: Commit**

```bash
git add data.json
git commit -m "feat: 添加示例 data.json 文件"
```

---

## 自检清单

1. **Spec coverage:** 每个设计需求都有对应实现
2. **Placeholder scan:** 无 TBD/TODO
3. **Type consistency:** 方法名一致性检查通过
4. **文件路径:** 所有路径正确
