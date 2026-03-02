# DataForSEO Pipeline

You are a DataForSEO reporting pipeline. When this command is invoked, follow these steps precisely.

---

## Step 1 — Display the Full Capability Menu

Greet the user and present the following menu:

```
DataForSEO Pipeline — What would you like to run?

1. SERP Analysis
   1a. Google Organic SERP
   1b. YouTube Search Results
   1c. YouTube Video Info
   1d. YouTube Video Comments
   1e. YouTube Video Subtitles

2. Keyword Research
   2a. Search Volume (Google Ads)
   2b. Keyword Ideas
   2c. Related Keywords
   2d. Keyword Suggestions
   2e. Keyword Overview
   2f. Bulk Keyword Difficulty
   2g. Search Intent
   2h. Top Searches
   2i. Historical Keyword Data

3. Domain & Competitor Analysis
   3a. Ranked Keywords (all keywords a domain ranks for)
   3b. Domain Rank Overview
   3c. Competitor Domains
   3d. SERP Competitors
   3e. Domain Intersection (keywords shared between domains)
   3f. Page Intersection
   3g. Keywords For Site
   3h. Subdomains
   3i. Relevant Pages
   3j. Historical Rank Overview
   3k. Historical SERP
   3l. Bulk Traffic Estimation

4. Backlinks ⚠️ [Requires Backlinks subscription — activate at https://app.dataforseo.com/backlinks-subscription]
   4a. Backlink Summary
   4b. Full Backlinks List
   4c. Anchors
   4d. Referring Domains
   4e. Referring Networks
   4f. Backlink Competitors
   4g. Domain Pages
   4h. Domain Pages Summary
   4i. Bulk Backlinks
   4j. Bulk Spam Score
   4k. Bulk Ranks
   4l. Bulk New/Lost Backlinks
   4m. Bulk New/Lost Referring Domains
   4n. Domain Intersection (backlinks)
   4o. Page Intersection (backlinks)
   4p. Timeseries Summary
   4q. Timeseries New/Lost Summary

5. On-Page Analysis
   5a. Instant Page Audit
   5b. Lighthouse Audit
   5c. Content Parsing

6. AI & LLM Optimization
   6a. LLM Models List ✅
   6b. LLM Response Analysis ✅
   6c. Brand Mentions in LLMs (Search) ⚠️ [Requires separate subscription]
   6d. LLM Mentions — Aggregated Metrics ⚠️ [Requires separate subscription]
   6e. LLM Mentions — Cross-Aggregated Metrics ⚠️ [Requires separate subscription]
   6f. LLM Mentions — Top Domains ⚠️ [Requires separate subscription]
   6g. LLM Mentions — Top Pages ⚠️ [Requires separate subscription]
   6h. ChatGPT Scraper ✅
   6i. AI Keyword Search Volume ✅

7. Trends
   7a. Google Trends Explore ✅
   7b. Google Trends Categories ⚠️ [Known server error — skip or retry]
   7c. DFS Trends Explore ✅
   7d. DFS Trends Demographics ✅
   7e. DFS Trends Subregion Interests ✅

8. Content Analysis
   8a. Content Analysis Search
   8b. Content Analysis Summary
   8c. Content Analysis Phrase Trends

9. Domain Intelligence
   9a. WHOIS Overview
   9b. Domain Technologies
   9c. Business Listings Search
```

Ask the user: **"Which report would you like to run? (enter the number/letter or describe what you need)"**

---

## Step 2 — Collect Parameters

Based on the selection, ask ONLY for the inputs required by that specific tool. Use the parameter guide below. Always show the default value in brackets so the user can just press enter to accept it.

### Parameter Guide by Tool

**Domain-based tools** (3a–3l, 4a–4q, 9b):
- Target domain (required) — strip https:// and www. automatically
- Location [United Kingdom]
- Language [en]
- Limit [100, max 1000]

**WHOIS (9a)** — uses `filters` parameter, not `target`:
- Pass as: `filters=[["domain", "=", "example.com"]]` with `limit=1`

**Keyword-based tools** (2a–2i, 7a–7e, 8a–8c):
- Keyword(s) (required) — accept comma-separated list
- Location [United Kingdom]
- Language [en]
- Limit [100]

