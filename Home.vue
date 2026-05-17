<template>
  <div class="dashboard-container">
    <!-- Sidebar -->
    <aside class="sidebar">
      <div class="sidebar-header">
        <h1><span class="highlight">北部非洲人</span><br />进人出预测系统</h1>
      </div>
      <ul class="nav-menu">
        <li
          v-for="(item, i) in navItems"
          :key="i"
          :class="{ active: activeNav === i }"
          @click="activeNav = i"
        >
          <span class="nav-indicator"></span>
          {{ item }}
        </li>
      </ul>
    </aside>

    <!-- Main Content -->
    <main class="main-content">
      <!-- Top Header -->
      <header class="top-header">
        <h2 class="page-title">当前人进人出预测</h2>
        <div class="date-filter">
          <span class="date-label">期间</span>
          <!-- Inline MonthPicker -->
          <div class="month-picker-wrapper" ref="pickerWrapper">
            <button class="month-picker-trigger" @click="togglePicker">
              {{ formatPeriod(currentPeriod) }}
              <span class="picker-arrow" :class="{ open: pickerOpen }">▾</span>
            </button>
            <div v-if="pickerOpen" class="month-picker-dropdown">
              <div class="picker-header">
                <button class="picker-nav" @click="changeYear(-1)">‹</button>
                <span class="picker-year">{{ pickerYear }}</span>
                <button class="picker-nav" @click="changeYear(1)">›</button>
              </div>
              <div class="picker-months">
                <button
                  v-for="(m, idx) in months"
                  :key="idx"
                  class="picker-month"
                  :class="{ selected: isSelected(idx + 1) }"
                  @click="selectMonth(idx + 1)"
                >
                  {{ m }}
                </button>
              </div>
            </div>
          </div>
        </div>
      </header>

      <div v-show="activeNav === 0" class="page-view">
        <!-- Stats Cards -->
        <section class="stats-section">
        <div class="stat-card" v-for="(card, index) in statsCards" :key="index">
          <div class="card-header">
            <span class="icon-bulb">💡</span> {{ card.title }}
          </div>
          <div class="card-body">
            <table class="card-table">
              <thead>
                <tr>
                  <th></th>
                  <th>年度预算</th>
                  <th>当前预测</th>
                  <th>预测比预算</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(row, rIndex) in card.data" :key="rIndex">
                  <td class="row-label">
                    <span class="blue-bar"></span>{{ row.label }}
                  </td>
                  <td class="bold-num">{{ row.budget }}</td>
                  <td class="bold-num">{{ row.forecast }}</td>
                  <td class="bold-num">{{ row.diff }}</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- Toolbar -->
      <section class="toolbar" :class="{ 'edit-active': editMode }">
        <div class="toolbar-left">
          <button v-if="!editMode" class="btn btn-primary" @click="handleEdit">
            <span class="icon">✏️</span> 启动编辑
          </button>
          <template v-if="editMode">
            <button class="btn btn-gray" @click="handleCancelEdit">取消编辑</button>
            <button class="btn btn-primary" @click="handleSave">保存</button>
            <button class="btn btn-danger" :disabled="selectedRows.length === 0" @click="handleDelete">删除</button>
            <button class="btn btn-primary" @click="handleAdd">+ 添加</button>
          </template>
          <button class="btn btn-secondary" @click="handleExport">
            <span class="icon">📤</span> 导出
          </button>
        </div>
        <div class="toolbar-right">
          <div class="search-group">
            <select v-model="searchField" class="search-select">
              <option value="name">姓名</option>
              <option value="id">工号</option>
              <option value="dept">部门</option>
            </select>
            <span class="divider">|</span>
            <input v-model="searchQuery" type="text" class="search-input" @keyup.enter="handleSearch" />
            <button class="search-btn" @click="handleSearch">🔍</button>
          </div>
          <div class="advanced-filter" @click="toggleAdvancedFilter">
            高级筛选 <span class="arrow-down" :class="{ rotated: showAdvanced }">⌄</span>
          </div>
          <div class="action-icons">
            <!-- Sort Dropdown -->
            <div class="sort-wrapper" ref="sortWrapper">
              <button class="icon-btn" title="排序" @click="toggleSortDropdown">↕️</button>
              <div v-if="showSortDropdown" class="sort-dropdown">
                <div class="sort-dropdown-header">
                  <span class="sort-dropdown-title">排序设置</span>
                  <button v-if="sortColumn" class="sort-clear-btn" @click="clearSort">清除</button>
                </div>
                <div class="sort-column-list">
                  <div
                    v-for="col in sortableColumns"
                    :key="col.key"
                    class="sort-column-item"
                    :class="{ active: sortColumn === col.key }"
                    @click="applySortColumn(col.key)"
                  >
                    <span>{{ col.label }}</span>
                    <span v-if="sortColumn === col.key" class="sort-direction-icon">
                      {{ sortDirection === 'asc' ? '↑' : '↓' }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
            <button class="icon-btn" title="设置" @click="handleSettings">⚙️</button>
          </div>
        </div>
      </section>

      <!-- Data Table -->
      <section class="table-section">
        <div class="table-wrapper">
          <table class="main-table">
            <thead>
              <tr>
                <th class="th-cell checkbox-col">
                  <span v-if="!editMode" class="col-placeholder">#</span>
                  <input v-if="editMode" type="checkbox" @change="toggleSelectAll" :checked="selectedRows.length === sortedTableData.length && sortedTableData.length > 0" />
                </th>
                <th v-for="col in visibleColumns" :key="col.key" class="th-cell" :class="{ 'frozen-col': frozenColumns.includes(col.key) }">
                  {{ col.label }}
                </th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(row, index) in sortedTableData" :key="index" :class="{ 'row-even': index % 2 === 1 }">
                <td class="action-cell">
                  <span class="row-num">{{ index + 1 }}</span>
                  <input v-if="editMode" type="checkbox" class="row-checkbox" :checked="selectedRows.includes(index + 1)" @change="toggleRowSelection(index + 1)" />
                </td>
                <td
                  v-for="col in visibleColumns"
                  :key="col.key"
                  :class="{ 'frozen-col': frozenColumns.includes(col.key) }"
                  @click="editMode && startEditCell(index + 1, col.key)"
                >
                  <template v-if="editingCell && editingCell.row === index + 1 && editingCell.col === col.key">
                    <select
                      v-if="col.key.startsWith('forecast')"
                      v-model="row[col.key]"
                      @change="cancelEditCell"
                      @blur="cancelEditCell"
                      @keyup.esc="cancelEditCell"
                      class="cell-select"
                      autofocus
                    >
                      <option value="">请选择</option>
                      <template v-if="row.isNew">
                        <option value="new coming">new coming</option>
                        <option value="uni recruit">uni recruit</option>
                        <option value="internal recruit">internal recruit</option>
                      </template>
                      <template v-else>
                        <option value="resign">resign</option>
                        <option value="terminate">terminate</option>
                        <option value="leave">leave</option>
                      </template>
                    </select>
                    <input
                      v-else
                      v-model="row[col.key]"
                      @blur="saveCellValue(index + 1, col.key, row[col.key])"
                      @keyup.enter="saveCellValue(index + 1, col.key, row[col.key])"
                      @keyup.esc="cancelEditCell"
                      class="cell-input"
                      autofocus
                    />
                  </template>
                  <span v-else-if="row[col.key] === '在岗'" class="status-badge status-on">在岗</span>
                  <span v-else-if="row[col.key] === '离岗'" class="status-badge status-off">离岗</span>
                  <span v-else>{{ row[col.key] || '—' }}</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="table-footer">
          <span class="row-count">共 {{ sortedTableData.length }} 条记录</span>
          <span>{{ visibleColumns.length }} 列可见</span>
        </div>
      </section>
      </div> <!-- End of activeNav === 0 -->

      <div v-show="activeNav === 1" class="page-view dashboard-view">
        <div class="kpi-cards">
          <div class="kpi-card" v-for="kpi in dashboardMetrics.kpi" :key="kpi.label">
            <div class="kpi-icon">{{ kpi.icon }}</div>
            <div class="kpi-info">
              <div class="kpi-value">{{ kpi.value }}</div>
              <div class="kpi-label">{{ kpi.label }}</div>
            </div>
          </div>
        </div>
        
        <div class="charts-row">
          <div class="chart-container trend-chart">
            <div class="chart-header">
              <h3 class="chart-title">月度预测人数趋势</h3>
            </div>
            <div ref="trendChart" class="echart-box"></div>
          </div>
          <div class="chart-container pie-chart">
            <div class="chart-header">
              <h3 class="chart-title">进出人员构成</h3>
            </div>
            <div ref="pieChart" class="echart-box"></div>
          </div>
        </div>
        
        <div class="charts-row">
          <div class="chart-container bar-chart">
            <div class="chart-header">
              <h3 class="chart-title">各部门净增长预测</h3>
            </div>
            <div ref="barChart" class="echart-box"></div>
          </div>
        </div>
      </div>

      <div v-show="activeNav === 3" class="page-view permission-view">
        <header class="top-header">
          <h2 class="page-title">权限管理</h2>
        </header>

        <section class="toolbar">
          <div class="toolbar-left">
            <button class="btn btn-primary" @click="handleAddUser">
              <span class="icon">+</span> 添加用户
            </button>
          </div>
          <div class="toolbar-right">
            <div class="search-group">
              <input v-model="permissionSearch" type="text" class="search-input" placeholder="搜索姓名/工号" />
              <button class="search-btn">🔍</button>
            </div>
          </div>
        </section>

        <section class="table-section">
          <div class="table-wrapper">
            <table class="main-table">
              <thead>
                <tr>
                  <th class="th-cell">工号</th>
                  <th class="th-cell">姓名</th>
                  <th class="th-cell">角色</th>
                  <th class="th-cell">数据权限</th>
                  <th class="th-cell">状态</th>
                  <th class="th-cell">操作</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(user, index) in filteredPermissionData" :key="index" :class="{ 'row-even': index % 2 === 1 }">
                  <td>{{ user.id }}</td>
                  <td class="bold-text">{{ user.name }}</td>
                  <td>
                    <span class="role-badge" :class="'role-' + user.roleCode">{{ user.roleName }}</span>
                  </td>
                  <td>{{ user.dataScope }}</td>
                  <td>
                    <span class="status-badge" :class="user.active ? 'status-on' : 'status-off'">
                      {{ user.active ? '启用' : '禁用' }}
                    </span>
                  </td>
                  <td class="action-cell-inner">
                    <button class="icon-btn" title="编辑" @click="handleEditUser(user)">✏️</button>
                    <button class="icon-btn delete-btn" title="删除" @click="handleDeleteUser(index)">🗑️</button>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </section>
      </div>

      <!-- Settings Popup -->
      <div v-if="showSettings" class="popup-overlay" @click.self="showSettings = false">
        <div class="popup-panel">
          <div class="popup-header">
            <h3>列设置</h3>
            <button class="popup-close" @click="showSettings = false">✕</button>
          </div>
          <div class="popup-body">
            <div class="popup-section">
              <h4>显示/隐藏列</h4>
              <div class="column-list">
                <div v-for="col in staticColumns" :key="col.key" class="column-item">
                  <label>
                    <input type="checkbox" :checked="col.visible" @change="toggleColumnVisibility(col.key)" />
                    {{ col.label }}
                  </label>
                </div>
              </div>
            </div>
            <div class="popup-section">
              <h4>冻结列 (左侧)</h4>
              <div class="column-list">
                <div v-for="col in staticColumns" :key="col.key" class="column-item">
                  <label>
                    <input type="checkbox" :checked="col.frozen" @change="toggleColumnFreeze(col.key)" />
                    {{ col.label }}
                  </label>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Add Row Popup -->
      <div v-if="showAddPopup" class="popup-overlay" @click.self="closeAddPopup">
        <div class="popup-panel popup-panel-wide">
          <div class="popup-header">
            <h3>添加新记录</h3>
            <button class="popup-close" @click="closeAddPopup">✕</button>
          </div>
          <div class="popup-body">
            <div class="add-form">
              <div v-for="col in allColumns" :key="col.key" class="form-field">
                <label class="form-label">{{ col.label }}</label>
                <select v-if="col.key.startsWith('forecast')" v-model="newRowData[col.key]" class="form-select">
                  <option value="">请选择</option>
                  <option value="new coming">new coming</option>
                  <option value="uni recruit">uni recruit</option>
                  <option value="internal recruit">internal recruit</option>
                </select>
                <input v-else v-model="newRowData[col.key]" class="form-input" :placeholder="'请输入' + col.label" />
              </div>
            </div>
          </div>
          <div class="popup-footer">
            <button class="btn btn-gray" @click="closeAddPopup">取消</button>
            <button class="btn btn-primary" @click="submitAddRow">确认添加</button>
          </div>
        </div>
      </div>

      <!-- User Popup -->
      <div v-if="showUserPopup" class="popup-overlay" @click.self="closeUserPopup">
        <div class="popup-panel">
          <div class="popup-header">
            <h3>{{ editingUserIndex === -1 ? '添加新用户' : '编辑用户' }}</h3>
            <button class="popup-close" @click="closeUserPopup">✕</button>
          </div>
          <div class="popup-body">
            <div class="add-form">
              <div class="form-field">
                <label class="form-label">工号</label>
                <input v-model="userFormData.id" class="form-input" placeholder="请输入工号" />
              </div>
              <div class="form-field">
                <label class="form-label">姓名</label>
                <input v-model="userFormData.name" class="form-input" placeholder="请输入姓名" />
              </div>
              <div class="form-field">
                <label class="form-label">角色</label>
                <select v-model="userFormData.roleCode" class="form-select" @change="handleRoleChange">
                  <option value="admin">系统管理员</option>
                  <option value="manager">部门主管</option>
                  <option value="viewer">查看者</option>
                </select>
              </div>
              <div class="form-field">
                <label class="form-label">状态</label>
                <select v-model="userFormData.active" class="form-select">
                  <option :value="true">启用</option>
                  <option :value="false">禁用</option>
                </select>
              </div>
              <div class="form-field" v-if="userFormData.roleCode === 'manager'" style="grid-column: 1 / -1;">
                <label class="form-label">数据权限 (部门)</label>
                <input v-model="userFormData.dataScope" class="form-input" placeholder="例: 技术部, 市场部" />
              </div>
            </div>
          </div>
          <div class="popup-footer">
            <button class="btn btn-gray" @click="closeUserPopup">取消</button>
            <button class="btn btn-primary" @click="submitUserForm">保存设置</button>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<script>
export default {
  name: 'Dashboard',
  data() {
    return {
      activeNav: 0,
      navItems: [
        '人进人出预测作业中心',
        '人进人出预测数据看板',
        '人进人出实际数据看板',
        '权限管理'
      ],
      currentPeriod: { year: new Date().getFullYear(), month: new Date().getMonth() + 1 },
      pickerOpen: false,
      pickerYear: new Date().getFullYear(),
      months: ['1月','2月','3月','4月','5月','6月','7月','8月','9月','10月','11月','12月'],
      searchField: 'name',
      searchQuery: '',
      showAdvanced: false,
      statsCards: [
        {
          title: '预测比预算',
          data: [
            { label: '整体', budget: '1200', forecast: '500', diff: '200' },
            { label: '中方', budget: '201', forecast: '300', diff: '500' },
            { label: '本地', budget: '10', forecast: '100', diff: '40' }
          ]
        },
        {
          title: '预测比上月',
          data: [
            { label: '整体', budget: '1200', forecast: '500', diff: '200' },
            { label: '中方', budget: '201', forecast: '300', diff: '500' },
            { label: '本地', budget: '10', forecast: '100', diff: '40' }
          ]
        },
        {
          title: '人进比人出',
          data: [
            { label: '整体', budget: '1200', forecast: '500', diff: '200' },
            { label: '中方', budget: '201', forecast: '300', diff: '500' },
            { label: '本地', budget: '10', forecast: '100', diff: '40' }
          ]
        }
      ],
      tableData: [
        { id: 'EMP001', name: '张三', nationality: '中方', dept2: '技术部', dept3: '研发组', industry: 'IT', position: '高级工程师', level: 'P6', lastMonthInOffice: '是' },
        { id: 'EMP002', name: '李四', nationality: '本地', dept2: '市场部', dept3: '销售组', industry: '销售', position: '销售经理', level: 'P5', lastMonthInOffice: '是' },
        { id: 'EMP003', name: '王五', nationality: '中方', dept2: '财务部', dept3: '会计组', industry: '金融', position: '财务主管', level: 'P6', lastMonthInOffice: '否' },
        { id: 'EMP004', name: 'Ahmed', nationality: '本地', dept2: '运营部', dept3: '物流组', industry: '物流', position: '运营专员', level: 'P4', lastMonthInOffice: '是' },
        { id: 'EMP005', name: '赵六', nationality: '中方', dept2: '技术部', dept3: '测试组', industry: 'IT', position: '测试工程师', level: 'P5', lastMonthInOffice: '是' },
        { id: 'EMP006', name: 'Mohammed', nationality: '本地', dept2: '人力资源部', dept3: '招聘组', industry: 'HR', position: '招聘专员', level: 'P4', lastMonthInOffice: '是' },
        { id: 'EMP007', name: '钱七', nationality: '中方', dept2: '技术部', dept3: '运维组', industry: 'IT', position: '运维工程师', level: 'P5', lastMonthInOffice: '否' }
      ],
      editMode: false,
      selectedRows: [],
      editingCell: null,
      originalData: [],
      showSettings: false,
      showAddPopup: false,
      newRowData: {},
      showSortDropdown: false,
      sortColumn: '',
      sortDirection: 'asc',
      staticColumns: [
        { key: 'id', label: '工号', visible: true, frozen: false },
        { key: 'name', label: '姓名', visible: true, frozen: false },
        { key: 'nationality', label: '中本', visible: true, frozen: false },
        { key: 'dept2', label: '二级部门', visible: true, frozen: false },
        { key: 'dept3', label: '最小部门', visible: true, frozen: false },
        { key: 'industry', label: '行业线', visible: true, frozen: false },
        { key: 'position', label: '岗位名称', visible: true, frozen: false },
        { key: 'level', label: '个人职级范围', visible: true, frozen: false },
        { key: 'lastMonthInOffice', label: '上月是否在岗', visible: true, frozen: false }
      ],
      frozenColumns: [],
      permissionSearch: '',
      showUserPopup: false,
      editingUserIndex: -1,
      userFormData: {},
      permissionData: [
        { id: 'ADM001', name: '系统大拿', roleCode: 'admin', roleName: '系统管理员', dataScope: '全部数据', active: true },
        { id: 'EMP001', name: '张三', roleCode: 'manager', roleName: '部门主管', dataScope: '技术部, 研发组', active: true },
        { id: 'EMP002', name: '李四', roleCode: 'viewer', roleName: '查看者', dataScope: '市场部', active: true },
        { id: 'EMP006', name: 'Mohammed', roleCode: 'viewer', roleName: '查看者', dataScope: '人力资源部', active: false }
      ]
    }
  },
  computed: {
    filteredPermissionData() {
      if (!this.permissionSearch) return this.permissionData;
      const s = this.permissionSearch.toLowerCase();
      return this.permissionData.filter(u => u.name.toLowerCase().includes(s) || u.id.toLowerCase().includes(s));
    },
    dynamicColumns() {
      const month = this.currentPeriod.month
      const cols = []
      for (let i = month; i <= 12; i++) {
        const mm = String(i).padStart(2, '0')
        cols.push({ key: `forecast${mm}`, label: `${i}月预测`, visible: true, frozen: false })
      }
      return cols
    },
    allColumns() {
      return [...this.staticColumns, ...this.dynamicColumns]
    },
    visibleColumns() {
      const visible = this.allColumns.filter(c => c.visible !== false)
      const frozen = visible.filter(c => this.frozenColumns.includes(c.key))
      const nonFrozen = visible.filter(c => !this.frozenColumns.includes(c.key))
      return frozen.concat(nonFrozen)
    },
    sortableColumns() {
      return this.visibleColumns
    },
    sortedTableData() {
      if (!this.sortColumn) return this.tableData
      const key = this.sortColumn
      const dir = this.sortDirection === 'asc' ? 1 : -1
      return [...this.tableData].sort((a, b) => {
        const va = a[key] || ''
        const vb = b[key] || ''
        if (va < vb) return -1 * dir
        if (va > vb) return 1 * dir
        return 0
      })
    },
    dashboardMetrics() {
      let expectedJoins = 0;
      let expectedExits = 0;
      let startHeadcount = this.tableData.filter(r => !r.isNew).length;
      const joins = ['new coming', 'uni recruit', 'internal recruit'];
      const exits = ['resign', 'terminate', 'leave'];
      const monthlyTrend = Array(12).fill(0);
      const deptChange = {};
      const reasonBreakdown = { 'new coming': 0, 'uni recruit': 0, 'internal recruit': 0, 'resign': 0, 'terminate': 0, 'leave': 0 };

      this.tableData.forEach(row => {
        this.dynamicColumns.forEach(col => {
          const val = row[col.key];
          if (joins.includes(val)) {
            expectedJoins++;
            reasonBreakdown[val]++;
            const m = parseInt(col.key.replace('forecast', ''), 10);
            for(let i = m-1; i < 12; i++) monthlyTrend[i]++;
            deptChange[row.dept2] = (deptChange[row.dept2] || 0) + 1;
          } else if (exits.includes(val)) {
            expectedExits++;
            reasonBreakdown[val]++;
            const m = parseInt(col.key.replace('forecast', ''), 10);
            for(let i = m-1; i < 12; i++) monthlyTrend[i]--;
            deptChange[row.dept2] = (deptChange[row.dept2] || 0) - 1;
          }
        });
      });

      for(let i = 0; i < 12; i++) monthlyTrend[i] += startHeadcount;
      const endOfYear = monthlyTrend[11] || 0;

      const pieData = Object.keys(reasonBreakdown).map(k => ({ name: k, value: reasonBreakdown[k] })).filter(d => d.value > 0);
      
      return {
        kpi: [
          { label: '当前总人数', value: startHeadcount, icon: '👥' },
          { label: '预计总入职', value: expectedJoins, icon: '📈' },
          { label: '预计总离职', value: expectedExits, icon: '📉' },
          { label: '年底预计人数', value: endOfYear, icon: '🎯' }
        ],
        trendData: monthlyTrend,
        pieData: pieData.length ? pieData : [{name: '无数据', value: 0}],
        deptNames: Object.keys(deptChange),
        deptValues: Object.values(deptChange)
      };
    }
  },
  watch: {
    activeNav(newVal) {
      if (newVal === 1) {
        this.$nextTick(() => {
          this.initCharts()
        })
      }
    },
    dashboardMetrics: {
      deep: true,
      handler() {
        if (this.activeNav === 1) {
          this.$nextTick(() => {
            this.initCharts()
          })
        }
      }
    }
  },
  mounted() {
    document.addEventListener('click', this.handleOutsideClick)
    window.addEventListener('resize', this.resizeCharts)
    if (this.activeNav === 1) this.initCharts()
  },
  beforeDestroy() {
    document.removeEventListener('click', this.handleOutsideClick)
    window.removeEventListener('resize', this.resizeCharts)
  },
  methods: {
    resizeCharts() {
      if (this.trendChartInstance) this.trendChartInstance.resize()
      if (this.pieChartInstance) this.pieChartInstance.resize()
      if (this.barChartInstance) this.barChartInstance.resize()
    },
    initCharts() {
      const ec = window.echarts || (typeof echarts !== 'undefined' ? echarts : null)
      if (!ec) return
      
      const metrics = this.dashboardMetrics
      
      if (this.$refs.trendChart) {
        this.trendChartInstance = ec.getInstanceByDom(this.$refs.trendChart) || ec.init(this.$refs.trendChart)
        this.trendChartInstance.setOption({
          tooltip: { trigger: 'axis' },
          xAxis: { type: 'category', data: ['1月','2月','3月','4月','5月','6月','7月','8月','9月','10月','11月','12月'] },
          yAxis: { type: 'value', min: value => Math.max(0, value.min - 5) },
          series: [{
            data: metrics.trendData,
            type: 'line',
            smooth: true,
            areaStyle: {
              color: new ec.graphic.LinearGradient(0, 0, 0, 1, [
                { offset: 0, color: 'rgba(49, 130, 206, 0.5)' },
                { offset: 1, color: 'rgba(49, 130, 206, 0.05)' }
              ])
            },
            itemStyle: { color: '#3182ce' }
          }]
        })
      }
      
      if (this.$refs.pieChart) {
        this.pieChartInstance = ec.getInstanceByDom(this.$refs.pieChart) || ec.init(this.$refs.pieChart)
        this.pieChartInstance.setOption({
          tooltip: { trigger: 'item' },
          legend: { bottom: '0%' },
          series: [{
            type: 'pie',
            radius: ['40%', '70%'],
            itemStyle: {
              borderRadius: 10,
              borderColor: '#fff',
              borderWidth: 2
            },
            data: metrics.pieData
          }]
        })
      }
      
      if (this.$refs.barChart) {
        this.barChartInstance = ec.getInstanceByDom(this.$refs.barChart) || ec.init(this.$refs.barChart)
        this.barChartInstance.setOption({
          tooltip: { trigger: 'axis' },
          xAxis: { type: 'category', data: metrics.deptNames },
          yAxis: { type: 'value' },
          series: [{
            data: metrics.deptValues,
            type: 'bar',
            itemStyle: {
              color: params => params.value >= 0 ? '#18a058' : '#e44d4d',
              borderRadius: [4, 4, 0, 0]
            }
          }]
        })
      }
    },
    formatPeriod({ year, month }) {
      return `${year}-${String(month).padStart(2, '0')}`
    },
    togglePicker() {
      this.pickerOpen = !this.pickerOpen
      if (this.pickerOpen) this.pickerYear = this.currentPeriod.year
    },
    changeYear(delta) { this.pickerYear += delta },
    isSelected(month) {
      return this.currentPeriod.year === this.pickerYear && this.currentPeriod.month === month
    },
    selectMonth(month) {
      this.currentPeriod = { year: this.pickerYear, month }
      this.pickerOpen = false
    },
    handleOutsideClick(e) {
      if (this.$refs.pickerWrapper && !this.$refs.pickerWrapper.contains(e.target)) {
        this.pickerOpen = false
      }
      if (this.$refs.sortWrapper && !this.$refs.sortWrapper.contains(e.target)) {
        this.showSortDropdown = false
      }
    },
    handleEdit() {
      this.originalData = JSON.parse(JSON.stringify(this.tableData))
      this.editMode = true
    },
    handleCancelEdit() {
      this.tableData = JSON.parse(JSON.stringify(this.originalData))
      this.editMode = false
      this.selectedRows = []
      this.editingCell = null
    },
    handleSave() {
      this.originalData = JSON.parse(JSON.stringify(this.tableData))
      this.editMode = false
      this.selectedRows = []
      this.editingCell = null
    },
    handleDelete() {
      if (!this.selectedRows.length) return
      this.selectedRows.sort((a, b) => b - a).forEach(i => this.tableData.splice(i - 1, 1))
      this.selectedRows = []
    },
    handleAdd() {
      const row = {}
      this.allColumns.forEach(c => { row[c.key] = '' })
      this.newRowData = row
      this.showAddPopup = true
    },
    submitAddRow() {
      this.tableData.push({ ...this.newRowData, isNew: true })
      this.showAddPopup = false
      this.newRowData = {}
    },
    closeAddPopup() {
      this.showAddPopup = false
      this.newRowData = {}
    },
    toggleSelectAll(e) {
      this.selectedRows = e.target.checked ? this.tableData.map((_, i) => i + 1) : []
    },
    toggleRowSelection(index) {
      const idx = this.selectedRows.indexOf(index)
      idx > -1 ? this.selectedRows.splice(idx, 1) : this.selectedRows.push(index)
    },
    startEditCell(rowIndex, colKey) {
      this.editingCell = { row: rowIndex, col: colKey }
    },
    saveCellValue(rowIndex, colKey, newValue) {
      this.tableData[rowIndex - 1][colKey] = newValue
      this.editingCell = null
    },
    cancelEditCell() { this.editingCell = null },
    handleExport() { console.log('Export triggered') },
    handleSearch() { console.log('Search:', this.searchField, this.searchQuery) },
    toggleAdvancedFilter() { this.showAdvanced = !this.showAdvanced },
    handleSettings() { this.showSettings = !this.showSettings },
    toggleSortDropdown() { this.showSortDropdown = !this.showSortDropdown },
    applySortColumn(key) {
      if (this.sortColumn === key) {
        this.sortDirection = this.sortDirection === 'asc' ? 'desc' : 'asc'
      } else {
        this.sortColumn = key
        this.sortDirection = 'asc'
      }
    },
    clearSort() {
      this.sortColumn = ''
      this.sortDirection = 'asc'
      this.showSortDropdown = false
    },
    toggleColumnVisibility(key) {
      const col = this.staticColumns.find(c => c.key === key)
      if (col) col.visible = !col.visible
    },
    toggleColumnFreeze(key) {
      const col = this.staticColumns.find(c => c.key === key)
      if (col) {
        col.frozen = !col.frozen
        this.frozenColumns = this.staticColumns.filter(c => c.frozen).map(c => c.key)
      }
    },
    handleAddUser() {
      this.userFormData = { id: '', name: '', roleCode: 'viewer', roleName: '查看者', dataScope: '', active: true };
      this.editingUserIndex = -1;
      this.showUserPopup = true;
    },
    handleEditUser(user) {
      this.userFormData = { ...user };
      this.editingUserIndex = this.permissionData.indexOf(user);
      this.showUserPopup = true;
    },
    handleDeleteUser(index) {
      if (confirm('确定要删除该用户吗？')) {
        this.permissionData.splice(index, 1);
      }
    },
    handleRoleChange() {
      const roles = { admin: '系统管理员', manager: '部门主管', viewer: '查看者' };
      this.userFormData.roleName = roles[this.userFormData.roleCode];
      if (this.userFormData.roleCode === 'admin') this.userFormData.dataScope = '全部数据';
    },
    closeUserPopup() {
      this.showUserPopup = false;
      this.userFormData = {};
    },
    submitUserForm() {
      if (this.editingUserIndex === -1) {
        this.permissionData.push({ ...this.userFormData });
      } else {
        this.permissionData.splice(this.editingUserIndex, 1, { ...this.userFormData });
      }
      this.closeUserPopup();
    }
  }
}
</script>

<style scoped>
/* Reset & Base */
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.dashboard-container {
  display: flex;
  height: 100vh;
  width: 100%;
  overflow: hidden;
  font-family: 'Helvetica Neue', Helvetica, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', Arial, sans-serif;
  background-color: #fcfdfe;
  color: #333;
  font-size: 14px;
}

/* Sidebar */
.sidebar {
  width: 240px;
  flex-shrink: 0;
  background: linear-gradient(180deg, #e4eff8 0%, #cce0f5 100%);
  border-right: 1px solid #dcdfe6;
  display: flex;
  flex-direction: column;
  overflow-y: auto;
}

.sidebar-header {
  padding: 30px 20px;
  color: #2b579a;
}

.sidebar-header h1 {
  font-size: 18px;
  font-weight: 600;
  line-height: 1.5;
}

.highlight {
  color: #1a4c8a;
}

.nav-menu {
  list-style: none;
  margin-top: 20px;
}

.nav-menu li {
  padding: 15px 20px;
  font-size: 14px;
  color: #5c7a99;
  cursor: pointer;
  display: flex;
  align-items: center;
  margin-bottom: 5px;
  transition: background-color 0.2s;
}

.nav-menu li:hover:not(.active) {
  background-color: rgba(49, 130, 206, 0.08);
}

.nav-indicator {
  display: inline-block;
  width: 3px;
  height: 16px;
  background-color: #90b3d6;
  margin-right: 10px;
  flex-shrink: 0;
}

.nav-menu li.active {
  background-color: #3182ce;
  color: white;
}

.nav-menu li.active .nav-indicator {
  background-color: white;
}

/* Main Content */
.main-content {
  flex: 1;
  min-width: 0;
  padding: 20px 30px;
  display: flex;
  flex-direction: column;
  overflow-y: auto;
  gap: 20px;
}

/* Top Header */
.top-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-shrink: 0;
}

.page-title {
  font-size: 20px;
  color: #3182ce;
  font-weight: bold;
}

.date-filter {
  display: flex;
  align-items: center;
  gap: 10px;
}

.date-label {
  color: #666;
  font-size: 14px;
}

/* Inline MonthPicker */
.month-picker-wrapper {
  position: relative;
}

.month-picker-trigger {
  border: 1px solid #dcdfe6;
  background: white;
  padding: 7px 12px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  color: #333;
  display: flex;
  align-items: center;
  gap: 6px;
  min-width: 110px;
  justify-content: space-between;
}

.month-picker-trigger:hover {
  border-color: #3182ce;
}

.picker-arrow {
  font-size: 12px;
  color: #999;
  display: inline-block;
  transition: transform 0.2s;
}

.picker-arrow.open {
  transform: rotate(180deg);
}

.month-picker-dropdown {
  position: absolute;
  top: calc(100% + 6px);
  right: 0;
  background: white;
  border: 1px solid #dcdfe6;
  border-radius: 6px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.12);
  z-index: 100;
  width: 220px;
  padding: 12px;
}

