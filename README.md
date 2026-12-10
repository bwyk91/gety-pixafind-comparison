# Gety vs PixaFind: which free tier you can live with, what Pro really costs, and where the $169 lifetime licence changes the math

Gety Pro runs $8 a month, $6 a month billed yearly, or $169 once. PixaFind Pro runs $12 a month, $8 a month billed yearly, or $249 once for two PCs. Both build an index on your own machine and both search by meaning, so the choice comes down to what the free tier covers, whether you need text pulled out of screenshots and scans, and whether you're searching documents or photos.

> **Quick pick:** start on Gety Free to see whether a whole-drive index earns its keep, then move to Pro at $6/month billed yearly ($72 a year) when the monthly search cap gets in the way. If you'll still be using it in 28 months, the $169 one-time licence is the cheaper path. 👉 [See Gety's free plan and Pro pricing](https://gety.ai/pricing?via=li-wen)

## Every Gety plan, and what each one buys you

Gety sells a single paid tier, Pro, with three ways to pay for it. Free is not a trial and does not expire.

| Plan | Price | Billing | Devices and limits | Sign up |
| --- | --- | --- | --- | --- |
| Free | $0 | Free forever | Every feature, with a **monthly cap on file search and AI integration**; the size of that cap isn't published | [Start free](https://gety.ai/?via=li-wen) |
| Pro | $8/month | Monthly | Unlimited file search, unlimited AI integration, unlimited connectors (beta); up to 3 personal devices | [Get Pro monthly](https://gety.ai/pricing?via=li-wen) |
| Pro | $6/month ($72/year) | Yearly | Same as monthly | [Get Pro yearly](https://app.gety.ai/buy?plan=gety-pro-yearly&via=li-wen) |
| Pro | $169 | One-time | Same features and future updates as the subscription, same 3-device terms | [Get Pro lifetime](https://gety.ai/pricing?via=li-wen) |

Three details from those pages that change how you buy. The licence is tied to your account, not to an operating system, so one purchase covers Windows, macOS and Linux machines as long as you stay at three active devices; you can retire a device and add another whenever you like. The **7-day money-back guarantee applies to a first purchase only** — renewals, plan changes and anyone who has held an active licence before are excluded, which matters if you plan to start monthly and switch later. And if you do move from a subscription to the one-time licence, support offers a loyalty discount, but you have to email them before upgrading rather than after.

PixaFind's line-up, for the same comparison: free covers **1 folder and 2,000 files** with no account; Pro is $12/month or $8/month billed yearly ($96 a year) on up to 3 PCs; Team is $15 per seat per month, or $12 per seat per month billed yearly, minimum 3 seats; Lifetime is $249 once for one person on up to 2 PCs. Its reviewed pages don't state a refund window, so ask before paying.

## What each one does with a file

Gety indexes the whole drive in layers: file names become searchable right away, extracted text comes next in the background, and text inside images is recognised last. Each layer is usable the moment it finishes, so you aren't waiting on a full pass. Indexing slows down while you're working and speeds up when the machine is idle, and you can tell it to skip image recognition on battery.

Search itself runs keyword matching and semantic matching at the same time. Semantic search is on by default, and results that come from meaning rather than a literal match carry an "AI semantic match" tag so you can see why a file surfaced. There's an Exact Match toggle for treating the whole query as one phrase, double quotes for pinning part of a query together, and `@` filters for file type, folder, connector, time range and match type. Clicking a result opens a preview with the matching passage highlighted. The docs put typical results at under a second once the index is built; that's the vendor's figure, not a benchmark.

The connectors are the part PixaFind doesn't have an equivalent for: Gety can search Notion pages, Linear and browser bookmarks alongside local files, unlimited on Pro while the feature is in beta. AI integration is the other half. You connect a compatible AI tool, Gety feeds it relevant snippets, and Settings → AI Integrations → Data Sharing Control can be set to "Ask every time" so you approve each request. Indexing and search stay on your computer and files aren't uploaded to Gety's servers; if you connect a cloud AI, the snippets you approve go to that service, and a local model keeps everything on the machine.

PixaFind does one job with a narrower scope: you pick folders, it indexes them, and you describe what you want — "sunset at the beach", "the contract with the 90-day notice clause" — across 76+ formats including PDF, Office files, EPUB, source code, emails and images. Clicking a photo finds similar ones. Indexing runs at low priority, and the maker claims searches return in under 100 ms once the index exists.

|  | Gety | PixaFind |
| --- | --- | --- |
| Free tier | All features, monthly cap on search and AI, cap size unpublished | 1 folder, 2,000 files, no account |
| Paid entry price | $8/mo, $6/mo yearly, $169 once | $12/mo, $8/mo yearly, $249 once (2 PCs) |
| Platforms | Windows, macOS, Linux | Windows 10+, Apple Silicon Mac, Linux |
| Text inside screenshots and scans | Built-in OCR, runs offline | Not stated on its pages |
| Photos found by description | Listed as "Soon" on Pro | Yes, plus click-to-find-similar |
| Cloud sources | Notion, Linear, bookmarks (connectors, beta) | Folders you choose on your PC |
| How it matches | Keyword, semantic on by default, exact match, quoted phrases, `@` filters | Meaning-based across 76+ formats; vendor says it matches meaning, not only keywords |
| Hardware | Not stated on the pricing or docs pages | 4 GB RAM, about 2 GB disk; GPU optional on Windows |

## Which one reads text inside screenshots and scanned PDFs?

Gety does, today, and it's the clearest functional gap between the two. The OCR runs on your computer, works offline, doesn't charge per page, and handles web screenshots, chat screenshots, scanned contracts and photos taken at an angle, including documents that mix languages. The vendor's own caveat is worth repeating: handwriting and very blurry images come out worse than with cloud OCR, so for a high-stakes document it suggests running it through an online service as well.

PixaFind's pages don't state OCR at all. That doesn't prove it can't read a scan, but you shouldn't buy it for a scanned archive on the assumption that it does.

The reverse gap is photos. Describing a picture and finding it is a shipped PixaFind feature. Gety lists "advanced multimodal understanding (incl. image)" as **Soon** on Pro, so if your library is 40,000 phone photos and you search by what's in them, PixaFind is the one that answers that question now.

👉 [Index your scans and screenshots with Gety's free plan](https://gety.ai/?via=li-wen)

## The Listary question

If you arrived here from Listary, Gety is the content-search half of that setup. In the Listary 7 beta you type `gety` and a space to search file contents through Gety, which is a separate app. Listary itself searches names of files, folders and apps, and it doesn't search by meaning; the launcher bar, the Quick Switch behaviour in open and save dialogs, and app launching are Listary features, not Gety's.

The version state matters if you're buying Listary too: the stable build is 6.3.5.94, the 7 line is a Rust rewrite sitting at beta 7.1.0.47, Listary claims up to 4× the speed of older versions, and the 7.1 beta does not yet support Windows on ARM. Listary Pro is $19.95 once, covers up to 3 PCs, includes lifetime free updates, and is required for work use — the free version is personal use only.

PixaFind doesn't try to be that launcher. Its own comparison page lists Quick Switch, app launching and a single $19.95-style payment among the things Listary has that it doesn't. So the realistic stacks are Listary plus Gety for launcher-driven work with content search, or Listary plus PixaFind if photos are the thing you can't find.

## Three-year cost, both tools

| Plan | Year 1 | By year 3 |
| --- | --- | --- |
| Gety Pro, yearly | $72 | $216 |
| Gety Pro, monthly | $96 | $288 |
| Gety Pro, lifetime | $169 | $169 |
| PixaFind Pro, yearly | $96 | $288 |
| PixaFind Pro, monthly | $144 | $432 |
| PixaFind Lifetime | $249 | $249 |

The one-time licences break even at about **28 months for Gety** ($169 against $72 a year) and about **31 months for PixaFind** ($249 against $96 a year). Below that horizon, subscribe; above it, the licence is cheaper and immune to price changes. Note the device difference on the lifetime deals: Gety's covers 3 personal devices, PixaFind's covers 2 PCs for one person.

👉 [Switch to the one-time $169 licence on Gety's pricing page](https://gety.ai/pricing?via=li-wen)

## What PixaFind's own pages admit about running it

Four things you'd only find by reading past the feature list.

Memory: PixaFind's own comparison page puts its engine at **725 MB idle and about 1.3 GB with the window open**, against 63 MB for Windows Search in the same test. That's the vendor publishing a number that doesn't flatter it, which makes it credible.

First launch: the app downloads its AI models from Hugging Face, roughly **2 GB**, so you need internet once before anything is searchable. Install order is download, wait, then pick folders.

Analytics: PostHog usage counts, masked session recordings and Sentry crash reports are **on by default**, switchable off under Settings → Data and Privacy, and the policy says they contain no search text or file contents. The Mac build is **not notarized by Apple**, so installation needs a one-time manual step and hasn't passed Apple's automated malware check. And the app is closed source, so none of the privacy claims can be checked in code — the current version is 0.7.40, released 21 November 2026, still a 0.x.

Gety's equivalent weak spot is transparency about the free cap. "Monthly limit" without a number means you can't predict when you'll hit it; PixaFind's limit is countable, which is more annoying up front and easier to plan around.

## Who should skip both

If you search by file name, Everything is free and finds files across whole NTFS drives as you type. If you only occasionally describe a document and you're on a Copilot+ PC, Windows Search already does semantic search in File Explorer and the taskbar box, optimised for six languages and specific file formats. If you know the exact words and nothing else, Agent Ransack is free for home and work use.

Both tools earn their price when the thing you remember is the content, not the name — and when that content lives across folders you'd never think to open one by one.

## The rule I'd use

- **Whole drive, mixed documents, screenshots and scans, maybe Notion later:** Gety Pro at $6/month billed yearly. Move to $169 if you're still using it in two and a half years.
- **Photo library you search by description:** PixaFind, starting on the free tier with your most important folder to see whether 2,000 files is even enough.
- **Already running Listary:** add Gety for content search and keep Listary for launching. You're buying a $6/month add-on, not a replacement.
- **Under 2,000 files in one folder and no budget:** PixaFind free is genuinely usable. The moment your files span three folders, Gety free covers more ground.

Two things to check before you pay. First, the numbers above are the ones on the vendors' pages at the time of writing — $8/$6/$169 for Gety and $12/$8/$249 for PixaFind — so confirm them at checkout, especially the yearly rate you'll actually be renewing at. Second, count your files and folders rather than guessing: a free tier that only sees one folder is a different product from one that indexes the drive but caps your monthly searches.

👉 [Check the current Gety plans and start on the free tier](https://gety.ai/?via=li-wen)
