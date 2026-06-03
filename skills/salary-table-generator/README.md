# Excel工资表自动制作 Skill

这是一个为 Opencode 设计的完整HR工资管理自动化技能包。

## 🎯 核心功能

- ✅ **完整工资结构** - 支持34个工资字段的全面工资管理
- ✅ **自动计算** - 智能计算各项补贴、浮动工资、税务、社保等
- ✅ **批量导出** - 一键生成 Excel 工资表、工资条、CSV、JSON
- ✅ **个性化配置** - 支持部门、岗位级差异化工资配置
- ✅ **统计分析** - 按部门生成工资统计报告
- ✅ **易于集成** - 可作为 Opencode Skill 或独立 Python 模块使用

## 📦 安装依赖

```bash
pip install openpyxl pandas python-dateutil
```

## 🚀 快速开始

### 运行完整示例

```bash
cd examples
python complete_workflow.py
```

### 在 Python 中使用

```python
from scripts.salary_calculator import SalaryCalculator
from scripts.excel_generator import ExcelGenerator

# 初始化
calc = SalaryCalculator()
gen = ExcelGenerator()

# 导入员工数据
employees = calc.load_from_csv('employee_data.csv')

# 计算工资
for emp in employees:
    detail = calc.calculate_complete_salary(emp)
    emp.update(detail)

# 生成工资表
gen.create_payroll_sheet(employees, 'payroll_2024_01.xlsx')

# 生成工资条
for emp in employees:
    gen.create_payslip(emp, output_dir='payslips/')
```

## 📋 工资表字段 (34个)

### 基本信息 (7字段)
序号、姓名、状态、部门、岗位、银行账号、身份证号

### 固定工资 (5字段)
基本工资、岗位工资、职级工资、全勤奖、固定工资合计

### 补贴 (7字段)
学历工资、工龄工资、住房补贴、用餐补贴、地区补贴、其他补贴、附加工资合计

### 浮动工资 (3字段)
加班工资、绩效工资、浮动工资合计

### 调整项 (2字段)
调整数、考勤扣款

### 应付薪酬 (1字段)
应付薪酬合计

### 社保公积金 (4字段)
代扣社保医保、公积金、代扣其他、社保小计

### 个税 (2字段)
税前工资、个人所得税

### 其他扣款 (2字段)
个人借款、其他扣款

### 实发工资 (1字段)
实发工资合计

## 📁 文件结构

```
skills/salary-table-generator/
├── SKILL.md                    # Skill 文档
├── README.md                   # 本文件
├── scripts/
│   ├── salary_calculator.py    # 工资计算引擎
│   └── excel_generator.py      # Excel 生成工具
├── templates/
│   └── config_default.json     # 默认配置
├── examples/
│   ├── complete_workflow.py    # 完整示例
│   └── data/                   # 数据示例目录
└── requirements.txt            # 依赖列表
```

## 📄 许可证

MIT License

## 👨‍💻 贡献者

Opencode Community

---

**需要帮助？** 查看 `examples/` 目录的完整工作流示例！