.picker-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 12px;
}

.picker-year {
  font-weight: 600;
  color: #333;
}

.picker-nav {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 18px;
  color: #666;
  padding: 0 8px;
  line-height: 1;
  border-radius: 4px;
}

.picker-nav:hover {
  background-color: #f0f4f8;
  color: #3182ce;
}

.picker-months {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 6px;
}

.picker-month {
  background: none;
  border: 1px solid transparent;
  border-radius: 4px;
  padding: 7px 4px;
  cursor: pointer;
  font-size: 13px;
  color: #333;
  text-align: center;
  transition: all 0.15s;
}

.picker-month:hover {
  background-color: #e8f2ff;
  border-color: #3182ce;
  color: #3182ce;
}

.picker-month.selected {
  background-color: #3182ce;
  color: white;
  border-color: #3182ce;
}

/* Stats Cards */
.stats-section {
  display: flex;
  gap: 20px;
  flex-shrink: 0;
}

.stat-card {
  flex: 1;
  min-width: 0;
  background: linear-gradient(180deg, #f0f7ff 0%, #e6f0fa 100%);
  border-radius: 8px;
  border: 1px solid #d5e6f7;
  overflow: hidden;
}

.card-header {
  background-color: #3b8cf0;
  color: white;
  padding: 10px 15px;
  font-size: 14px;
  font-weight: 500;
  display: flex;
  align-items: center;
  gap: 8px;
}

.card-body {
  padding: 12px 15px;
}

.card-table {
  width: 100%;
  border-collapse: collapse;
  text-align: center;
  font-size: 13px;
}

.card-table th {
  color: #666;
  font-weight: normal;
  padding-bottom: 8px;
}

.card-table td {
  padding: 5px 0;
  color: #333;
}

.row-label {
  text-align: left;
}

.row-label-inner {
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.blue-bar {
  display: inline-block;
  width: 3px;
  height: 12px;
  background-color: #3b8cf0;
  margin-right: 6px;
  vertical-align: middle;
  flex-shrink: 0;
}

.bold-num {
  font-weight: bold;
  color: #1a56a8;
}

/* Toolbar */
.toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-shrink: 0;
  background-color: white;
  padding: 10px 0;
  flex-wrap: wrap;
  gap: 10px;
}

.toolbar-left,
.toolbar-right {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}

.btn {
  padding: 8px 18px;
  border-radius: 4px;
  border: none;
  cursor: pointer;
  font-size: 14px;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  white-space: nowrap;
  transition: opacity 0.15s;
}

.btn:hover {
  opacity: 0.88;
}

.btn-primary {
  background-color: #2b3a67;
  color: white;
}

.btn-secondary {
  background-color: #58a3f7;
  color: white;
}

.search-group {
  display: flex;
  align-items: center;
  border: 1px solid #dcdfe6;
  border-radius: 4px;
  background: white;
  overflow: hidden;
}

.search-select {
  border: none;
  outline: none;
  padding: 7px 8px;
  color: #606266;
  background: transparent;
  font-size: 13px;
}

.divider {
  color: #dcdfe6;
}

.search-input {
  border: none;
  outline: none;
  padding: 7px 8px;
  width: 140px;
  font-size: 13px;
}

.search-btn {
  background: none;
  border: none;
  cursor: pointer;
  padding: 7px 10px;
  color: #999;
  font-size: 14px;
}

.search-btn:hover {
  color: #3182ce;
}

.advanced-filter {
  color: #606266;
  font-size: 14px;
  cursor: pointer;
  white-space: nowrap;
  user-select: none;
}

.arrow-down {
  display: inline-block;
  font-size: 14px;
  color: #999;
  transition: transform 0.2s;
}

.arrow-down.rotated {
  transform: rotate(180deg);
}

.action-icons {
  display: flex;
  gap: 8px;
}

.icon-btn {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 16px;
  color: #606266;
  padding: 4px;
  border-radius: 4px;
  transition: background-color 0.15s;
}

.icon-btn:hover {
  background-color: #f0f4f8;
}

/* Data Table */
.table-section {
  background-color: white;
  border-radius: 6px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.08);
  overflow: auto;
  flex: 1;
  min-height: 0;
  border: 1px solid #e8ecf1;
}

