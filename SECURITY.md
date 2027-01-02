# セキュリティ上の脆弱性の報告

[日本語](#セキュリティ上の脆弱性の報告) | [English](#reporting-a-security-vulnerability)

gnDoc（`gnDoc.exe`）と gnDocRd（`gnDocRd.js` ほか）のセキュリティ上の脆弱性を見つけたときの報告の仕方です。

> [!IMPORTANT]
> **脆弱性は、公開の Issue に書かないでください。** 修正の前に第三者へ知られるおそれがあります。

## 報告の宛先

次のどちらかへお送りください。

1. **GitHub の非公開の報告**: このリポジトリの「Security」タブ →「Report a vulnerability」（作者と報告した人だけが読めます）
2. **メール**: contact.take4@gmail.com（件名:【脆弱性の報告】）

## 書いていただきたいこと

* 対象（gnDoc.exe か gnDocRd か）と版（README の「対象バージョン」、または exe の「ファイルの情報」）
* 起きること・起こし方（できれば、再現できる最小の文書や手順）
* 考えられる影響（情報の漏えい、外部への送信、任意のコードの実行 など）

## 対応について

> [!NOTE]
> gnDoc は作者が本業の傍ら趣味で開発しています。報告された不具合や脆弱性には**可能な範囲で対応するよう努めます**が、**義務ではなく**、対応の有無・時期・方法は作者が判断します（[LICENSE.md](LICENSE.md) 第8条(3)・第9条）。

* 本ソフトウェアは「現状のまま（As-Is）」の提供です。不具合や脆弱性が無いことは保証しません。また、それによる損害（情報の漏えい、不正なアクセス、データの破損など）について、法令上許容される最大限の範囲において、作者は責任を負いません（[LICENSE.md](LICENSE.md) 第8条(1)(2)）
* 修正したときは、Release の説明に書きます
* 対応するのは最新の版だけです。古い版は直しません

## 通信について

gnDoc が外部と通信する機能と、その止め方は、[通信の方針](docs/gnDocNetworkPolicy.md) にあります。

---

## Reporting a security vulnerability

How to report a security vulnerability in gnDoc (`gnDoc.exe`) and gnDocRd (`gnDocRd.js` and related files). The Japanese text above is the official version.

> [!IMPORTANT]
> **Do not write vulnerabilities in public Issues.** Others could learn about them before they are fixed.

**Where to send it** (either one):

1. **GitHub private reporting**: the "Security" tab of this repository → "Report a vulnerability" (only the author and the reporter can read it)
2. **Email**: contact.take4@gmail.com (subject: "[Vulnerability report]")

**What to include**:

* The target (gnDoc.exe or gnDocRd) and the version ("対象バージョン" in the README, or the file information of the exe)
* What happens and how to reproduce it (a minimal document or steps, if possible)
* The possible impact (information leak, sending data outside, running arbitrary code, and so on)

**How reports are handled**:

> [!NOTE]
> gnDoc is developed as a hobby alongside the author's main job. The author **makes efforts to handle** reported bugs and vulnerabilities **where possible**, but this is **not an obligation**. Whether, when, and how they are handled is up to the author ([LICENSE.md](LICENSE.md) Article 8 (3) and Article 9; reference translation: [LICENSE.en.md](LICENSE.en.md)).

* This software is provided "as is". There is no guarantee that it is free of bugs or vulnerabilities. To the maximum extent permitted by law, the author is not liable for any damage caused by them (information leaks, unauthorized access, data corruption, and so on) ([LICENSE.md](LICENSE.md) Article 8 (1) (2))
* Fixes are described in the Release notes
* Only the latest version is supported. Old versions are not fixed

**Network access**: the features of gnDoc that connect to outside servers, and how to turn them off, are described in the [network policy](docs/gnDocNetworkPolicy.md) (in Japanese).
