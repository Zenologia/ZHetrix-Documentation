# ZHetrix for Discord server admins

**The code is private.  This is just admin documentation.**

[Install the discord bot](https://discord.com/oauth2/authorize?client_id=1574795379726225540)

ZHetrix brings your HetrixTools monitors into Discord. Each monitor gets a pinned UP/DOWN report. You choose which resource feeds to add, where each report appears, and who gets pinged when something needs attention. All setup for your Discord server happens under `/zhetrix`.

**Contents**

[Set up your first monitor](#set-up-your-first-monitor)

[Feeds and timing](#feeds-and-timing)

[Alerts and role pings](#alerts-and-role-pings)

[Pause alerts for maintenance](#pause-alerts-for-maintenance)

[Plans and premium features](#plans-and-premium-features)

[Move or remove a feed](#move-or-remove-a-feed)

[Troubleshooting](#troubleshooting)

## Set up your first monitor

1. **Invite ZHetrix to your server.** Open the ZHetrix invite supplied to you, choose **Add to Server**, select your server, and authorize the app. The server owner or a member with **Manage Server** can install it and run its configuration commands. Once installed, run `/zhetrix help` in a server channel to open the private guide. [Discord’s guide to adding apps](https://support.discord.com/hc/en-us/articles/21334461140375-Using-Apps-on-Discord)
2. **Give ZHetrix access to its channels.** In each destination, allow the bot **View Channel**, **Send Messages**, **Read Message History**, **Embed Links**, **Pin Messages**, and **Attach Files**. For a **private channel**, open **Edit Channel → Permissions**, add **ZHetrix** or its bot role, and grant those permissions there. For a channel synced to a private category, you can set them on the category. In a forum or media channel, allow the bot to create posts and send messages in threads. Add it to any private thread you choose. [Discord’s channel permissions guide](https://support.discord.com/hc/en-us/articles/206029707-Setting-Up-Permissions-FAQ)
3. **Prepare a read-only HetrixTools key.** In the HetrixTools client area, open **API Keys**. Under **API Key Scope**, allow the v3 **GET Uptime Monitors** call. For CPU, RAM, Network, or Storage, also allow **GET Server Agent Metrics** and make sure the monitor has a reporting HetrixTools agent on the machine. You can restrict the key to the specific monitors this Discord server should see. [API keys](https://docs.hetrixtools.com/api-key/) · [Key scopes](https://docs.hetrixtools.com/api-key-scope/) · [Server agent setup](https://docs.hetrixtools.com/install-the-hetrixtools-server-monitor-agent/)
4. **Connect the account.** Run `/zhetrix connect` and paste the API key by itself into the private form. Keep the key out of channel messages. A successful connection confirms ZHetrix can read the monitor list. The first resource poll checks access to agent metrics.
5. **Find and add a monitor.** Run `/zhetrix discover` and copy the ID beside the machine or service you want. Run `/zhetrix add monitor:<id> channel:#server-status` to register it and choose its required UP/DOWN destination. For a forum or media channel that requires a post tag, select it in the command’s `tag` field.
6. **Check the result.** Run `/zhetrix monitors` to see monitors registered in **this Discord server**. Run `/zhetrix settings monitor:<id>` to check the destination and intervals. The UP/DOWN report should appear and be pinned on a polling cycle. To add RAM to the same channel, run `/zhetrix feed monitor:<id> feed:RAM channel:#server-status`.

Throughout this guide, replace `<id>` with the ID from **discover**. Pick your actual channels, roles, and feed names in Discord’s command picker. **Discover** shows monitors available to add. **Monitors** shows the registrations you already manage here.

## Feeds and timing

| Feed | What the pinned report shows |
| --- | --- |
| **UP/DOWN** | Whether the target configured in HetrixTools is reachable and when HetrixTools last checked it. A monitor pointed at your website reports that website’s availability. |
| **CPU** and **RAM** | Current CPU or memory usage as a percentage. Each can have its own channel. |
| **Network** | Current outbound and inbound traffic in Mbps, listed per adapter. All adapters on a monitor share one Network feed. |
| **Storage** | Combined percentage used and a separate line with used and total space for each reported drive. |

Use `/zhetrix feed monitor:<id> feed:Storage channel:#storage` to enable a resource. You can send several feeds to the same channel or give each one its own destination. Adding a resource requests its first report immediately. ZHetrix then updates the pinned message on its normal schedule. Anyone who can see an oversized Network or Storage report can open **View all** to read it privately.

| To change… | Example | Applies to |
| --- | --- | --- |
| How often UP/DOWN is checked | `/zhetrix uptime-interval minutes:1` | All monitors in this Discord server. Default **1 minute**. |
| How often RAM and other resources are checked | `/zhetrix resource-interval monitor:<id> minutes:5` | All enabled resource feeds on that monitor. Default **5 minutes**. |

Intervals are positive whole minutes. **Sample** is the time of the reading supplied by HetrixTools. Polling faster can return the same sample. An alert threshold controls when to notify you. For historical graphs, open the monitor in HetrixTools.

## Alerts and role pings

**Get an alert when total storage exceeds 75%.** Run the following in order, choosing your own channel and role. The first two commands enable the feed and its threshold. The last two add an optional role ping and reminders.

```text
/zhetrix feed monitor:<id> feed:Storage channel:#storage
/zhetrix limit monitor:<id> metric:STORAGE value:75
/zhetrix role monitor:<id> category:STORAGE role:@Ops
/zhetrix reminder monitor:<id> category:STORAGE minutes:30
```

The first fresh reading **above** 75% starts an alert in the Storage channel. A fresh reading **at or below** 75% sends recovery. The threshold uses the drives’ combined capacity. A threshold reminder needs both the elapsed reminder interval and a newer reading that still exceeds the limit.

| Alert you want | How to configure it |
| --- | --- |
| A monitor goes DOWN or comes back UP | Set `/zhetrix role monitor:<id> category:UPTIME role:@Ops`. Both transitions use that role in the UP/DOWN channel. |
| Reporting becomes unavailable or recovers | Set the role with `category:UNAVAILABLE`. A resource reporting failure alerts in the affected feed. A whole HetrixTools connection failure alerts once per monitor in its UP/DOWN channel. |
| CPU, RAM, or Storage exceeds a percentage | Enable that feed, set `/zhetrix limit` with `metric:CPU`, `RAM`, or `STORAGE` and a value from 0 to 100. Use the corresponding role category if you want a ping. |
| One network adapter exceeds a rate | `/zhetrix limit monitor:<id> metric:UPLOAD adapter:eth0 value:100` alerts above 100 Mbps outbound on `eth0`. Copy the exact adapter name from the Network feed. Use `DOWNLOAD` for inbound traffic. All adapters and both directions share the `NETWORK` role for this monitor. |

Roles and reminders are independent for each monitor and category. Alerts still post when no role is configured. To receive role mentions, make the selected role mentionable or grant ZHetrix permission to mention all roles in the alert channel. To clear a role, rerun `/zhetrix role` with the same monitor and category and omit `role`. Omit `minutes` from `/zhetrix reminder` to turn repeats off. To remove a threshold, rerun `/zhetrix limit` with the same monitor and metric and omit `value`. For a network rule, keep its exact `adapter` in the command.

## Pause alerts for maintenance

Before restarting a machine, run `/zhetrix monitors` in the Discord server where you want to silence alerts. Copy the active monitor’s ID and use it in place of `<id>`. Anyone with **Manage Server** can pause alerts on any plan.

| What you want | Command |
| --- | --- |
| Pause alerts for 30 minutes | `/zhetrix pause monitor:<id> duration:30m` |
| Pause until you resume alerts yourself | `/zhetrix pause monitor:<id>` |
| Check the pause and its end time | `/zhetrix settings monitor:<id>` |
| Resume alerts now | `/zhetrix resume monitor:<id>` |

Use a positive whole number followed by `m` for minutes, `h` for hours, or `d` for days. Running the pause command again replaces the previous deadline. For example, `duration:2h` gives you two hours from the time you run it. The pause survives a bot restart.

The monitor keeps its slot and its pinned reports keep updating. Each feed shows the pause on its next update. During the pause, ZHetrix silences downtime, threshold, and reporting-unavailable notifications for this monitor in this Discord server. It also closes the monitor’s open incidents and suppresses reminders, escalations, and recovery pings. Other servers watching the same machine keep their own alerts.

When the pause ends, each feed waits for a fresh HetrixTools reading taken after the pause ended. If the machine is still down, the UP/DOWN feed sends one new DOWN alert. If the machine went down and recovered entirely during maintenance, the feed stays quiet.

## Plans and premium features

Run `/zhetrix plan` to see this server’s plan, active monitor count, and allowance. Free supports **one active monitor** with all five feeds, thresholds, pings, reminders, and recovery. Premium supports **10 active monitors** and adds the features below. A custom Premium allowance or Unrestricted access is also shown here when assigned. When subscriptions are offered, Free servers can select **View Premium** in `/zhetrix plan` to open the ZHetrix Premium listing in Discord’s store. Canceling renewal retains paid access through the end of the paid period.

**Changing your active monitor on Free.** Run `/zhetrix select monitor:<id>`. Include `channel:#server-status` if adding a new monitor. Review the preview, then repeat the command with the same options and the displayed `confirmation`. Your choice survives a restart. When a plan limit drops, ZHetrix keeps the oldest eligible registrations active and pauses the excess with their settings intact. Raising the limit resumes eligible monitors in order. Removing and re-adding a monitor gives it a new registration time.

### Acknowledge and escalate an incident

For a RAM alert, first set the threshold and its primary role with `/zhetrix limit` and `/zhetrix role`. Then run `/zhetrix incident monitor:<id> category:RAM enabled:true` to allow acknowledgment. To also notify a backup role after 10 minutes unclaimed, run `/zhetrix incident monitor:<id> category:RAM enabled:true role:@OnCall minutes:10`. Here `role` is the **escalation role**.

A member of the initially notified role can acknowledge the alert. After escalation, members of either notified role can claim it. One responder takes ownership, and reminders and recovery mention that person. The responder or a server manager can release it, which returns the incident to the primary role and restarts the escalation timer. Policy changes apply to new incidents. Use `enabled:false` to turn acknowledgment off for that monitor and category.

### Pin a server-wide status board

1. Run `/zhetrix board action:set channel:#status-board` to choose its channel. Supply a tag if the destination requires one.
2. Run `/zhetrix board-monitor monitor:<id> position:1` for the first monitor. Repeat with other IDs and positions in the order you want. Omit `position` to hide a monitor from the board.
3. Use `/zhetrix board action:show` to inspect the saved order. The board uses existing uptime checks, shows the check time, and marks stale status **Unknown**. Set a different channel to move it or use `action:stop` to retire it.

### Reuse settings with a template

Save a configured monitor with `/zhetrix template action:save monitor:<source-id> name:standard`. On the target, run `/zhetrix template action:preview monitor:<target-id> name:standard include:interval,limits`. Review the proposed changes. Repeat with `action:apply`, the same options, and the displayed `confirmation`. If the target changes before you apply, review the new preview.

The available sections are `feeds`, `interval`, `limits`, `roles`, `reminders`, and `incidents`. Omitting `include` selects them all. Check the UP/DOWN destination when copying feeds and the full rule list when copying limits. To map adapter names, use the `adapters` field with a value such as `{"eth0":"ens18"}` (source to target). Templates are local to this Discord server. Use `/zhetrix template action:list` to see them or `/zhetrix template action:delete name:standard` to delete the saved template. Monitors retain settings already applied from it.

## Move or remove a feed

| What you want | Command and result |
| --- | --- |
| Move one report | `/zhetrix move monitor:<id> feed:RAM channel:#new-channel`. Select **UP/DOWN** to move the uptime report. ZHetrix publishes in the new destination and retires the previous post. |
| Stop just a resource | `/zhetrix stop monitor:<id> feed:RAM`. The final report is kept as a record and unpinned. The monitor continues its UP/DOWN checks. |
| Unregister a monitor | `/zhetrix remove monitor:<id>` stops its feeds here and unpins its reports. The monitor stays in your HetrixTools account. Run this before disconnecting if you want the final reports archived and unpinned. |
| Replace or disconnect the key | Run `/zhetrix connect` to replace the key. `/zhetrix disconnect` drops it immediately and retains settings for **24 hours** so you can reconnect. Removing the app from the server also starts this window. |

For an oversized report, ZHetrix attaches the full text to the final post before unpinning it. Keep **Attach Files** and **Pin Messages** available in the old channel during a move or removal.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| The slash commands are missing | Type `/zhetrix` inside the server. Check **Server Settings → Integrations** for ZHetrix, your **Manage Server** permission, and application-command access in that channel. |
| Discord reports **403 / 50001** (Missing Access) | Open the selected destination’s permissions. Give **the bot or its role** access, including in private categories or threads. If it can post but cannot pin, check **Pin Messages** there. |
| HetrixTools returns **401** or **403** on connect | For **401**, copy the current raw API key from HetrixTools into the private form. For **403**, check that its scope permits **GET Uptime Monitors**. Use the monitor ID later, in `/zhetrix add`. [HetrixTools API reference](https://docs.hetrixtools.com/api/v3/) |
| UP/DOWN works but RAM or Storage is unavailable | Run `/zhetrix settings monitor:<id>` to check the feed destination. Check **Server Agent Metrics** access for that monitor and look at the latest agent reading in HetrixTools. Resource data older than three minutes is treated as unavailable at the next poll. |
| An alert post appears without a ping | Check the role for that monitor **and category**. A missing RAM reading uses **UNAVAILABLE**. A RAM threshold breach uses **RAM**. Check that ZHetrix can mention the selected role in that channel. |
| The same monitor alerts in only one Discord server | Check each server’s feed, thresholds, roles, reminders, and polling intervals. Guilds using the same key and monitor share a reading when both are due. A brief outage can fall between a slower guild’s checks. Silent maintenance in HetrixTools suppresses monitor-specific notifications. |
| A monitor is listed as paused | **Paused (plan limit)** retains the registration while the cap applies. On Free you can switch the active monitor with `/zhetrix select`. You can remove a plan-paused monitor while your key can still access it. **Paused (Hetrix access)** means the key lost access. Restore it within 24 hours to keep that monitor’s settings. |


Do you need additional support?  [Join My Discord](https://discord.gg/RTr4XXJQqd) 
````
~~~~~
