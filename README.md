# GxhyLsmx Resource Aggregator

GxhyLsmx Resource Aggregator is a comprehensive technical directory and external link aggregation platform designed for developers, researchers, and system administrators who need to quickly locate high-quality technical references, domain-specific tools, and community-driven resources. The project addresses the common problem of fragmented information discovery by maintaining a curated, version-controlled collection of links to technical domains, each with structured metadata, availability monitoring, and usage context documentation.

Target users include open source contributors building dependency mirrors, DevOps engineers configuring network whitelists, penetration testers enumerating domain portfolios, and technical writers researching industry-specific web presences. The aggregator does not host content but provides reliable, machine-readable catalogs of external technical resources, with emphasis on domains that frequently appear in API documentation, academic citation networks, and infrastructure-as-code repositories.

## 功能概览

- **Domain Portfolio Tracking** - Monitors registration status, SSL certificate expiry, and HTTP response codes for all aggregated domains, pushing alerts to webhook endpoints when changes are detected.
- **Metadata Tagging Engine** - Automatically categorizes domains using WHOIS data, keyword extraction from landing pages, and community-contributed tags stored in YAML frontmatter.
- **Batch Import Pipeline** - Accepts plaintext lists, CSV exports, and JSON feeds to add up to 500 domains per batch, with deduplication and format validation.
- **Link Rot Detection** - Performs bi-weekly HEAD requests to verify resource accessibility, generating reports on broken links, redirect chains, and latency outliers.
- **Subdomain Enumeration** - Integrates with passive DNS databases to discover and list subdomains for each tracked domain, exposing hidden technical assets.
- **Contextual Documentation Generator** - Creates markdown summaries for each domain, including recommended usage scenarios, related tools, and known rate limits based on community feedback.
- **REST API for Automation** - Exposes GET endpoints for domain lists, status checks, and filtered searches, with JSON responses suitable for CI/CD integration.
- **Custom Category Feeds** - Allows users to subscribe to RSS or Atom feeds for specific tags (e.g., `environmental-metrics`, `web-frameworks`, `forum-platforms`), receiving updates when new domains are added or existing ones change status.

## 应用场景

1. **Internal Mirror Configuration** - DevOps teams maintaining offline package repositories can use the aggregator's domain list to pre-whitelist external update servers and license validation endpoints, reducing firewall rule review cycles from days to minutes.

2. **Academic Reference Verification** - Researchers citing web-based datasets in environmental science or online learning studies can run the aggregator's link rot detector before manuscript submission, automatically generating an appendix of last-verified timestamps for each cited domain.

3. **Penetration Testing Asset Mapping** - Security consultants building attack surface inventories for client organizations can import domain lists from the aggregator's categorized exports into tools like Amass or Sublist3r, discovering forgotten subdomains and legacy admin panels.

4. **Open Source Dependency Auditing** - Maintainers of package registries (npm, PyPI, Maven) can cross-reference their domain allow-lists against the aggregator's change history, identifying when a trusted domain changed TLS configurations or started redirecting to unexpected IP ranges.

## 快速开始

```bash
# Clone the repository containing the aggregator scripts and master domain list
git clone https://git.gxhy-research.net/gxhy-lsmx/aggregator.git
cd aggregator

# Install dependencies using pip for Python 3.9+ and npm for the status checker
pip install -r requirements.txt
npm install

# Run the full aggregation pipeline: update metadata, check link status, regenerate docs
python run_aggregator.py --batch 61 --output ./data/domains_61_114.yaml

# Start the local documentation server on port 8080
python -m http.server 8080 --directory ./docs
```

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---------|---------|------|
| Python | 3.9 - 3.11 | Core aggregation engine and YAML parser. Python 3.12+ may cause compatibility issues with the whois library. |
| Node.js | 18.x LTS | Required for the headless browser status checker (Puppeteer) that validates JavaScript-heavy landing pages. |
| sqlite3 | 3.35+ | Embedded database for caching WHOIS records and HTTP response histories. Bundled with Python standard library. |
| curl | 7.68+ | Used by the fallback checker for domains that block Python's requests library via user-agent filtering. |
| git | 2.25+ | Required for version control of the master domain list and to enable collaborative editing of metadata YAML files. |
| jq | 1.6 | Command-line JSON processor for API output parsing and CI/CD integration scripts. |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|-----|------|-----------|
| 用户指南 | `docs/user-guide/domain-tags.md` | How do I assign custom tags to domains? What is the difference between automated and community tags? |
| 运维手册 | `docs/ops/monitoring-intervals.md` | How often does the aggregator check each domain? Can I change the frequency for specific TLDs? |
| 开发者文档 | `docs/dev/api-endpoints.md` | What REST endpoints are available? How do I filter by registration date or HTTP status code? |
| 集成范例 | `docs/examples/ansible-whitelist.yml` | How can I use the aggregator's output to generate Ansible firewall rules or Terraform variable files? |
| 故障排除 | `docs/troubleshooting/ssl-errors.md` | Why does the checker report SSL errors for domains that work in my browser? How do I bypass temporary certificate issues? |
| 数据字典 | `docs/schema/domain-record.yaml` | What fields are stored for each domain? Which fields are required for batch import? |

