---
title: 'Calculate Subscribers Coordinates'
published: true
media_order: scheduled-task-calculate-subscriber-coordinates.png
---

To show members on a map, Membership Pro needs the latitude and longitude of each subscription. This task finds the coordinates of subscriptions that do not have them yet, using the address stored in the subscription.

- **Task type**: **Membership Pro - Calculate Subscribers Coordinates** (`membershippro.geocodeSubscriptions`)

## When You Need It

Use this task when you want to display members on a map (see [Display Members List](/frontend-items/display-members-list)) and you have subscriptions created before coordinates were calculated.

New subscriptions are geocoded automatically when they are saved, if you enable **Calculate Coordinates** in the **System - Membership Pro** plugin. The task only fills in older records. Create it, let it run until all existing subscriptions are processed, then disable it.

## How It Works

Each time the task runs, it takes up to **Number Subscriptions Per Run** subscriptions (newest first) that have no coordinates and have at least an address, city or country. It builds the address from address, address 2, city, state, zip and country (the default country of the configuration is used when the subscription has none) and asks the geocoding provider for the coordinates. The task waits one second between two requests to respect the provider's usage policy, so a run takes at least as many seconds as it processes subscriptions.

- The coordinates are saved on the subscription. If the subscription belongs to a registered user, all subscriptions of that user get the same coordinates.
- If the provider finds nothing, the subscription is saved with coordinates 0, 0 so that it is not tried again.

## Create the Task

1. Go to **System -> Plugins** and make sure **Task - Membership Pro** is enabled.
2. Go to **System -> Scheduled Tasks** and click **New**. Select the **Membership Pro - Calculate Subscribers Coordinates** task type.
3. Set the execution rule and parameters below, then save.

![Calculate Subscribers Coordinates task](scheduled-task-calculate-subscriber-coordinates.png "scheduled-task-calculate-subscriber-coordinates")

### Execution Rule

- **Execution Rule**: **Interval, Hours**
- **Interval in Hours**: **1** is enough for most sites. With the default of 10 subscriptions per run, the task processes up to 240 subscriptions a day.

### Task Parameters

- **Geocoding Provider**: the service used to find coordinates. The only option is **OpenStreetMap (Nominatim)**, which is the default.
- **Number Subscriptions Per Run**: how many subscriptions are processed per run. Default **10**, minimum **1**. Keep it low: each subscription takes at least one second and the run must finish before PHP's time limit.
