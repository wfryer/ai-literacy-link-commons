# AI Literacy Link Commons (AILC)

> An open-web commons for sharing AI literacy links — human-curated,
> federated, and built as an alternative to algorithmic closed platforms.

**Status:** Pre-development — specification phase
**Maintained by:** [Wes Fryer](https://wesfryer.com) for the [Media Education Lab](https://mediaeducationlab.com)
**License:** MIT

-----

## What This Is

AILC is a community-owned link commons focused on AI literacy resources.
Members share links to AI policies, courses, research, tools, news, and
commentary. The platform is built on the belief that human curation is more
valuable than algorithmic curation, and that link sharing is a civic act.

This project is also an act of advocacy. Platforms like LinkedIn and Facebook
actively suppress posts that contain outbound links, keeping users inside their
walled gardens. AILC is a working demonstration that knowledge communities can
thrive outside of those systems, on the open web, using open protocols.

Philosophically, this project is grounded in the work of Ethan Zuckerman and
the [Initiative for Digital Public Infrastructure](https://publicinfrastructure.org)
at UMass Amherst, which envisions a “smaller, denser internet” built on many
platforms at different scales, loyal clients that curate for users rather than
advertisers, and infrastructure rooted in interoperable open data.

-----

## Core Principles

- **Human curation is primary.** Automated discovery supplements but never
replaces human judgment. The platform makes this distinction visible.
- **Open platforms are privileged.** We ingest automatically from BlueSky,
Mastodon, Substack, YouTube, and RSS feeds. We do not scrape LinkedIn or
Facebook, and we explain publicly why.
- **Transparency over black boxes.** Every link shows where it came from,
who shared it, and why it surfaced. No hidden algorithm.
- **Invitation-only membership, open reading.** Anyone can read and browse.
Contributing requires an invitation from an existing member.
- **Federated by design.** The platform produces RSS feeds for every category,
tag, and contributor, making it a citizen of the open web from day one.
ActivityPub/Fediverse integration is on the roadmap.
- **RSS as a first-class output.** The commons itself is subscribable the same
way a podcast or blog is subscribable.

-----

## Tech Stack

- **Frontend:** React + Vite
- **Backend/Database:** Firebase (Firestore + Auth + Cloud Functions)
- **Hosting:** Firebase Hosting with custom CNAME
(target: `ailc.media-education-lab.org` or similar)
- **AI integration:** Gemini API (link summarization and tag suggestions)
- **OG scraping:** Cloud Function triggered on link submission

-----

## User Roles

|Role |Permissions |
|-----------|------------------------------------------------------------------------------------------------------|
|**Visitor**|Browse, search, filter, read comments, subscribe to RSS feeds |
|**Member** |All visitor permissions + submit links, comment, like, vote, suggest tags, connect open platform feeds|
|**Curator**|All member permissions + approve/reject submissions, feature links, write curator notes, edit tags |
|**Admin** |All curator permissions + invite members, manage member list, configure auto-ingestion |

-----

## Data Model

### Link

```
link {
id: string
url: string

// Auto-fetched on submission
og_title: string
og_description: string
og_image_url: string
og_site_name: string

// Editable by submitter
title: string // defaults to og_title
description: string // defaults to og_description

// AI-generated via Gemini API on submission
ai_summary: string // 2-3 plain-language sentences for educators
ai_model_used: string // e.g. "gemini-2.0-flash" — shown publicly
ai_summary_date: timestamp // shown publicly for transparency
ai_suggested_category: string
ai_suggested_tags: string[]

// Classification
category: enum [
"AI Policies",
"Courses and Workshops",
"Research and Reports",
"News and Commentary",
"Tools and Resources",
"K-12 Classroom",
"Higher Ed and Academic",
"Advocacy and Policy",
"Media Literacy Intersections",
"Community Discussion"
]
tags: string[]

// Source tier — displayed visually on every card
source_tier: enum [
"TIER1_HUMAN_MANUAL", // member submitted directly — gold badge
"TIER2_HUMAN_FEED", // auto-ingested from member's open platform feed
"TIER3_AI_DISCOVERED" // system-discovered — subtle badge, lower trust
]
source_platform: enum [
"BlueSky", "Mastodon", "Substack", "YouTube",
"WordPress", "RSS", "Manual", "SystemDiscovery"
]
source_platform_post_url: string // original post URL for TIER2

// Attribution
submitted_by_uid: string
submitted_by_name: string
submitted_by_avatar: string

// Dates
date_submitted: timestamp
date_published: timestamp // original article date if determinable

// Community signals
upvotes: string[] // array of member uids
downvotes: string[] // array of member uids
vote_score: number // upvotes.length - downvotes.length
likes: string[] // array of member uids (softer than voting)
likes_count: number
comment_count: number
activity_score: number // computed: vote_score + comments*2 +
// likes*1.5 + recency_decay_factor

// Curation
status: enum ["pending", "approved", "rejected"]
is_featured: boolean // Admin Pick
curator_note: string // optional, shown on card
featured_at: timestamp

// Moderation
reviewed_by_uid: string
reviewed_at: timestamp
}
```

### Member

```
member {
uid: string
display_name: string
email: string
avatar_url: string
role: enum ["member", "curator", "admin"]
invited_by_uid: string
joined_at: timestamp
bio: string
after_page_url: string // personal link hub / about page
focus_areas: string[] // e.g. K-12, Higher Ed, Policy, etc.

// Connected open platforms (consent-based auto-ingestion)
connected_platforms: {
bluesky_handle: string // e.g. wesfryer.com
mastodon_handle: string // e.g. @wes@mastodon.social
substack_url: string
youtube_channel_url: string
rss_feeds: string[] // blog or podcast RSS URLs
}

auto_ingest_consent: boolean
auto_ingest_keywords: string[]
// e.g. ["AI", "artificial intelligence", "media literacy", "AI literacy"]
// only posts matching these keywords get ingested from their feeds
}
```

### Comment

```
comment {
id: string
link_id: string
author_uid: string
author_name: string
author_avatar: string
body: string
created_at: timestamp
parent_comment_id: string // null if top-level; enables threading
}
```

-----

## User Flows

### Flow 1: Manual Link Submission (TIER1)

```
1. Member clicks "Submit a Link"
2. Pastes URL into input field
3. Cloud Function: scrapeOGMetadata(url)
→ fetches og:title, og:description, og:image, og:site_name
4. Cloud Function: analyzeLink(url)
→ calls Gemini API with page content
→ returns ai_summary, suggested_category, suggested_tags
5. Member sees pre-filled form, edits fields as needed
6. Member confirms category and tags
7. On submit: link saved with status "pending",
source_tier = "TIER1_HUMAN_MANUAL"
8. Curator notified in dashboard
9. Curator approves → link goes live with gold human badge
```

### Flow 2: Auto-Ingestion from Member’s Open Platform (TIER2)

```
TRIGGER: Scheduled Cloud Function, runs every 4 hours

FOR EACH member WHERE auto_ingest_consent = true:
FOR EACH connected_platform:

BlueSky:
→ fetch recent posts via AT Protocol API
→ filter: posts containing external links
→ filter: post text matches member's auto_ingest_keywords

Substack:
→ fetch publication RSS feed
→ filter: new posts since last_ingested_at timestamp

YouTube:
→ fetch channel RSS feed (auto-generated by YouTube)
→ filter: new videos since last_ingested_at timestamp

WordPress/RSS blog:
→ fetch RSS feed
→ filter: new posts since last_ingested_at timestamp

FOR EACH matching post:
→ extract the external URL being shared
→ run scrapeOGMetadata(url)
→ run analyzeLink(url)
→ create link record with:
status = "pending"
source_tier = "TIER2_HUMAN_FEED"
source_platform_post_url = original post URL
submitted_by = the member whose feed it came from

NOTE: LinkedIn and Facebook are explicitly excluded from ingestion.
They prohibit scraping in their Terms of Service, and their algorithms
actively penalize link-sharing posts. We do not work around this.
```

### Flow 3: Browsing and Discovery

```
Default view: card grid, responsive masonry layout

Sort options:
- Featured (Admin Picks first, then Hot)
- Hot (activity_score, last 7 days)
- Top (vote_score, all time)
- Newest (chronological)

Each card displays:
- Thumbnail (og:image)
- Title
- Source tier badge:
TIER1: 👤 "Shared by [Name]" — warm gold accent
TIER2: [Platform icon] "From [Name]'s BlueSky" — blue accent
TIER3: ✨ "AI Discovered" — subtle gray, no accent
- Category pill
- Top 3 tags
- Vote score (upvote/downvote buttons for members)
- Like count + comment count
- Date published
- "⭐ Admin Pick" ribbon if featured
- Curator note preview if present

Click card → full detail view:
- Full ai_summary
- AI model and generation date (transparency)
- All tags (clickable filters)
- Threaded comments
- Like and vote buttons (members only)
- For TIER2: "Originally shared by [Name] on [Platform] on [date]"
```

### Flow 4: RSS Feed Outputs

```
The commons publishes RSS feeds at:

/feed.xml all approved links, newest first
/feed/category/[slug].xml per category
/feed/tag/[slug].xml per tag
/feed/member/[uid].xml links from one contributor
/feed/featured.xml Admin Picks only
/feed/hot.xml top activity_score, last 7 days

These feeds make AILC a subscribable node on the open web.
Members can share their personal feed URL with their communities.
Other RSS readers, Flipboard, and Fediverse tools can ingest these feeds.
```

### Flow 5: AI Policies Collection

```
Dedicated page: /policies
Pre-filtered to category = "AI Policies"

Additional metadata per policy link:
institution_name: string
institution_type: enum ["K-12 School", "School District",
"Higher Ed", "State", "National", "International"]
grade_levels: string[]
policy_year: number

Sorted by: most recent first
Browseable by institution type and grade level
```

### Flow 6: Member Invitation

```
1. Admin or Curator opens "Invite Member" in dashboard
2. Enters invitee's email and optional personal note
3. System sends invite email with unique token (expires 7 days)
4. Recipient clicks link → account creation form
5. New member role defaults to "member"
6. invited_by_uid recorded on their account
7. Inviter notified when invitation is accepted

Registration is not open. All members require an invitation.
This is a deliberate quality and community design choice,
inspired by Lobste.rs and similar invite-tree communities.
```

-----

## AI API Integration

### Gemini Prompt for Link Analysis

```
System: You are helping curate a link commons for media literacy educators
focused on artificial intelligence. Be concise and accurate.

User: Analyze this article and respond ONLY in valid JSON with no preamble
or markdown formatting:

{
"summary": "2-3 plain-language sentences for an educator audience",
"category": "one value from: [AI Policies, Courses and Workshops,
Research and Reports, News and Commentary, Tools and
Resources, K-12 Classroom, Higher Ed and Academic,
Advocacy and Policy, Media Literacy Intersections,
Community Discussion]",
"tags": ["tag1", "tag2", "tag3"]
}

Article content: [first 3000 characters of page text]
```

### Transparency Display

Every link detail page shows:

- “AI summary generated by [model name] on [date]”
- A note that the summary was reviewed by a human curator before approval

This is a media literacy project. We model the transparency we teach.

-----

## RSS Ingestion: Open Platforms Only

|Platform |Method |Notes |
|---------|-----------------|--------------------------------------------|
|BlueSky |AT Protocol API |Filter by keywords in post text |
|Mastodon |Account RSS feed |`https://instance/@user.rss` |
|Substack |Publication RSS |Standard RSS |
|YouTube |Channel RSS |Auto-generated by YouTube |
|WordPress|RSS/Atom feed |Standard RSS |
|Any blog |RSS/Atom feed |Member provides URL |
|LinkedIn |**Not supported**|Prohibited by ToS; algorithm penalizes links|
|Facebook |**Not supported**|Prohibited by ToS; closed platform |

-----

## Visual Design Direction

- **Card grid layout** (Pinterest/Flipboard aesthetic) for the main feed
- **List view toggle** for users who prefer information density
- **Color-coded tier badges** make human vs. automated curation immediately
visible — this is a media literacy teaching feature, not just UI decoration
- **Featured/Admin Pick links** get larger card treatment in the grid
- **Dark mode support** from launch

-----

## Folder Structure

```
ai-literacy-link-commons/
├── README.md
├── package.json
├── vite.config.js
├── .env.example
├── firebase.json
├── firestore.rules
├── firestore.indexes.json
│
├── functions/
│ ├── index.js
│ ├── scrapeOGMetadata.js # Fetches og:title, og:description, og:image
│ ├── analyzeLink.js # Calls Gemini API, returns summary + tags
│ ├── ingestMemberFeeds.js # Scheduled: polls BlueSky, RSS, Substack
│ └── generateRSSFeeds.js # Outputs /feed.xml and variants
│
├── src/
│ ├── main.jsx
│ ├── App.jsx
│ │
│ ├── components/
│ │ ├── LinkCard.jsx # Card with tier badge, thumbnail, votes
│ │ ├── LinkDetail.jsx # Full view with comments + AI summary
│ │ ├── TierBadge.jsx # Visual source tier indicator
│ │ ├── CommentThread.jsx # Threaded comments
│ │ ├── VoteButtons.jsx # Upvote / downvote
│ │ ├── SubmitLinkForm.jsx # URL paste → OG scrape → AI fill → submit
│ │ ├── FilterBar.jsx # Category, tag, platform, sort controls
│ │ ├── FeedGrid.jsx # Masonry card layout
│ │ └── AdminDashboard.jsx # Moderation queue + curation tools
│ │
│ ├── pages/
│ │ ├── Home.jsx # Main feed
│ │ ├── Policies.jsx # AI Policies collection
│ │ ├── Submit.jsx # Link submission flow
│ │ ├── Profile.jsx # Member profile + connected feeds
│ │ ├── About.jsx # Project philosophy + open web advocacy
│ │ └── Admin.jsx # Admin/curator dashboard
│ │
│ ├── hooks/
│ │ ├── useLinks.js # Firestore queries with sorting
│ │ ├── useAuth.js # Firebase Auth
│ │ └── useVoting.js # Vote state management
│ │
│ └── lib/
│ ├── firebase.js # Firebase config
│ ├── gemini.js # Gemini API client
│ └── rssParser.js # RSS feed parsing utility
│
└── public/
└── feed.xml # Static fallback for generated feeds
```

-----

## Build Phases for Claude Code

### Phase 1 — Foundation

- Firebase project config and `.env.example`
- Firestore security rules matching the data model above
- Firebase Auth with Google Sign-In
- `scrapeOGMetadata` Cloud Function
- `LinkCard` component with tier badge display
- Home page rendering hardcoded sample links in a card grid

### Phase 2 — Submission and Moderation

- `analyzeLink` Cloud Function with Gemini API integration
- Full `SubmitLinkForm` flow (paste URL → scrape → AI fill → submit)
- Moderation queue in `AdminDashboard`
- Approval/rejection workflow with status updates

### Phase 3 — Community Features

- Upvote/downvote with `vote_score` and `activity_score` computation
- Like functionality
- Threaded `CommentThread` with nested replies
- Sort options (Featured, Hot, Top, Newest)
- `FilterBar` with category, tag, platform, and date filters

### Phase 4 — Collections and Feeds

- AI Policies collection page (`/policies`) with extended metadata fields
- RSS feed generation (`/feed.xml` and all variants listed above)
- Member profile pages with contribution history

### Phase 5 — Auto-Ingestion

- `ingestMemberFeeds` scheduled Cloud Function
- BlueSky AT Protocol integration
- RSS/Substack/YouTube feed polling with keyword filtering
- Member connected platforms settings in Profile page

### Phase 6 — Fediverse Integration (post-launch)

- ActivityPub actor endpoint for the commons
- Federate approved links as ActivityPub Note objects
- Allow Mastodon users to follow AILC collections
- Evaluate migration to or bridge with PieFed or Bonfire instance

-----

## About Page Content (prose to be written)

The About page should address:

1. **Why this exists** — algorithmic feeds optimized for engagement suppress
links and fragment knowledge communities
1. **Why open platforms** — BlueSky, Mastodon, Substack, and RSS treat link
sharing as a feature, not a threat to time-on-platform
1. **Why not LinkedIn or Facebook** — not just Terms of Service compliance,
but values: these platforms actively penalize the behavior this project promotes
1. **The tier system** — making human vs. automated curation visible is itself
a media literacy teaching tool
1. **The philosophical foundation** — Zuckerman and iDPI’s vision of a
smaller, denser internet; the Fediverse as infrastructure for that vision
1. **How to join** — invitation only; contact information

-----

## Founding Design Group

The following people are invited to a formative Zoom design meeting
in mid-June 2026 to discuss the open design decisions below and shape
the direction of the project together.

- **Wes Fryer** — Media Education Lab / Providence Day School, Charlotte NC
[wesfryer.com](https://wesfryer.com) | BlueSky: @wesfryer.com
- **Catharine Reznicek** — Ithaca College
- **Scott Moss** — (National University, Learn and Live Consulting)
- **Caitlin Byers** — Frontier Learning Lab, University of Montana
- **Jason Neiffer** — Digital Learning Academy, Montana

-----

## Open Design Decisions (for group discussion)

These questions are intentionally left open for the founding group to decide
together. The README will be updated after the June design meeting.

**Decision 1: Platform architecture**
Build custom (React/Firebase, full creative control, faster start) vs. build
on an existing Fediverse platform like PieFed (federated from day one, less
custom code) vs. Bonfire (most philosophically aligned, Elixir stack).
Recommendation for discussion: custom build for initial launch with an explicit
roadmap commitment to Fediverse integration within six months.

**Decision 2: Visual design**
Card/masonry grid (Pinterest-style, visual) vs. list/feed (RSS reader-style,
information-dense) vs. hybrid with toggle. Recommendation: hybrid.

**Decision 3: AI summary prominence**
Show AI summary on every card by default vs. only on detail page vs. only
after curator review. Recommendation: detail page only by default, with
option to surface on card for featured links.

**Decision 4: Invitation model**
Admin-only invitations vs. any member can invite vs. vouching system
(new members need two existing member endorsements). Recommendation:
curator-and-above can invite, to keep quality high during early growth.

**Decision 5: Final name**
Current frontrunner: AI Literacy Link Commons (AILC). Alternatives:
AILit Commons, The AI Literacy Feed, Nodes. Decision to be made by group.

-----

## Related Projects and Inspiration

- [PodCommons](https://podcasts.wesfryer.com) — Wes Fryer’s federated
podcast discovery platform (same vibe coding lineage as AILC)
- [News with Wes](https://github.com/wfryer) — RSS aggregator, v3.0
- [Perceptive News](https://perceptivenews.com) — AI-personalized news
feed (Dave Moscowitz, vibe coded with Claude + Gemini)
- [Gobo.social](https://gobo.social) — Ethan Zuckerman’s social media
aggregator experiment at iDPI
- [PieFed](https://piefed.social) — Federated link aggregator (Python),
potential foundation platform
- [Bonfire](https://bonfirenetworks.org) — Modular federated community
platform (Elixir), longer-term architectural inspiration
- [Lemmy](https://join-lemmy.org) — Federated Reddit alternative,
largest link aggregator in the Fediverse
- [Reimagining the Internet podcast](https://publicinfrastructure.org/podcast/)
— iDPI at UMass Amherst, hosted by Ethan Zuckerman

-----

## Claude Code Starting Prompt

When opening this project in Claude Code for the first time, use this prompt:

> “Build the AI Literacy Link Commons web app according to the full
> specification in README.md. Use React + Vite + Firebase (Firestore,
> Auth, Cloud Functions, Hosting). Begin with Phase 1 only: set up
> Firebase config, Firestore security rules matching the data model,
> Google Sign-In authentication, the scrapeOGMetadata Cloud Function,
> a LinkCard component that correctly displays the source tier badge,
> and a home page that renders sample hardcoded links in a card grid.
> Do not build the Gemini integration or submission form yet — those
> are Phase 2. Ask me before making any architectural decisions not
> covered in the README.”

-----

*This README is the founding specification document for AILC.
It was developed collaboratively in June 2026 as part of a vibe coding
and open-web advocacy project by the Media Education Lab. *