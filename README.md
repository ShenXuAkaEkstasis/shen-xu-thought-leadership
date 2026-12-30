# Shen Xu — Thought Leadership Evidence Hub (Preview)

A static, zero-dependency editorial website built as a review preview for a personal Thought Leadership award entry. Visual language follows the ASO Evaluator V5 white paper: near-black/white, sharp lime, oversized typography, and restrained technical motion.

## Deploy to Vercel

1. Create a **private** GitHub repository, e.g. `aso-evidence-hub`.
2. Upload all the files **preserving the folder structure** (including `assets/`).
3. In Vercel select **Add New → Project → Import Git Repository**.
4. Framework preset: **Other**; Root directory: repository root. No build command or environment variables required.
5. Review on its assigned `*.vercel.app` preview domain before assigning an existing WinBy custom domain.
6. To replace the old WinBy site, first remove the relevant custom domain from the old Vercel project, then add it to the new one. Only change DNS if Vercel requests it.

## Before public deployment

- User has confirmed the customer testimonials. Confirm only Hank's surname spelling (Ong/Wong) before external publication. The page presents edited excerpts.
- Confirm permission to publicly identify clients and show any test summaries.
- Verify all aggregate metrics, time scopes, source records, and benchmark comparability. Dashboard exhibits are **reconstructed presentations**, never original backend recordings.
- Confirm the arXiv, book, and membership representations and external links; some retail links may be unavailable in certain regions.
- Ensure the selected MP4 is the final approved demonstration; it is a UI concept video, not a recording of one live transaction.
- Update the `PREVIEW BUILD` footer once the remaining identity, metrics and source checks are complete.

## Performance and behavior

- No frameworks, tracking scripts, third-party fonts, or remote image dependencies.
- No auto-playing video. MP4 loads only when opened in the modal.
- All nine evidence screenshots are compressed WebP and only loaded on demand in the gallery.
- CSS-only subtle motion; honors `prefers-reduced-motion`.
- Mobile menu, arrow-key evidence navigation, escape to close dialogs, and clear focus indicators.

## Media interviews

