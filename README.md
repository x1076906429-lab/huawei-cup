# 华为杯｜多模态情感预测与证据定位

> 第七章材料包：解释文本、音频和视觉如何影响冻结模型的预测。

[章节正文](问题三第七章正文.md) · [材料包索引](README_第七章材料包.md) · [贡献指南](CONTRIBUTING.md)

---

## 阅读路线

| 想看什么 | 入口 | 证据范围 |
| --- | --- | --- |
| 理解研究方法 | [第七章正文](问题三第七章正文.md) | 遮蔽对照、忠实度与稳定性 |
| 查解释方法如何验证 | [忠实度](阶段八_解释忠实度分析.md) · [稳定性](阶段八_解释稳定性分析.md) | 附件 2 验证集；同一冻结模型 |
| 查附件 4 的预测结果 | [预测说明](阶段九_附件4预测与解释说明.md) · [交付 CSV](q3_attachment4_predictions_explanations.csv) | 无标签预测；不计算监督指标 |
| 做人工复核 | [回看指南](阶段九_人工回看指南.md) · [验收表](阶段九_最终验收表.md) | 关键帧、解释卡和回看记录 |
| 核对归档文件 | [阶段八校验和](阶段八_文件校验和.txt) · [阶段九校验和](阶段九_文件校验和.txt) | 区分原始归档与二次整理版本 |

## 结果能说明什么

时间和帧号是重建的近似位置，用于定位复核。遮蔽贡献是相对于当前基线的边际效应，不作因果解释；同一模型下的解释稳定性不等于跨训练种子稳定。这是章节材料和结果归档，不是一键训练项目。

## Contributors

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/x1076906429-lab">
        <img src="https://avatars.githubusercontent.com/u/255869880?v=4" width="72" alt="x1076906429-lab"/><br />
        <sub><b>x1076906429-lab</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/claude">
        <img src="https://avatars.githubusercontent.com/u/81847?v=4" width="72" alt="Claude"/><br />
        <sub><b>Claude</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/codex">
        <img src="https://avatars.githubusercontent.com/u/267193182?v=4" width="72" alt="Codex"/><br />
        <sub><b>Codex</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/apps/gemini-code-assist">
        <img src="https://avatars.githubusercontent.com/in/956858?v=4" width="72" alt="Antigravity"/><br />
        <sub><b>Antigravity</b></sub>
      </a>
    </td>
  </tr>
</table>
