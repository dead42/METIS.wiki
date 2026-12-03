Organize investigations and hunts by mission without duplicating historical records.

## Dashboard and search

Start at **Dashboard** to see what is happening, what needs focus, and who needs support. The status strip shows case counts, active hunts, open Intel Requests, ATT&CK coverage, and endpoint visibility; each card opens the matching page. **Stale Investigations** lists open cases with no update in seven days, most severe first. **Intel Requests** shows requests by status and the oldest open ones. **Workload by Analyst** and **Work Without an Owner** show each analyst's open cases, stale cases, and assigned requests, and what nobody owns yet. Use **Quick Actions** to open common workflows. **Executive Summary** and **AI Chat** depend on AI availability; check any generated claims against their sources.

Use the search bar or **Ctrl+K** to find records and pivot to their source. Pay attention to the workspace banner: a page labeled **This page shows global data** is not filtered to the selected mission. Counts and coverage indicators reflect available METIS records, not an independent measure of incident activity.

![METIS Dashboard with quick actions and operational summary cards](https://raw.githubusercontent.com/dead42/METIS/bf7dc196384e8b7c08b227abef29d0ef1bb1fddf/docs/assets/features/dashboard.png)

## Missions and Global Operations

Use **Global Operations** for day-to-day records that do not belong to a mission. Open **Missions** to create a threat hunt or incident operation, then use the workspace selector to switch context.

![METIS mission workspace with a demo incident operation and linked records](https://raw.githubusercontent.com/dead42/METIS/bf7dc196384e8b7c08b227abef29d0ef1bb1fddf/docs/assets/mission-workspace.png)

- Use a **Shared** mission when creating investigations and hunts directly in a workspace. Use **Find and link an existing record** to reuse older records without copying them. The investigation and hunt lists can also widen their search across workspaces.
- A **Restricted** mission protects the workspace and its links and observations. It does **not** make an already accessible investigation, hunt, or IPAM record private. Do not rely on a restricted link to protect the underlying record.
- Use mission IPAM to link inventory entries and add mission-specific observations. Keep the primary asset data in the shared inventory. Archive a mission when it is done to retain its history.

## Chat and notification settings

The **top-right chat bubble** opens team chat when the feature is enabled. Choose a channel or start a direct message. Use chat for quick coordination; record decisions and evidence in the [investigation](https://github.com/dead42/METIS/wiki/Investigations) or [Intel Request](https://github.com/dead42/METIS/wiki/Operations-and-Collaboration#intel-requests).

![Team chat panel opened from the upper-right chat bubble](https://raw.githubusercontent.com/dead42/METIS/bf7dc196384e8b7c08b227abef29d0ef1bb1fddf/docs/assets/features/chat.png)

The **floating gear** opens **Notification Settings**. Use it to review notifications and adjust your preferences. These are personal controls, not the [administrator's system announcements](https://github.com/dead42/METIS/wiki/Admin-Settings#notifications). The adjacent correlation workspace rail is for notes, pivot history, and pinned entities during analysis; it is not the case record.

![Notification Settings opened from the floating gear](https://raw.githubusercontent.com/dead42/METIS/bf7dc196384e8b7c08b227abef29d0ef1bb1fddf/docs/assets/features/notifications.png)