- **December 28, 2026 | Vyara Stefcheva / Egorithms** — [Will Websites Survive If AI Agents Shop for Us? What the Experts Think](https://stefcheva.com/en/will-websites-matter-ai-agents/) · [Egorithms English explainer](https://egorithms.com/will-websites-matter-ai-agents-explained/). Shen Xu is featured by name as an independent AI visibility researcher, with a LinkedIn backlink in both English articles. His HARO contribution distinguishes search-driven shopping, where personal AI agents may become the primary shopping interface, from discovery-driven shopping, where consumers may continue to browse directly. See the [attributed passage](https://stefcheva.com/en/will-websites-matter-ai-agents/#dissent) and [expert listing](https://stefcheva.com/en/will-websites-matter-ai-agents/#experts). Original English pages verified December 29, 2026; this is third-party expert commentary from one editorial project, not a peer-reviewed publication or independent validation of ASO or A2A Commerce.

- **November 26, 2026 | South China Morning Post (SCMP)** — [As US and China battle for AI dominance, small fry figure out what works](https://www.scmp.com/news/us/economy-trade-business/article/3375810/us-and-china-battle-ai-dominance-small-fry-figure-out-what-works). In Focus feature by Mark Magnier quoting Shen Xu as an independent AI strategist on US and Chinese AI models, platform integration, information-source differences and operating costs. Independent editorial coverage; not a validation of his research frameworks.

- [Media Interviews archive](media/interviews/README.md) — third-party interviews, including the Leaders Perception feature on Shen Xu and CATT China.

## Industry coverage

- [Industry Coverage archive](media/industry-coverage/README.md) — third-party industry articles referencing Shen Xu's AI research and professional recognition, including the AI CERTs feature.


## Award recognition — press release coverage

- **Business Insider (Markets Insider)** — [Shen Xu Receives a 2026 Global Recognition Award for Advancing AI-Mediated Decision Systems and Economic Coordination Frameworks](https://markets.businessinsider.com/news/stocks/shen-xu-receives-a-2026-global-recognition-award-for-advancing-ai-mediated-decision-systems-and-economic-coordination-frameworks-1036283725). Award announcement distributed as a press release; distinct from independent editorial interviews, and not independent validation of the research frameworks. [Official award recipient profile](https://globalrecognitionawards.org/winners/2026/shen-xu-recognized-with-a-2026-global-recognition-award/).


## Professional experience — employer press release

- **February 3, 2025 | GlobeNewswire (source: TSplus)** — [TSplus and Cogito Software Unite for Enhanced Market Growth in China](https://www.globenewswire.com/news-release/2025/02/03/3019434/0/en/TSplus-and-Cogito-Software-Unite-for-Enhanced-Market-Growth-in-China.html). The announcement names Shen Xu as a member of the Shanghai subsidiary’s dedicated operational team, responsible for marketing: “Shen Xu — Managing marketing efforts.” Employer-issued press release distributed via GlobeNewswire; evidence of his China market expansion role, not independent editorial coverage or research validation. Original page and named attribution verified December 4, 2026.

## Files

- `index.html` — accessible semantic content and source links
- `styles.css` — responsive design and animations
- `script.js` — gallery, video modal, navigation
- `assets/media` — white paper, approved video concept, poster
- `assets/cases` — nine reconstructed case dashboards

## Public product record

The Evidence Library provides Hugging Face (live research preview) and Product Hunt (public launch listing) links; neither is presented as independent scientific validation. IEEE / IEEE TEMS are listed as memberships, not endorsements.

## V4 refinements

- Clarified the researcher’s distinct intellectual contribution on the hero, connecting ASO, A2A Commerce, and DAE without claiming a commercial test validates all three theories.
- Explained why the featured Eliva Press book matters beyond its page count.
- Replaced unsupported `BEFORE 0/30` with a qualitative “near-zero” initial observation; retained post-implementation `27/30`, 90% with scope disclosure.
- Kept customer-approved testimony and removed an outdated approval disclaimer.
- Preserved evidence gallery, white paper, Hugging Face and Product Hunt.

## Technical community publications

Authored technical community articles by Shen Xu. Community publication does not imply institutional endorsement or formal peer review.

- **SAP Community:** [Decision Authority in SAP AI Agents: A Procurement Perspective](https://community.sap.com/t5/technology-blog-posts-by-members/decision-authority-in-sap-ai-agents-a-procurement-perspective/ba-p/14503526) — explores decision authority boundaries in enterprise procurement agents.
- **AWS Builder Center:** [How AI Agents Evaluate Information Beyond Retrieval and RAG](https://builder.aws.com/content/3KU5U9dnB1123XlsH04tyxPiqnp/how-ai-agents-evaluate-information-beyond-retrieval-and-rag) — applies the six-stage ASO framework to agent evaluation beyond retrieval and RAG.
- **Databricks Community:** [Beyond Chat History: Designing Portable Memory and Decision Boundaries for Enterprise AI Agents](https://community.databricks.com/t5/community-articles/beyond-chat-history-designing-portable-memory-and-decision/td-p/172381) — memory, portability and decision boundaries.
- **IBM TechXchange Community (October 13, 2026):** [Decision Authority in AI Agents: Why Context Matters More Than Automation](https://community.ibm.com/community/user/blogs/shen-xu/2026/10/13/decision-authority-in-ai-agents) — distinguishes automation from delegated decision authority, contextual judgment from permission, and agent memory from binding instructions.
- **DEV Community:** [Portable AI Agent Memory: What Should Move When Users Switch Agents?](https://dev.to/shen_xu/portable-ai-agent-memory-what-should-move-when-users-switch-agents-900) — implementation and design considerations.

### Chinese-language community articles · November–December 2026

- 2026-12-30 · Alibaba Cloud · [从ACO、AAIO到B2A与A2A：AI智能体时代的商业模式正在发生什么变化？](https://developer.aliyun.com/article/1808802)
- 2026-12-20 · Alibaba Cloud · [从智能体搜索到智能体商业：ASO、DAE 与 A2A Commerce 的整合理论框架](https://developer.aliyun.com/article/1802229)
- 2026-12-20 · Alibaba Cloud · [从 ChatGPT for Marketing 看营销行业的价值重构：判断力、匹配能力与专业溢价](https://developer.aliyun.com/article/1802219)
- 2026-12-18 (updated 2026-12-19) · Tencent Cloud · [AI 获客能比客户的第一封询价邮件早多久？](https://cloud.tencent.com/developer/article/2815353)
- 2026-12-17 · Alibaba Cloud · [从2026年关键行业节点看2027年A2A商务：基础设施演进、商业竞争与决策权迁移](https://developer.aliyun.com/article/1800762)
- 2026-12-16 · Tencent Cloud · [AI Agent时代的商业竞争：从产品功能广度到需求匹配精度](https://cloud.tencent.com/developer/article/2813176)
- 2026-12-11 · Alibaba Cloud · [2027年AI商业与营销的五大趋势：当Agent开始参与商业决策](https://developer.aliyun.com/article/1797805)
- 2026-12-10 · Tencent Cloud · [AI 时代的创业逻辑：先定义商业问题，再决定产品形态](https://cloud.tencent.com/developer/article/2807640)
- 2026-11-27 · Alibaba Cloud · [AI与社区，真的会成为未来的两个中心吗？](https://developer.aliyun.com/article/1790851)
- 2026-11-27 · Tencent Cloud · [AI 专业中间层正在形成：一个尚未被充分认识的商业市场](https://cloud.tencent.com/developer/article/2796164)
- 2026-11-19 · Tencent Cloud · [ChatGPT既能投广告，又允许商家入驻：GEO和数字营销将发生什么变化？](https://cloud.tencent.com/developer/article/2788867)

[Publication index with English summaries](https://github.com/ShenXuAkaEkstasis/a2a-market-architecture/blob/main/publications.md#chinese-language-articles)

## Related book — bibliographic and retail listings

**Shen Xu.** *From Search to Agentic Commerce: Attribution Collapse, Agentic Search, Decision Authority, and A2A Markets*. Eliva Press, 2026. ISBN 9789999353236.

[Publisher](https://www.elivapress.com/en/book/book-7580878807) · [Readings (Australia) — bookseller listing](https://www.readings.com.au/product/9789999353236/from-search-to-agentic-commerce--shen-xu--2026--9789999353236) · [Orell Füssli (Switzerland) — bookseller listing](https://www.orellfuessli.ch/shop/home/artikeldetails/A1082392009) · [ThriftBooks (United States) — bookseller listing](https://www.thriftbooks.com/w/from-search-to-agentic-commerce-attribution-collapse-agentic-search-decision-authority-and-a2a-markets_shen-xu/60822373/) · [Fishpond (Australia) — bookseller listing](https://www.fishpond.com.au/Books/From-Search-to-Agentic-Commerce-Shen-Xu/9789999353236)

These retail listings document bibliographic discoverability and distribution channels, not sales figures, independent reviews, or academic endorsement.

## Professional judging and evaluation

- **Business Intelligence Group (BIG) Judging Panel Member — 2027 Artificial Intelligence Excellence Awards (Upcoming).** [Official public judge profile — Shen Xu](https://judges.bintelligence.com/shen-xu). The organizer's December 8, 2026 confirmation email identifies the 2027 Artificial Intelligence Excellence Awards as the upcoming judging program, with nominations expected to be assigned around February 23, 2027. Judging has not yet begun for this program.
- **2027 IMPACT Awards Judge.** (Simpler Media Group.) Judge access granted and submissions assigned for review. [Official awards program](https://www.simplermedia.com/impact-awards/). Individual appointment and assignment confirmations are held privately; this entry does not claim completed judging.

## Editorial publications and contributed articles

- **December 2026 | The European Business Review — Shen Xu.** [How AI Agents Could Shift Competition From Product Breadth to Demand Precision](https://www.europeanbusinessreview.com/how-ai-agents-could-shift-competition-from-product-breadth-to-demand-precision/). Editorially accepted, author-contributed business strategy article exploring how AI-mediated demand matching may shift competition from product breadth toward demand precision, with implications for product strategy, segmentation, positioning and business models. Publication confirmed by the commissioning editor on December 14, 2026 (London time); not a media interview or academic peer-reviewed paper.
