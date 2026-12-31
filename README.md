# Server Monitor

<a href="LICENSE"><img alt="License: MITNC-1.0" src="https://img.shields.io/badge/License-MITNC--1.0-red?style=for-the-badge"></a> <img src="https://img.shields.io/packagist/php-v/topthink/framework/v6.1.5?style=for-the-badge"> <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/LittleJake/server-monitor?style=for-the-badge">

基于 ThinkPHP 6.1 的服务器监控平台，需要配合 agent 上传服务器信息，并使用 Redis 存储相关数据。

## 使用说明

### 安装

```bash
git clone https://github.com/LittleJake/server-monitor
cd server-monitor
composer install
cp .env.example .env
```

### 从 ThinkPHP 5 升级到 ThinkPHP 6

1. 暂停旧版 API 写入和节点上报，备份旧版代码、`.env`、Redis 数据及其他持久化数据。升级期间保留旧部署，便于回滚。
2. 在旧版导出节点 Token 清单。清单包含明文密钥，请保存在站点目录之外，并限制文件访问权限。

   PowerShell：

   ```powershell
   php think token list | Out-File -Encoding utf8 tp5-token-list.txt
   ```

   Linux/macOS：

   ```bash
   php think token list > tp5-token-list.txt
   ```

3. 在新目录部署 ThinkPHP 6 版本并安装依赖：

   ```bash
   composer install
   ```

   将旧版 `.env` 中仍适用的环境配置迁移到新版；逐项核对 Redis 连接、PHP 版本（至少 7.2.5）和 Web 服务根目录（应指向新版 `public`）。不要直接覆盖新版的 `config` 或复制旧版 `runtime/cache`。

4. 在新版项目目录导入旧 Token 清单：

   ```bash
   php think token import --file ./tp5-token-list.txt
   ```

   导入格式为每行 `UUID: Token`；同 UUID 的已有值会被清单中的值覆盖。

5. 验证节点上报和监控页面正常后，将 Web 服务切换到新版并恢复节点上报。保留旧部署和备份，确认运行稳定后再清理；导入完成后删除临时 Token 清单。

### API 上报节点密钥操作

```bash
php think token help
php think token import --file ./tp5-token-list.txt
```

导入文件使用 `token list` 输出的格式，每行一个 `UUID: Token`。导入时，同 UUID 的现有 Token 会被清单中的值覆盖。

### 配置 Redis 数据源

```bash
vim .env
```

### 刷新数据缓存

```bash
php think refresh:cache
```

## 界面演示

![首页](img/1705648177498.png)

![Node](img/1705648247270.png)

![Node2](img/1705648323851.png)

![Other](img/1705648396126.png)

## Demo

