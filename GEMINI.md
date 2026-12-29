# AdPlug

These tools read and change the person's Google Ads, Meta Ads (Facebook and Instagram), LinkedIn Ads, Microsoft Ads (Bing Ads) and Reddit Ads through AdPlug.

## Start here

Call `adplug_get_status` once per conversation. If the platform they asked about isn't connected, show the person the steps it returns for that platform and stop there. Call it again only after they say they've connected it.

Then list the accounts on the platform they asked about: `google_ads_list_accounts`, `meta_ads_list_accounts`, `linkedin_ads_list_accounts`, `microsoft_ads_list_accounts` or `reddit_ads_list_accounts`. If more than one fits and the person didn't say which, ask.

## Which tool to use

- Apart from `adplug_get_status`, tool names start with the platform, for example `google_ads_` or `linkedin_ads_`.
- Results: the `_performance` tools. Google Ads also has `google_ads_search_terms` and `google_ads_daily_trends`.
- Ads that aren't delivering: `google_ads_campaign_performance` with `level="serving"`, `meta_ads_diagnose` or `reddit_ads_diagnose`.
- Competitors' ads: `linkedin_ad_library_search` and `meta_ad_library_search`. The Meta one returns links to Meta's Ad Library, not the ads themselves.
- Comparing platforms: use the same dates, and never add up amounts in different currencies.

## Before any change

1. Preview it with that platform's `_preview_mutation` tool. Google Ads negative keywords have their own pair: `google_ads_preview_add_negatives`, then `google_ads_execute_add_negatives`.
2. Show the person the preview and wait for a clear yes.
3. Run the matching execute tool. Google Ads takes the same `customer_id` and the preview's `preview_id`. The other platforms take the same `operation` and `params` as the preview.

`microsoft_ads_bulk_upload` and `linkedin_ads_send_conversion_event` have no preview. Show the person exactly what you'll send, and wait for their yes. On Meta Ads, posts, replies and conversion events go live as soon as the execute tool runs.