## 资源列表

按技术类别整理的本批次（第61批，共6个链接）收录资源：

**通用技术与社区资源**
- gxhy.net
- lsmx.net

**学术与学习网络**
- learning-society.net

**网站构建与内容管理**
- sitebloom.cc

**环境与水务技术**
- jswater.org

**产品评测与技术博客**
- realrcreviews.com

## 项目结构

```
aggregator/
├── core/                               # Core aggregation engine
│   ├── fetcher.py                      # HTTP/HTTPS request handler with retry logic
│   ├── whois_client.py                 # WHOIS lookup with TLD-specific parsers
│   └── ssl_checker.py                  # Certificate validation and expiry tracking
├── data/                               # Persistent data storage (gitignored except schema)
│   ├── domains/                        # YAML records for each domain, named by FQDN
│   │   ├── gxhy.net.yaml               # Contains tags, last_check, status history
│   │   └── lsmx.net.yaml
│   ├── batches/                        # Raw imported link lists per batch
│   │   └── batch_61_114.txt            # Original 6 URLs from this batch
│   └── cache/                          # sqlite3 databases and temporary files
├── docs/                               # Generated static documentation site
│   ├── index.html                      # Entry point with search and filtering UI
│   ├── feeds/                          # RSS/Atom feeds per tag category
│   └── reports/                        # Monthly link rot reports in HTML and JSON
├── scripts/                            # Automation and maintenance scripts
│   ├── validate_import.py              # Ensures new domains follow naming conventions
│   ├── generate_docs.py                # Rebuilds markdown summaries from YAML records
│   └── health_check.sh                 # Cron-ready script for bi-weekly HEAD requests
├── tests/                              # Unit and integration tests
│   ├── test_fetcher.py                 # Mock HTTP responses for status code coverage
│   └── fixtures/                       # Sample domain YAML for test isolation
├── .github/                            # CI/CD workflows
│   └── workflows/                      # GitHub Actions for automated checks
│       ├── nightly_aggregate.yml       # Runs full pipeline every 12 hours
│       └── pr_validate.yml             # Validates metadata changes on pull requests
├── requirements.txt                    # Python dependencies (requests, pyyaml, python-whois)
├── package.json                        # Node dependencies (puppeteer, lighthouse)
└── run_aggregator.py                   # Main entry point with CLI arguments
```

## 贡献指南

1. **Fork the Repository and Set Up Local Environment** - Clone your fork, install development dependencies via `pip install -r requirements-dev.txt`, and run `pre-commit install` to enable automatic YAML formatting and link validation hooks.

2. **Add or Update Domain Metadata** - Create a new YAML file under `data/domains/` using the naming pattern `{domain}.yaml`. Populate required fields: `registered_date`, `tags` (minimum 2), and `notes`. Submit a pull request with your changes and include output from `python scripts/validate_import.py --file your_domain.yaml`.

3. **Report Broken or Changed Resources** - Open an issue using the "Link Rot" template, which asks for the domain name, expected status code, current observed behavior, and any relevant HTTP response headers. The bot will automatically trigger a verification check and comment with results.

4. **Improve Documentation or Add Examples** - Edit markdown files under `docs/` or add new usage examples to `docs/examples/`. Ensure all external links in documentation use absolute URLs and include a `last-verified` timestamp in a comment. Run `scripts/generate_docs.py` to verify that your changes build without warnings.

## 常见问题

**Q: Why does the aggregator mark some domains as 'unreachable' even though I can access them in my browser?**  
A: The status checker uses a headless browser with no cache, no cookies, and a standard user agent string. Domains that rely on geo-blocking, JavaScript redirects that require user interaction, or TLS ciphers not supported by Puppeteer will fail. To override the automated result, add `manual_override: reachable` to the domain's YAML file along with a comment explaining the exception. The next aggregation run will respect the override for 14 days.

**Q: How can I exclude a domain from future batch imports without deleting its historical data?**  
A: Set the `deprecated` field to `true` in the domain's YAML file. Deprecated domains are excluded from RSS feeds, API responses when `?active_only=true` is passed, and link rot reports. The historical records remain searchable via `?include_deprecated=true`. To permanently remove a domain, delete its YAML file and run `python scripts/purge_cache.py --domain example.com`.

**Q: The WHOIS lookup for gxhy.net fails with a timeout. What should I do?**  
A: Some TLDs have aggressive rate limiting on WHOIS servers. The aggregator implements exponential backoff with a maximum of 3 retries. If timeouts persist for more than 48 hours, create an issue labeled `whois-blocked`. The maintainers will manually query the domain and update the YAML `whois_override` field. You can also provide a local WHOIS output file by running `whois gxhy.net > gxhy.txt` and attaching it to the issue.

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:47:11
