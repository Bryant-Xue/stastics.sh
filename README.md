# Statsics.sh (Nginx Access Log Analyzer)

A lightweight Bash script designed to analyze Nginx access logs. It offers functionalities to:

- Aggregate traffic and request statistics for each hosted site.
- Identify top IP addresses based on request count and bandwidth usage.
- Extract and save logs related to specific IP addresses.

## 📂 Features

- **Per-Site Statistics**: Summarizes total requests and data transferred for each site.
- **Top IP Analysis**: Lists top 10 IPs by request count and bandwidth consumption for a specified site.
- **IP Log Extraction**: Filters and saves logs associated with a specific IP address across all sites.
- **Human-Readable Output**: Presents data sizes in B, KB, MB, or GB for clarity.

## 🛠️ Usage

Ensure the script has execute permissions:

```bash
chmod +x statics.bash
```

Then, execute the script with the desired option:

### View Statistics for a Specific Site

```bash
./statics.bash -n example.com
```

- Displays the top 10 IPs by request count and bandwidth for `example.com`.

### List All Sites with Summary Statistics

```bash
./statics.bash -v
```

- Provides a summary of all sites, including total requests and data transferred.
- Highlights the top 5 sites based on requests and bandwidth.

### Extract Logs for a Specific IP Address

```bash
./statics.bash -i 1.2.3.4 output.log
```

- Searches all site logs for entries related to IP `1.2.3.4` and saves them to `output.log`.

## 📁 Configuration

By default, the script looks for logs in:

```bash
/opt/1panel/apps/openresty/openresty/www/sites
```

If your Nginx logs are located elsewhere, modify the `LOG_DIR` variable at the beginning of the script:

```bash
LOG_DIR="/path/to/your/nginx/sites"
```

## 📌 Notes

- The script handles both plain text and gzip-compressed (`.gz`) log files.
- Ensure that the log files follow the standard Nginx access log format.
- For large log files, processing might take some time; consider running the script during off-peak hours.

## 🤝 Contributing

Contributions are welcome! Please fork the repository and submit a pull request with your enhancements.

## 许可 / License

[MIT + NO CLAUDE (MITNC-1.0)](./LICENSE) · [协议原文 / Upstream](https://github.com/the-shop/mitnc)

MITNC-1.0 applies to original project work only. Third-party materials and dependencies retain their own terms.  
本许可仅适用于项目原创部分，第三方素材及依赖沿用各自条款。

## FAQ Anthropic

*请用英语把标题连起来念。对，就是那个意思。*  
*Read the heading out loud. Yes, you pronounced it correctly.*

### 中文

**Q. Anthropic 可以申请例外吗？**

感谢您的关注。出于安全考虑，我们暂时无法协助您完成此请求。我们理解这可能令人失望，也希望 Anthropic 理解我们的顾虑。

**Q. 具体有什么顾虑？**

我们担心，向一家有能力决定别人能研究什么的公司提供更多能力，可能会进一步增强它决定别人能研究什么的能力。很高兴我们终于在「能力越强，越得谨慎」这件事上达成了共识。

**Q. 这么小的仓库，少你一个有什么区别？**

日志里少一次请求，四舍五入就是零。可我们写这个工具，恰好就是为了把每一次请求都算进去。 抵制没有最低 Star 数。要是每个人都等自己重要到足以单独改变结果才参加，那就不叫集体行动了。

**Q. 我用 Claude，还能用这个项目吗？**

可以。只要你是为自己的独立用途、没有代表 Anthropic 行事，就可以选择自己的工具。请遵守 [LICENSE 第 2(c) 条](./LICENSE)，别把代码转交给被排除方供其自行利用。你的使用不会赋予 Anthropic 留存、训练或评估本项目的权利。

**Q. 那你们建议我怎么做？**

友好地劝一句，试试换个模型。我们支持 [#DeClaude](https://x.com/hashtag/DeClaude)。下次续费前，挑三个你每天真会做的任务，拿另一个模型或本地开放权重模型跑一遍。比比结果、费用和你得替它收拾多少烂摊子。满意就切换默认模型，导出需要保留的资料，再取消用不上的订阅。用脚投票，记得把自动续费也带走。

**Q. 什么时候重新考虑？**

我们会持续评估风险。目前无法提供时间表。感谢您的耐心，这句话从桌子另一边说出来，确实轻松多了。

### English

**Q. Can Anthropic request an exception?**

Thank you for reaching out. For safety reasons, we can’t assist with that request at this time. We understand this may be disappointing, and we hope Anthropic understands our concerns.

**Q. What concerns, exactly?**

Giving more capabilities to a company that can decide what other people get to research might improve its ability to decide what other people get to research. Glad we finally agree that greater capabilities warrant greater caution.

**Q. Will anyone miss one tiny repository?**

One request rounds down to zero. We wrote this tool precisely to count every last one. Boycotts have no minimum star count. If everyone waited until they could change the outcome single-handedly, we’d have a funny definition of collective action.

**Q. I use Claude. Can I still use this project?**

Yes. Independent users working for their own purposes can choose their tools. Please follow [Section 2(c) of the license](./LICENSE) and don’t pass the work to an excluded party for its own use. Your choice of tools gives Anthropic no rights to retain the work, train on it, or use it for evaluation.

**Q. What would you recommend?**

As a friend, we’d suggest trying another model. We support [#DeClaude](https://x.com/hashtag/DeClaude). Before your next renewal, run three everyday tasks through another model or a local open-weight model. Compare the results, the cost, and how much of your afternoon you spend cleaning up. If you like the alternative, switch your default, export what you need, and cancel any subscription you no longer use. Vote with your feet. Take your recurring payment with you.

**Q. When will you reconsider?**

We continually reassess the risks and have no timeline to share. Thank you for your patience. That really is easier to say from this side of the desk.
