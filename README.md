# 信贷变量挖掘工程

基于 Claude Code 的信贷变量挖掘 POC 项目。

## 项目简介

本项目是一个数据分析/信贷变量挖掘项目，用于从交易数据中挖掘有价值的信贷风险变量。项目依赖于 [credit-risk-poc](https://github.com/frankawp/credit-risk-poc) 插件提供的 `credit-risk:mining` 技能。

## 依赖

本工程依赖 [credit-risk-poc](https://github.com/frankliu/Code/credit-risk-poc) 插件。

### 安装依赖插件

```bash
# 添加插件市场
claude /plugin marketplace add https://github.com/frankawp/credit-risk-poc

# 安装插件
claude /plugin install credit-risk@credit-risk-marketplace
```

### 安装 Python 依赖

```bash
pip install pandas numpy scikit-learn featuretools
```

## 数据说明

当前使用 IEEE-CIS 欺诈检测数据集，数据位于 `data/raw/cis-fraud-detection/` 目录：

| 文件 | 说明 |
|------|------|
| train_transaction.csv | 训练集交易数据 |
| train_identity.csv | 训练集身份信息 |
| test_transaction.csv | 测试集交易数据 |
| test_identity.csv | 测试集身份信息 |

详细数据字典见 `data/raw/cis-fraud-detection/data_description.md`。

## 使用方法

安装完成后，直接描述业务问题和数据位置即可启动变量挖掘：

```text
帮我做信贷变量挖掘，数据在 data/raw/cis-fraud-detection/ 目录下
```

或直接使用技能入口：

```text
/credit-risk:mining
```

## 工作流程

1. **了解数据**：分析数据结构和业务背景
2. **启动挖掘**：使用 `credit-risk:mining` 技能进行多轮分析
3. **产出归档**：每轮重要产物自动归档，便于审计回溯
4. **人类可读**：所有变量定义和统计报告清晰易懂

## 目录结构

```text
variable-mining-skill-poc/
├── CLAUDE.md              # 项目级 Claude 配置
├── README.md              # 本文件
├── .gitignore             # Git 忽略规则
├── data/                  # 数据目录
│   └── raw/               # 原始数据
├── outputs/               # 当前轮次产物
└── archives/              # 归档产物
```

## 许可证

MIT
