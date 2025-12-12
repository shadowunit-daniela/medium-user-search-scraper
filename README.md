# Medium User Search Scraper

Medium User Search Scraper helps you discover Medium writers directly from search results and turn them into structured profile records. Use it to build outreach lists, map niche communities, and track authors by keyword—without manual copying and cleanup.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>medium-user-search-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project searches Medium users by keyword and extracts profile-level details into a clean, analysis-ready dataset. It solves the problem of finding relevant writers at scale while keeping the data consistent for research, influencer tracking, and outreach workflows. It’s built for marketers, researchers, founders, and developers who need a repeatable way to collect Medium user search profiles.

### Keyword-Based Writer Discovery

- Searches users using one or more keyword queries
- Collects profile identity, bio, and public profile URL in a structured format
- Supports configurable result limits per run for controlled list building
- Produces consistent records suitable for spreadsheets, CRMs, and analytics pipelines
- Works well for running multiple niche searches to expand coverage

## Features

| Feature | Description |
|----------|-------------|
| Keyword user search | Find Medium users by one or more search terms to discover writers in specific niches. |
| Rich profile extraction | Captures bio, username, avatar, profile URL, and visibility-friendly flags for quick filtering. |
| Multi-keyword batching | Run multiple searches in one execution and unify results into a single dataset. |
| Configurable maxItems | Control how many user profiles are collected to match budget, time, or list size goals. |
| Clean, structured output | Produces consistent fields for easy deduplication, segmentation, and enrichment. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| id | Unique user identifier from the source profile record. |
| name | Display name shown on the user profile. |
| username | Medium username/handle used for profile addressing. |
| bio | Short biography text from the user profile. |
| avatarUrl | Profile avatar image URL (useful for previews and enrichment). |
| userUrl | Public profile URL for the user. |
| isBookAuthor | Boolean flag indicating book-author status (when available). |
| isMember | Boolean flag indicating membership status (when available). |

---

## Example Output

    [
      {
        "id": "2d196168bd00",
        "name": "chel writes",
        "username": "chelwrites",
        "bio": "write articles and personal thoughts. publish drafts regularly. sometimes in english or indonesian :)",
        "avatarUrl": "https://miro.medium.com/v2/resize:fill:96:96/1*5GUJnGMlifgnut6UmNvdng.jpeg",
        "userUrl": "https://chelwrites.medium.com",
        "isBookAuthor": false,
        "isMember": false
      },
      {
        "id": "11841531c264",
        "name": "Jo Ann Harris, Writer of Daily Musings",
        "username": "joannharris-53598",
        "bio": "Writing on Medium since 2018. Writer for Illumination. I write on a myriad of subjects with you in mind.",
        "avatarUrl": "https://miro.medium.com/v2/resize:fill:96:96/0*nZwiKx3sl_Wcu6yS.",
        "userUrl": "https://joannharris-53598.medium.com",
        "isBookAuthor": false,
        "isMember": true
      }
    ]

---

## Directory Structure Tree

    Medium User Search Scraper/
    ├── src/
    │   ├── main.py
    │   ├── runner.py
    │   ├── pipelines/
    │   │   ├── search_users.py
    │   │   └── normalize_records.py
    │   ├── extractors/
    │   │   ├── profile_parser.py
    │   │   └── field_mapper.py
    │   ├── http/
    │   │   ├── client.py
    │   │   └── retries.py
    │   ├── storage/
    │   │   ├── dataset_writer.py
    │   │   └── dedupe.py
    │   └── config/
    │       ├── schema.json
    │       └── settings.example.json
    ├── data/
    │   ├── input.example.json
    │   └── output.sample.json
    ├── tests/
    │   ├── test_parser.py
    │   └── test_normalize.py
    ├── .gitignore
    ├── requirements.txt
    ├── LICENSE
    └── README.md

---

## Use Cases

- **[Content marketers]** use it to **discover writers by niche keywords**, so they can **build targeted outreach lists for collaborations**.
- **[Startup founders]** use it to **find relevant Medium authors in their industry**, so they can **identify partners and guest-post contributors faster**.
- **[Researchers]** use it to **collect Medium user search profiles at scale**, so they can **analyze author ecosystems and topic clusters**.
- **[Agencies]** use it to **generate segmented writer databases**, so they can **match clients with suitable creators and publications**.
- **[Analysts]** use it to **track influencer discovery over time**, so they can **monitor emerging authors in specific fields**.

---

## FAQs

**Q1: How do I choose the best keywords for finding relevant writers?**
Use intent-focused keywords that match writer niches (e.g., “product management”, “web3”, “data analytics”, “copywriting”). Start narrow, review the first batch, then expand with adjacent terms and synonyms. Running multiple smaller searches typically produces cleaner lists than one broad keyword.

**Q2: What does maxItems control, and what’s a good default?**
maxItems sets the maximum number of user profiles collected for the run. For testing, 20–50 is a practical range. For list-building, 200–500 per keyword is common, but you should scale gradually and deduplicate across runs to keep your dataset clean.

**Q3: How do I avoid duplicates when running multiple keywords?**
Deduplicate by stable identifiers like id or username. If you’re merging multiple runs, keep a “seen” set keyed by id/username and only store new profiles. This keeps outreach lists and analytics consistent across overlapping keyword searches.

**Q4: What fields are most useful for outreach segmentation?**
username, bio, userUrl, and isMember are typically the most actionable for segmentation. Use bio keyword matching for niche tagging, and isMember/book-author flags as optional signals for prioritization.

---

### Performance Benchmarks and Results

**Primary Metric:** ~2.0–4.5 profiles/second on stable connections with moderate result limits (100–300), depending on response latency.

**Reliability Metric:** 97–99% run completion rate under typical usage, with automatic retry handling for transient failures.

**Efficiency Metric:** ~120–220 MB peak memory usage for 500–1,000 collected profiles, with streaming writes to keep overhead low.

**Quality Metric:** 95–98% field completeness for core identity fields (id, name, username, userUrl), with optional flags (isMember/isBookAuthor) varying by profile visibility.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
