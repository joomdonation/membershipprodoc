---
title: 'Smart Search'
taxonomy:
    category:
        - docs
published: true
---

The **Smart Search - Membership Pro** plugin adds your subscription plans to the Joomla Smart Search index, so visitors can find them with the Smart Search search box.

## Set Up

1. Go to **System -> Plugins**.
2. Find **Smart Search - Membership Pro** and set its status to **Enabled**. The plugin has no settings.
3. Go to **Components -> Smart Search -> Index** and click **Index** to index the plans.

## How It Works

- Plans are indexed as items of type **Plan**, together with their category.
- The index follows the state of the plan: publishing, unpublishing, saving or deleting a plan updates the index.
- Run **Index** again if you enabled the plugin after creating plans, so the existing plans are added.