.table-wrapper {
  overflow: auto;
  max-height: 100%;
}

.frozen-col {
  position: sticky;
  left: 0;
  background-color: #f4f6f9;
  z-index: 2;
  border-right: 2px solid #d0d7e2;
}

.checkbox-col {
  position: sticky;
  left: 0;
  z-index: 3;
  background-color: #fafafa;
}

.table-section thead .frozen-col {
  background: linear-gradient(180deg, #f0f2f5 0%, #e4e8ed 100%);
  z-index: 4;
  border-right: 2px solid #d0d7e2;
}

.th-cell.frozen-col {
  position: sticky;
  left: 0;
}

.table-section thead .checkbox-col {
  z-index: 5;
  background-color: #fafafa;
}

.main-table {
  width: 100%;
  border-collapse: collapse;
  text-align: center;
  font-size: 13px;
  table-layout: auto;
}

.main-table thead {
  position: sticky;
  top: 0;
  z-index: 3;
}

.th-cell {
  padding: 12px 14px;
  color: #1a1a2e;
  font-weight: 600;
  background: linear-gradient(180deg, #f8f9fb 0%, #eef1f5 100%);
  position: relative;
  white-space: nowrap;
  border-bottom: 2px solid #d0d7e2;
  font-size: 13px;
  text-align: center;
  letter-spacing: 0.3px;
}

.col-divider {
  color: #dcdfe6;
  font-weight: 300;
  position: absolute;
  right: 0;
  top: 50%;
  transform: translateY(-50%);
}

.main-table td {
  padding: 10px 14px;
  border-bottom: 1px solid #eef0f4;
  white-space: nowrap;
  color: #333;
  font-size: 13px;
  transition: background-color 0.1s;
}

.main-table tbody tr:hover td {
  background-color: #e8f0fe !important;
}

.main-table tbody tr:hover .frozen-col {
  background-color: #dce8f8 !important;
}

/* Fixed: action-cell uses inline-flex inside a td — wrap content in a span */
.action-cell {
  white-space: nowrap;
  background-color: #fafafa;
  border-right: 1px solid #eef0f4;
}

.action-cell-inner {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
}

.row-num {
  min-width: 18px;
  color: #606266;
  font-size: 12px;
}

.edit-icon {
  cursor: pointer;
  color: #409eff;
  font-size: 12px;
}

.row-checkbox {
  cursor: pointer;
}

.checkbox-col {
  width: 50px;
}

.table-section td {
  cursor: default;
}

.table-section td:hover {
  background-color: #f5f7fa;
}

.cell-input, .cell-select {
  width: 100%;
  padding: 4px 8px;
  border: 1px solid #409eff;
  border-radius: 4px;
  font-size: 13px;
  outline: none;
  background-color: #fff;
}

.col-placeholder {
  color: #909399;
  font-size: 12px;
}

.row-even td {
  background-color: #f5f8fc;
}

.row-even .frozen-col {
  background-color: #edf2f8;
}

.btn-gray {
  background-color: #909399;
  color: white;
}

.btn-danger {
  background-color: #f56c6c;
  color: white;
}

.btn-danger:disabled {
  background-color: #fab6b6;
  cursor: not-allowed;
}

.btn-danger:hover:not(:disabled) {
  background-color: #f78989;
}

/* Sort Dropdown */
.sort-wrapper {
  position: relative;
}

.sort-dropdown {
  position: absolute;
  top: calc(100% + 6px);
  right: 0;
  background: white;
  border: 1px solid #e4e7ed;
  border-radius: 8px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.1);
  z-index: 200;
  width: 200px;
  overflow: hidden;
}

.sort-dropdown-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 14px;
  border-bottom: 1px solid #ebeef5;
}

