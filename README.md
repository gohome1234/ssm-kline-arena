# ssm-kline-arena

基于 SSM（Spring + SpringMVC + MyBatis）框架的历史行情双盲交易训练与竞技系统（前后端分离）。

## 项目简介

使用真实历史行情日线数据实现“双盲 K 线训练”：隐藏股票名称与具体年份，用户逐根推进 K 线完成分批买卖、止损风控等决策，结束后揭晓真实标的和历史时期。支持绝境残局挑战、每日统一赛题排行榜、复盘发帖“一键踢馆”及 ECharts 数据可视化分析大屏。

## 技术栈

- 后端：Spring、SpringMVC、MyBatis、Spring AOP、Redis
- 前端：HTML/CSS/JavaScript（Vue）、ECharts
- 数据库：MySQL 8.0
- 构建与版本控制：Maven、Git

## 目录规划

- `backend/`：SSM 后端工程源码
- `frontend/`：前后端分离页面与静态资源
- `sql/`：数据库建表脚本与历史行情初始化数据
- `docs/`：需求分析、数据库设计与接口文档
