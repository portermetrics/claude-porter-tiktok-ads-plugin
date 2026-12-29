# TikTok Ads by Porter Metrics

Know which TikTok ads earn their budget. Claude compares campaigns and videos, spots creatives that lose attention, and prepares the next campaign switched off.

## What you can ask

- "Which TikTok ads should I scale?"
- "Which videos lose people in the first two seconds?"
- "Audit my TikTok ad account."
- "Plan a campaign for my new product, 30 dollars a day."
- "Pause the ads that spent money without conversions."
- "Connect my TikTok ad account."
- "Send this data to my Google Sheet every Monday."

## What is included

- **Commands:** `connect`, `performance`, `audit`, `report`, `export`, `creative-report` and `new-campaign`.
- **Skills:** tiktok ads reporting, tiktok ads audit and tiktok ads campaign management, and Porter setup with blends, exports and reports.
- **From Porter's skill gallery:** `paid-media-brief-writer`, `short-form-video-script-interview`, `short-form-video-storyboard`.
- **Agents:** an analyst and a change reviewer. Neither of them changes anything.

## What it can do in your account

The plugin connects to Porter's server, which uses TikTok's official Marketing API with the access you grant when you sign in. Through it, Claude can:

- **Read** campaigns, ad groups, ads, audiences, comments and performance.
- **Create** campaigns, ad groups, ads, audiences, catalogs and lead tasks.
- **Change** budgets, targeting, content and status, including turning ads on, which **spends money**.
- **Delete** audiences. Deleting cannot be undone.
- **Send** to TikTok the images, videos and customer files you ask to upload, and the comment replies you approve.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

Claude asks before publishing, spending or deleting. You can keep approval on for every change in your connector settings.

## Data

Your questions go to Porter's server, and Porter queries the platform to answer them. The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

```text
/plugin install porter-tiktok-ads --marketplace portermetrics/claude-porter-tiktok-ads-plugin
```

Sign in to Porter, or create your account there, and ask "connect my account". You need access to the TikTok ad account you want to use.

Support: support@portermetrics.com