.sort-dropdown-title {
  font-size: 13px;
  font-weight: 600;
  color: #303133;
}

.sort-clear-btn {
  background: none;
  border: none;
  font-size: 12px;
  color: #409eff;
  cursor: pointer;
}

.sort-clear-btn:hover {
  color: #1a6fd1;
}

.sort-column-list {
  max-height: 240px;
  overflow-y: auto;
}

.sort-column-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 14px;
  font-size: 13px;
  color: #606266;
  cursor: pointer;
  transition: background-color 0.15s;
}

.sort-column-item:hover {
  background-color: #f0f7ff;
}

.sort-column-item.active {
  background-color: #ecf5ff;
  color: #409eff;
  font-weight: 500;
}

.sort-direction-icon {
  font-size: 14px;
  font-weight: bold;
}

/* Popup (Settings + Add) */
.popup-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.45);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.popup-panel {
  background: white;
  border-radius: 10px;
  width: 420px;
  max-height: 80vh;
  overflow-y: auto;
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.18);
}

.popup-panel-wide {
  width: 560px;
}

.popup-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 18px 24px;
  border-bottom: 1px solid #ebeef5;
}

.popup-header h3 {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
  color: #1a1a2e;
}

.popup-close {
  background: none;
  border: none;
  font-size: 18px;
  cursor: pointer;
  color: #909399;
  transition: color 0.15s;
}

