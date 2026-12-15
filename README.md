# MATLAB 工程计算与环境数据分析指南

基于 **Material for MkDocs** 构建的静态技术文档站，用于系统整理工程计算与环境科学领域常用的 MATLAB 操作规范、数据结构及可视化方法。

- **在线文档地址**：https://del-moonlight.github.io/MatlabGuide/

## 文档目录结构

- **写在最前面（`docs/index.md`）**：站点说明与阅读指引
- **前言（`docs/Foreword.md`）**：编写背景与学习方法说明
- **Chapter 1｜MATLAB 基础：工程计算入门（`docs/Chapter_1.md`）**
  - 开发环境配置与基础操作规范
  - 核心数据结构（矩阵/数组、元胞数组、结构体）与向量化运算
  - 多源数据导入（Excel/CSV/NetCDF）及数据质量控制（异常值与缺失值清洗）
  - 二维/三维数据可视化与常用工程工具箱指南
- **Chapter 2｜环境工程数据可视化（`docs/Chapter_2.md`）**：结合实际环境监测场景的数据分析与绘图案例
- **MATLAB 环境工程入门指南（`docs/compendium.md`）**：常用命令与实践速查

## 维护说明

文档使用 Markdown 编写，配套示例脚本存放于 `docs/MATLABcodes/` 目录，通过 GitHub Actions 自动编译并部署至 GitHub Pages。