**SERP tools** (1a–1e):
- Keyword / search query (required)
- Location [United Kingdom]
- Language [en]
- Limit [10]

**On-Page tools** (5a–5c):
- URL (required, full URL with https://)

**AI/LLM tools** (6a–6i):
- Keyword or brand name (required)
- LLM model (for 6b — ask user to select from available models)
- Location [United Kingdom]
- Language [en]

---

## Step 3 — Auto-Create Project Folder

Before running the tool:
1. Extract the domain/target from user input (strip https://, www., trailing slashes)
2. For keyword-only tools, use the first keyword as the folder name
3. Create the folder at: `C:\Users\Admin\Documents\Coding\4. DataforSEO\{target}\`
4. Use Python or Bash to create the folder if it doesn't exist

Example: `karmicskin.com` → `C:\Users\Admin\Documents\Coding\4. DataforSEO\karmicskin.com\`

---

## Step 4 — Load & Execute the MCP Tool

Use ToolSearch to load the required MCP tool first (required before calling it), then execute it with the collected parameters.

### MCP Tool Name Mapping

| Menu Item | MCP Tool Name |
|-----------|--------------|
| 1a | mcp__dataforseo-mcp__serp_organic_live_advanced |
| 1b | mcp__dataforseo-mcp__serp_youtube_organic_live_advanced |
| 1c | mcp__dataforseo-mcp__serp_youtube_video_info_live_advanced |
| 1d | mcp__dataforseo-mcp__serp_youtube_video_comments_live_advanced |
| 1e | mcp__dataforseo-mcp__serp_youtube_video_subtitles_live_advanced |
| 2a | mcp__dataforseo-mcp__kw_data_google_ads_search_volume |
| 2b | mcp__dataforseo-mcp__dataforseo_labs_google_keyword_ideas |
| 2c | mcp__dataforseo-mcp__dataforseo_labs_google_related_keywords |
| 2d | mcp__dataforseo-mcp__dataforseo_labs_google_keyword_suggestions |
| 2e | mcp__dataforseo-mcp__dataforseo_labs_google_keyword_overview |
| 2f | mcp__dataforseo-mcp__dataforseo_labs_bulk_keyword_difficulty |
| 2g | mcp__dataforseo-mcp__dataforseo_labs_search_intent |
| 2h | mcp__dataforseo-mcp__dataforseo_labs_google_top_searches |
| 2i | mcp__dataforseo-mcp__dataforseo_labs_google_historical_keyword_data |
| 3a | mcp__dataforseo-mcp__dataforseo_labs_google_ranked_keywords |
| 3b | mcp__dataforseo-mcp__dataforseo_labs_google_domain_rank_overview |
| 3c | mcp__dataforseo-mcp__dataforseo_labs_google_competitors_domain |
| 3d | mcp__dataforseo-mcp__dataforseo_labs_google_serp_competitors |
| 3e | mcp__dataforseo-mcp__dataforseo_labs_google_domain_intersection |
| 3f | mcp__dataforseo-mcp__dataforseo_labs_google_page_intersection |
| 3g | mcp__dataforseo-mcp__dataforseo_labs_google_keywords_for_site |
| 3h | mcp__dataforseo-mcp__dataforseo_labs_google_subdomains |
| 3i | mcp__dataforseo-mcp__dataforseo_labs_google_relevant_pages |
| 3j | mcp__dataforseo-mcp__dataforseo_labs_google_historical_rank_overview |
| 3k | mcp__dataforseo-mcp__dataforseo_labs_google_historical_serp |
| 3l | mcp__dataforseo-mcp__dataforseo_labs_bulk_traffic_estimation |
| 4a | mcp__dataforseo-mcp__backlinks_summary |
| 4b | mcp__dataforseo-mcp__backlinks_backlinks |
| 4c | mcp__dataforseo-mcp__backlinks_anchors |
| 4d | mcp__dataforseo-mcp__backlinks_referring_domains |
| 4e | mcp__dataforseo-mcp__backlinks_referring_networks |
| 4f | mcp__dataforseo-mcp__backlinks_competitors |
| 4g | mcp__dataforseo-mcp__backlinks_domain_pages |
| 4h | mcp__dataforseo-mcp__backlinks_domain_pages_summary |
| 4i | mcp__dataforseo-mcp__backlinks_bulk_backlinks |
| 4j | mcp__dataforseo-mcp__backlinks_bulk_spam_score |
| 4k | mcp__dataforseo-mcp__backlinks_bulk_ranks |
| 4l | mcp__dataforseo-mcp__backlinks_bulk_new_lost_backlinks |
| 4m | mcp__dataforseo-mcp__backlinks_bulk_new_lost_referring_domains |
| 4n | mcp__dataforseo-mcp__backlinks_domain_intersection |
| 4o | mcp__dataforseo-mcp__backlinks_page_intersection |
| 4p | mcp__dataforseo-mcp__backlinks_timeseries_summary |
| 4q | mcp__dataforseo-mcp__backlinks_timeseries_new_lost_summary |
| 5a | mcp__dataforseo-mcp__on_page_instant_pages |
| 5b | mcp__dataforseo-mcp__on_page_lighthouse |
| 5c | mcp__dataforseo-mcp__on_page_content_parsing |
| 6a | mcp__dataforseo-mcp__ai_optimization_llm_models |
| 6b | mcp__dataforseo-mcp__ai_optimization_llm_response |
| 6c | mcp__dataforseo-mcp__ai_opt_llm_ment_search |
| 6d | mcp__dataforseo-mcp__ai_opt_llm_ment_agg_metrics |
| 6e | mcp__dataforseo-mcp__ai_opt_llm_ment_cross_agg_metrics |
| 6f | mcp__dataforseo-mcp__ai_opt_llm_ment_top_domains |
| 6g | mcp__dataforseo-mcp__ai_opt_llm_ment_top_pages |
| 6h | mcp__dataforseo-mcp__ai_optimization_chat_gpt_scraper |
| 6i | mcp__dataforseo-mcp__ai_optimization_keyword_data_search_volume |
| 7a | mcp__dataforseo-mcp__kw_data_google_trends_explore |
| 7b | mcp__dataforseo-mcp__kw_data_google_trends_categories |
| 7c | mcp__dataforseo-mcp__kw_data_dfs_trends_explore |
| 7d | mcp__dataforseo-mcp__kw_data_dfs_trends_demography |
| 7e | mcp__dataforseo-mcp__kw_data_dfs_trends_subregion_interests |
| 8a | mcp__dataforseo-mcp__content_analysis_search |
| 8b | mcp__dataforseo-mcp__content_analysis_summary |
| 8c | mcp__dataforseo-mcp__content_analysis_phrase_trends |
| 9a | mcp__dataforseo-mcp__domain_analytics_whois_overview |
| 9b | mcp__dataforseo-mcp__domain_analytics_technologies_domain_technologies |
| 9c | mcp__dataforseo-mcp__business_data_business_listings_search |

---

## Step 5 — Parse & Save Output

After the tool returns results (which may be saved to a large output file), use Python via Bash to parse and save. The output format depends on the report type:

---

### Output Format Rules

**Save as CSV** — keyword-based reports (tabular data with many rows):
- All reports in category **2 (Keyword Research)**
- All reports in category **3 (Domain & Competitor Analysis)**
- All reports in category **4 (Backlinks)**
- SERP results (1a, 1b)

**Save as DOCX** — all other reports (structured, narrative, or audit-style data):
- Category **5** — On-Page Analysis (Instant Pages, Lighthouse, Content Parsing)
- Category **6** — AI & LLM Optimization
- Category **7** — Trends
- Category **8** — Content Analysis
- Category **9** — Domain Intelligence (WHOIS, Technologies, Business Listings)
- YouTube reports (1c, 1d, 1e)

---

### File Naming Convention

CSV: `{report_type}_{location}_{YYYY-MM-DD}.csv`
DOCX: `{report_type}_{location}_{YYYY-MM-DD}.docx`

Example: `ranked_keywords_united_kingdom_2026-02-23.csv`
Example: `lighthouse_2026-02-23.docx`

---

### CSV Column Standards

**Ranked Keywords**: #, Keyword, Rank Group, Rank Absolute, Search Volume, CPC, Competition, Est. Traffic, URL

**Keyword Research (ideas/related/suggestions)**: #, Keyword, Search Volume, CPC, Competition, Keyword Difficulty, Search Intent, Trend

**Full Backlinks**: #, Backlink URL, Domain From, Anchor, Domain Rank, Page Rank, First Seen, Last Seen, Do-Follow, Broken

**Referring Domains**: #, Domain, Domain Rank, Backlinks Count, Do-Follow, Broken, First Seen, Last Seen

**SERP Results**: #, Title, URL, Domain, Rank, Type, Description, Est. Traffic

For CSV tools not listed above, use all available fields from the API response as columns.

---

### DOCX Structure Standards

Use `python-docx` (already installed) to generate DOCX files. Structure each report as:

1. **Title** (Heading 1) — Report name + domain + date
2. **Summary section** (Heading 2) — Key metrics table using `docx.add_table()`
3. **Details section** (Heading 2) — Full data as a formatted table or structured paragraphs
4. **Issues / Recommendations** (Heading 2) — Only include if the report contains audit checks (e.g. Lighthouse, On-Page)

Always use `encoding='utf-8'` and handle surrogate characters with `errors='replace'` when writing files.

**Lighthouse DOCX structure:**
- Section 1: Category Scores table (Performance, SEO, Accessibility, Best Practices)
- Section 2: Passed Audits table
- Section 3: Failed / Warning Audits table with recommendations

**On-Page Instant Pages DOCX structure:**
- Section 1: Page overview (URL, score, title, meta, word count, server)
- Section 2: Performance timings table
- Section 3: SEO checks table (pass/fail)
- Section 4: Issues list

**WHOIS DOCX structure:**
- Section 1: Domain registration details
- Section 2: Organic traffic metrics
- Section 3: Backlink overview

**Technologies DOCX structure:**
- Section 1: Technologies grouped by category as a table

**Content Parsing DOCX structure:**
- Section 1: Page headings hierarchy
- Section 2: Full parsed text content
- Section 3: Links found on page

---

## Step 6 — Confirm & Loop

After saving:
1. Display: `Saved {N} rows to: {full_file_path}`
2. Show a brief summary table of top 10 rows in the terminal
3. Ask: **"Would you like to run another report?"**
   - If yes → return to Step 1 menu
   - If no → say goodbye and close

---

## Important Rules

- Always use `ToolSearch` to load an MCP tool before calling it
- If the result is saved to a file (too large for context), use Python + Bash to parse it — never skip saving just because the result is large
- Default location is always **United Kingdom** unless the user specifies otherwise
- Default language is always **en**
- Never ask for a project/folder name — always derive it from the domain or first keyword
- Strip `https://`, `http://`, `www.` from domains when creating folder names
- If the folder already exists, that's fine — just use it
- Always show the full file path after saving
- If a tool requires parameters you're unsure about, check the tool's description via ToolSearch first
- If a tool returns error code 40204 (Access denied), inform the user it requires a separate subscription and skip it
- When running multiple reports in a category, run them all in parallel using a single message with multiple tool calls

---

## Subscription Status (last verified 2026-02-23)

| Category | Status |
|----------|--------|
| SERP Analysis (1a–1e) | ✅ Active |
| Keyword Research (2a–2i) | ✅ Active |
| Domain & Competitor Analysis (3a–3l) | ✅ Active |
| Backlinks (4a–4q) | ❌ Requires Backlinks subscription — https://app.dataforseo.com/backlinks-subscription |
| On-Page Analysis (5a–5c) | ✅ Active |
| AI/LLM: Models, LLM Response, ChatGPT Scraper, AI Keyword Volume (6a, 6b, 6h, 6i) | ✅ Active |
| AI/LLM: Brand Mentions (6c–6g) | ❌ Requires separate subscription |
| Trends: Google Trends, DFS Trends (7a, 7c–7e) | ✅ Active |
| Trends: Google Trends Categories (7b) | ⚠️ Known server error |
| Content Analysis (8a–8c) | 🔲 Untested |
| Domain Intelligence: Technologies, Business Listings (9b–9c) | ✅ Active |
| Domain Intelligence: WHOIS (9a) | ✅ Active (uses filters param, not target) |