.popup-close:hover {
  color: #303133;
}

.popup-body {
  padding: 20px 24px;
}

.popup-section {
  margin-bottom: 20px;
}

.popup-section h4 {
  margin: 0 0 12px;
  font-size: 14px;
  color: #606266;
  font-weight: 500;
}

.popup-footer {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  padding: 14px 24px;
  border-top: 1px solid #ebeef5;
}

/* Add Form */
.add-form {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.form-field {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.form-label {
  font-size: 13px;
  color: #606266;
  font-weight: 500;
}

.form-input, .form-select {
  padding: 8px 12px;
  border: 1px solid #dcdfe6;
  border-radius: 6px;
  font-size: 13px;
  outline: none;
  transition: border-color 0.2s;
  width: 100%;
  background-color: #fff;
}

.form-input:focus, .form-select:focus {
  border-color: #409eff;
  box-shadow: 0 0 0 2px rgba(64, 158, 255, 0.1);
}

.column-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.column-item label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  font-size: 14px;
  color: #303133;
}

.column-item input[type="checkbox"] {
  cursor: pointer;
  accent-color: #3182ce;
}

/* Status Badges */
.status-badge {
  display: inline-block;
  padding: 2px 10px;
  border-radius: 12px;
  font-size: 12px;
  font-weight: 500;
  line-height: 1.6;
}

.status-on {
  background-color: #e8f8ef;
  color: #18a058;
  border: 1px solid #b8e6cc;
}

.status-off {
  background-color: #fef0f0;
  color: #e44d4d;
  border: 1px solid #f5c4c4;
}

/* Edit Mode Indicator */
.toolbar.edit-active {
  background-color: #f0f7ff;
  border-left: 3px solid #409eff;
  padding-left: 12px;
  border-radius: 4px;
}

/* Table Footer */
.table-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 16px;
  background: #f8f9fb;
  border-top: 1px solid #ebeef5;
  font-size: 13px;
  color: #606266;
  flex-shrink: 0;
}

