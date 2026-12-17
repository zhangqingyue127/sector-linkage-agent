# 板块联动研究 Agent

[打开历史研究台](https://zhangqingyue127.github.io/sector-linkage-agent/) 查看 83 个交易日的行业指标、78 个交易日的概念扩散、跨期预测、检查与候选账本，以及 229 条 Agent 运行记录的工具顺序。页面沿用原研究台的行业排序、概念关系和预测图表。市场面板随日期联动，实验与候选面板汇总全期。数据来自原项目留下的聚合文件与账本；公开版提供静态历史回放。可在仓库根目录运行 `python -m http.server 8000 --directory docs`，访问 `http://localhost:8000/`。导出脚本 [export_sector.py](scripts/export_sector.py) 列出了公开字段，重建数据需要原始项目的 runtime 目录、pandas 和 PyArrow。

