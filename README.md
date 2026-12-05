# 股市研究室 iOS 外壳

这是一个原生 iOS WKWebView 外壳，打开现有的线上股市研究室：

https://harness.dianzistrom.com/

项目不保存券商凭据。登录、行情、持仓和交易研究接口仍由原站点提供。

## GitHub 构建

在 GitHub Actions 中运行 Build unsigned iOS IPA。工作流使用 GitHub 的 macOS-14 runner 和 Xcode，生成 StockResearchLab.ipa artifact。该 IPA 未签名，下载后用你的证书、描述文件或重签名工具处理。

构建工程基于公开的 CaseyCZ/iOS-IPA-Builder 方案，项目内已包含等价工作流。