.table-footer .row-count {
  font-weight: 500;
}

/* Dashboard View */
.page-view {
  display: flex;
  flex-direction: column;
  gap: 20px;
  flex: 1;
  min-height: 0;
}

.dashboard-view {
  gap: 24px;
  overflow-y: auto;
  padding-bottom: 20px;
}

.kpi-cards {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  flex-shrink: 0;
}

.kpi-card {
  background: white;
  border-radius: 12px;
  padding: 20px;
  display: flex;
  align-items: center;
  gap: 16px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.04);
  border: 1px solid #edf2f7;
  transition: transform 0.2s, box-shadow 0.2s;
}

.kpi-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
}

.kpi-icon {
  width: 54px;
  height: 54px;
  border-radius: 12px;
  background: linear-gradient(135deg, #e6f0fa 0%, #cce0f5 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  flex-shrink: 0;
}

.kpi-info {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.kpi-value {
  font-size: 28px;
  font-weight: bold;
  color: #1a202c;
  line-height: 1.2;
}

.kpi-label {
  font-size: 14px;
  color: #718096;
}

.charts-row {
  display: flex;
  gap: 20px;
  flex-shrink: 0;
  height: 380px;
}

.chart-container {
  background: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.04);
  border: 1px solid #edf2f7;
  display: flex;
  flex-direction: column;
}

.trend-chart, .bar-chart {
  flex: 2;
}

.pie-chart {
  flex: 1;
}

.chart-header {
  margin-bottom: 16px;
}

.chart-title {
  font-size: 16px;
  font-weight: 600;
  color: #2d3748;
  margin: 0;
}

.echart-box {
  flex: 1;
  width: 100%;
  min-height: 0;
}

/* Permission View */
.permission-view {
  padding-bottom: 20px;
}

.bold-text {
  font-weight: 600;
  color: #1a202c;
}

.role-badge {
  display: inline-block;
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 12px;
  font-weight: 600;
}

.role-admin {
  background-color: #fff0f0;
  color: #e53e3e;
  border: 1px solid #fed7d7;
}

.role-manager {
  background-color: #ebf8ff;
  color: #3182ce;
  border: 1px solid #bee3f8;
}

.role-viewer {
  background-color: #f7fafc;
  color: #718096;
  border: 1px solid #e2e8f0;
}

.delete-btn {
  color: #e53e3e;
}

.delete-btn:hover {
  background-color: #fff5f5;
}
</style>