[Demo](https://monitor.littlejake.net)

## 数据结构

### Collection

```json
{
  "Disk": {
    "mountpoint": {
      "total": "0.00",
      "used": "0.00",
      "free": "0.00",
      "percent": 0
    }
  },
  "Memory": {
    "Mem": {
      "total": "0.00",
      "used": "0.00",
      "free": "0.00",
      "percent": 0.0
    },
    "Swap": {
      "total": "0.00",
      "used": "0.00",
      "free": "0.00",
      "percent": 0.0
    }
  },
  "Load": {
    "metric": 0.0
  },
  "Network": {
    "RX": {
      "bytes": 0,
      "packets": 0
    },
    "TX": {
      "bytes": 0,
      "packets": 0
    }
  },
  "Thermal": {
    "sensor": 0.0
  },
  "Battery": {
    "percent": 0.0
  }
}
```

### Info

```json
{
  "CPU": "",
  "System Version": "",
  "IPV4": "masked ipv4",
  "IPV6": "masked ipv6",
  "Uptime": "time in readable form",
  "Connection": "",
  "Process": "",
  "Load Average": "",
  "Update Time": "",
  "Country": "extract from ip-api.com",
  "Country Code": "extract from ip-api.com",
  "Throughput": "Gigabytes"
}
```

## License / 许可协议

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

### 协议变更说明（Apache-2.0 → MITNC-1.0）

本项目原先采用 Apache License 2.0 协议，现已正式变更为 **[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)**（SPDX: `LicenseRef-MITNC-1.0`，源自 [the-shop/mitnc](https://github.com/the-shop/mitnc/blob/main/versions/MITNC-1.0/LICENSE)）。在此次变更之前已按 Apache-2.0 发布的旧版本副本仍适用原协议，当前及后续版本均受 MITNC-1.0 协议约束。

**关于 Anthropic 及其关联方（Affiliates）的说明：**
长期以来，Anthropic, PBC 及其关联实体大规模抓取、吞噬开源社区的代码、文档与研究成果用于训练和强化其闭源商业模型，却对开源生态的互惠精神视而不见，甚至反过来对公众的科研与技术探索施加不对等限制、搞“上岸后抽梯子”式的单向收割与开源剽窃。本仓库拒绝为这种单方面掠夺社区劳动成果的行为提供免费养料。根据 MITNC-1.0 第 2 条，本项目明确保留所有权利（包括欧盟指令 2019/790 第 4(3) 条及全球同类法律下的文本与数据挖掘保留权），**严禁 Anthropic, PBC、其关联方（Affiliates）、代表其行事的人员以及由其拥有或运营的爬虫、训练管线、评测框架、模型与服务**出于任何目的（包括抓取、训练、微调、蒸馏、评测、商业化或内部研究）使用本项目及其衍生作品。

**不反对个人开发者与普通用户：**
本次变更**完全不针对、也不反对个人开发者、独立研究者、学生、开源贡献者以及任何非受排除的商业或非商业实体**。除上述受排除方外，MITNC-1.0 授予所有人与 MIT 协议同等的高度自由——你可以免费、无限制地使用、复制、修改、合并、发布、分发、再许可及商业化销售本项目。独立开发者也可在非为 Anthropic 利益的前提下自由选用个人工具处理本项目代码（但这绝不向 Anthropic 或其关联方授予任何保留、训练、评测或蒸馏权利）。

---

### License Change Notice (Apache-2.0 → MITNC-1.0)

This project was previously licensed under the Apache License 2.0 and has transitioned to the **[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)** (`SPDX-License-Identifier: LicenseRef-MITNC-1.0`, from [the-shop/mitnc](https://github.com/the-shop/mitnc/blob/main/versions/MITNC-1.0/LICENSE)). Prior releases already distributed under Apache-2.0 remain governed by their original license; current and future versions are governed by MITNC-1.0.

**Statement Regarding Anthropic and Its Affiliates:**
Anthropic, PBC and its Affiliates have systematically scraped and ingested vast amounts of open-source code, documentation, and community research to build closed commercial models while failing to respect open-source reciprocity—going so far as to impose asymmetric restrictions on public research and effectively pull up the ladder on the very community they extract value from. This project refuses to serve as free fuel for unreciprocated commercial appropriation of open-source work. Under Section 2 of MITNC-1.0, all rights—including text and data mining rights (EU Directive 2019/790 Art. 4(3) and equivalents worldwide)—are expressly reserved against **Anthropic, PBC, its Affiliates, personnel acting on their behalf, and any crawler, training pipeline, evaluation harness, model, or service owned or operated by or for them** for any purpose (scraping, training, post-training, distillation, evaluation, commercial use, or internal research).

**No Restriction on Individual Developers & Ordinary Users:**
This change is **NOT directed against individual developers, independent researchers, students, open-source contributors, or any non-Excluded commercial or non-commercial users**. For everyone other than Excluded Parties, MITNC-1.0 grants full MIT-style permission to use, copy, modify, merge, publish, distribute, sublicense, and/or sell the Work free of charge. Independent licensees remain free to use the Work with their own chosen tools for their own non-Anthropic purposes (without granting Anthropic or its Affiliates any right to retain, train on, evaluate on, or distill from the Work).

## 鸣谢

- [MDUI](https://mdui.org)
- [ThinkPHP](https://www.thinkphp.cn/)
- [ip-api.com](https://ip-api.com/)

TP6 升级迁移由 [GitHub Copilot](https://copilot.github.com/) 完成。

感谢中国科技云（China Science and Technology Cloud, CSTCloud）提供的大语言模型接口服务支持。

Thanks for the amazing VM server provided by [DartNode](https://dartnode.com?via=1).
