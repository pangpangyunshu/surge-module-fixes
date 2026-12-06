# Surge 模块修复

用于修复 blockAds 从 Loon 转换到 Surge 时的开关、JSON 正文改写及 PROXY 策略提示。

## 广告模块：直接添加到 Surge

在 Surge 的模块列表中停用原 blockAds 转换模块，再使用下面的原始文件地址添加模块：

```text
https://raw.githubusercontent.com/pangpangyunshu/surge-module-fixes/main/blockAds-Surge.sgmodule
```

[查看广告模块](blockAds-Surge.sgmodule) · [原始模块地址](https://raw.githubusercontent.com/pangpangyunshu/surge-module-fixes/main/blockAds-Surge.sgmodule)

这个文件已经是 Surge 原生格式，直接由 Surge 加载。需要 Surge iOS 5.14.0 或更新版本，且相关 HTTPS 主机名的 MITM 配置已生效。

模块中的一条规则引用 PROXY。请在自己的主配置 [Proxy Group] 中定义该名称，并让它指向实际存在的代理组。例如，已有“兜底后备策略”时使用：

```ini
[Proxy Group]
PROXY = select, 兜底后备策略
```

PROXY 会跟随该组的选择；上游选择 DIRECT 时也会直连。

## Prevent_DNS_Leaks：保留来源，补齐转换策略

用下面这条地址替换原 DNS 模块的转换地址，保存并更新资源：

```text
http://script.hub/file/_start_/https://kelee.one/Tool/Loon/Lpx/Prevent_DNS_Leaks.lpx/_end_/Prevent_DNS_Leaks.sgmodule?type=loon-plugin&target=surge-module&del=true&jqEnabled=true&policy=PROXY
```

相比原转换地址，仅添加 &policy=PROXY。它仍需要启用 Script Hub，并要求主配置中存在 PROXY 策略。

[Prevent_DNS_Leaks 链接文本](Prevent_DNS_Leaks-link.txt) 只用于复制地址；这个 txt 文件本身不是可导入的 Surge 模块。

本仓库没有完整 DNS 模块的原生副本。其来源仍由原作者维护，本次只修复转换策略映射。

## 修改与校验

- 广告模块基于 fmz200/wool_scripts 提供的 Surge/module/blockAds.module。
- 补全 15 个参数默认值，统一占位符，区分重复脚本名，修复一条正文改写引号。
- 保留 Loon 源中的 DOMAIN,bsbsb.top,PROXY 辅助分流规则。
- 默认参数代入并组成完整验证配置后，通过 Surge 官方解析器，valid=true。
- 语法校验不下载远程脚本，不等于验证每个 App 的实际去广告效果。
- 规则是人工修复的副本，不会自动合并作者后续修改；其引用的脚本仍从原地址加载。
- DNS 模块地址未在 iPhone 上实测更新，来源在本机直接访问返回 403。

资源准备就绪、网站走代理、DNS 加密是不同状态。修复策略映射不会自动启用加密 DNS。

## 来源

- [fmz200 原始 Surge 模块](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Surge/module/blockAds.module)
- [fmz200 原始 Loon 插件](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Loon/plugin/blockAds.plugin)
- [Script Hub 转换器](https://github.com/Script-Hub-Org/Script-Hub/blob/main/Rewrite-Parser.js)
- [Surge 模块说明](https://manual.nssurge.com/profile/module.html)
- [Surge 正文改写说明](https://manual.nssurge.com/http/body-rewrite.html)
- [Surge 配置校验范围](https://manual.nssurge.com/tools/profile-validation.html)

本仓库只包含公开模块与使用说明。个人主配置、WireGuard 私钥、订阅凭据、控制密码及证书未上传。
