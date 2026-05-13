# Google News Monitoring \& Discord Alert Automation using n8n

## Project Overview

This project is a configurable news monitoring and alerting automation built with **n8n**. It fetches news from Google News RSS, filters articles based on selected categories and keywords, prevents duplicate alerts, sends professional Discord embed notifications, stores persistent audit logs locally, and sends error alerts when the workflow fails.

The project was built as a practical real-world automation system, not just a basic tutorial workflow.

\---

## Project Goal

The goal of this project is to automate the process of monitoring selected news topics and sending only relevant, non-duplicate updates to a Discord channel.

Instead of manually checking Google News, the workflow runs automatically on a schedule and sends clean, structured alerts.

\---

## Key Features

* Scheduled Google News RSS monitoring
* Central configuration node for easy customization
* Keyword and category-based filtering
* `ANY` and `ALL` category match logic
* Persistent duplicate filtering using a local file
* Discord webhook integration
* Professional Discord embed messages
* Discord delivery success confirmation
* Persistent local JSON audit logging
* Global error handler workflow
* Discord error alerts for workflow failures
* Windows-compatible local file logging
* Portfolio-ready workflow structure

\---

## Tech Stack

|Tool / Technology|Purpose|
|-|-|
|n8n|Workflow automation|
|Google News RSS|News source|
|Discord Webhook|Alert delivery|
|JavaScript Code Nodes|Filtering, formatting, logging logic|
|Local JSON Files|Persistent logging and duplicate tracking|
|Windows File System|Local storage|
|Error Trigger Workflow|Failure monitoring|

\---

## High-Level Architecture

```text
Schedule Trigger
      ↓
Project Config
      ↓
Google News RSS Reader
      ↓
Attach Config to Articles
      ↓
Keyword \& Category Filter
      ↓
Limit Articles
      ↓
Persistent Duplicate Filter
      ↓
Check New Articles
      ↓
Prepare Discord Embed Payload
      ↓
Send Discord News Alert
      ↓
Merge Discord Response with Article Data
      ↓
Save Audit Log \& Sent Links
```

Error monitoring workflow:

```text
Error Trigger
      ↓
Prepare Discord Error Payload
      ↓
Send Discord Error Alert
```

\---

## Main Workflow Explanation

### 1\. Schedule Trigger

The workflow runs automatically based on a configured interval.

Example:

```text
Every 30 minutes
```

During testing, the schedule can be changed to:

```text
Every 1 minute
```

\---

### 2\. Project Config

The workflow includes a central **Project Config** node.

This makes the project easier to maintain because important values are managed from one place.

Example config:

```javascript
return \[
  {
    json: {
      projectName: "Google News Monitoring System",
      workflowName: "Google News to Discord",

      rssUrl: "https://news.google.com/rss?hl=en-PK\&gl=PK\&ceid=PK:en",

      enabledCategories: \[
        "pakistan",
        "technology"
      ],

      matchMode: "ALL",
      strictFiltering: true,

      maxArticles: 5,
      maxEmbeds: 5,

      logDir: "C:\\\\n8n-logs",

      discord: {
        title: "Latest Monitored News Update",
        footer: "Google News Monitoring System"
      }
    }
  }
];
```

\---

### 3\. Google News RSS Reader

The workflow reads news from Google News RSS.

Example RSS URL:

```text
https://news.google.com/rss?hl=en-PK\&gl=PK\&ceid=PK:en
```

The URL is controlled from the Project Config node.

\---

### 4\. Attach Config to Articles

After RSS data is fetched, the configuration is attached to every news item.

This allows later nodes to access:

```text
enabledCategories
matchMode
strictFiltering
maxArticles
maxEmbeds
logDir
discord title/footer
```

\---

### 5\. Keyword \& Category Filter

This node filters news based on categories and keywords.

Supported example categories:

* Pakistan
* Economy
* Technology
* International

The filter supports two modes:

### ANY Mode

```text
Pakistan OR Technology
```

This means the article passes if it matches any selected category.

### ALL Mode

```text
Pakistan AND Technology
```

This means the article must match all selected categories.

Example:

```javascript
enabledCategories: \["pakistan", "technology"],
matchMode: "ALL"
```

This sends only news that matches both Pakistan and technology.

\---

### 6\. Limit Articles

The workflow limits how many articles continue.

Example:

```text
Max Articles: 5
```

This prevents too many Discord messages.

\---

### 7\. Persistent Duplicate Filter

Duplicate filtering is done using a local JSON file:

```text
C:\\n8n-logs\\sent-links.json
```

The workflow checks whether an article link has already been sent.

If the link already exists, the article is skipped.

This prevents repeated Discord alerts.

\---

### 8\. Discord Embed Payload

The workflow creates professional Discord embed cards.

Each embed includes:

* Article title
* Clickable news URL
* Short description
* Category
* Published time
* Source/footer
* Timestamp

Example Discord payload structure:

```json
{
  "content": "📰 Latest Monitored News Update",
  "embeds": \[
    {
      "title": "News title",
      "url": "https://news-link",
      "description": "Short summary",
      "fields": \[
        {
          "name": "Category",
          "value": "pakistan, technology",
          "inline": true
        },
        {
          "name": "Published",
          "value": "Wed, 13 May 2026 06:07:17 GMT",
          "inline": true
        }
      ],
      "footer": {
        "text": "Google News Monitoring System"
      }
    }
  ]
}
```

\---

### 9\. Send Discord News Alert

The workflow sends the generated embed payload to a Discord channel using a Discord webhook.

Discord success response:

```text
204 No Content
```

This status means Discord accepted and delivered the webhook message.

\---

### 10\. Merge Discord Response with Article Data

The HTTP Request node returns only Discord response data, such as:

```json
{
  "statusCode": 204,
  "statusMessage": "No Content"
}
```

It does not keep the original article data.

To solve this, the workflow uses a **Merge** node.

The Merge node combines:

```text
Original article data
+
Discord response status
```

This allows the workflow to log only after Discord succeeds.

\---

### 11\. Save Audit Log \& Sent Links

The workflow saves two local JSON files:

```text
C:\\n8n-logs\\news-log.json
C:\\n8n-logs\\sent-links.json
```

### `news-log.json`

Stores audit history:

```json
{
  "sent\_at": "2026-05-13T07:20:50.236Z",
  "title": "Example news title",
  "link": "https://news.google.com/...",
  "published": "Wed, 13 May 2026 06:07:17 GMT",
  "source": "Example Source",
  "category": "pakistan, technology",
  "workflow": "Google News to Discord",
  "discord\_status": 204,
  "discord\_response\_message": "No Content"
}
```

### `sent-links.json`

Stores already-sent article links to prevent duplicates.

\---

## Error Handling Workflow

A separate global error handler workflow is configured.

```text
Global Error Handler - Discord
```

It uses:

```text
Error Trigger
      ↓
Prepare Discord Error Payload
      ↓
Send Discord Error Alert
```

If the main workflow fails, an error alert is sent to Discord.

The error alert includes:

* Workflow name
* Workflow ID
* Execution ID
* Last executed node
* Error message
* Execution URL
* Stack trace preview
* Timestamp

This improves observability and makes the automation more production-like.

\---

## Local Windows Setup

This project was built using self-hosted n8n installed with npm on Windows.

Because the workflow uses local file logging, n8n must be started with file system access enabled.

PowerShell command:

```powershell
$env:NODE\_FUNCTION\_ALLOW\_BUILTIN="fs,path"
$env:GENERIC\_TIMEZONE="Asia/Karachi"
n8n
```

If using ngrok:

```powershell
$env:NODE\_FUNCTION\_ALLOW\_BUILTIN="fs,path"
$env:GENERIC\_TIMEZONE="Asia/Karachi"
$env:WEBHOOK\_URL="https://your-ngrok-url.ngrok-free.app"
n8n
```

Create the logs folder:

```powershell
mkdir C:\\n8n-logs
```

\---

## Local Files

|File|Purpose|
|-|-|
|`C:\\n8n-logs\\news-log.json`|Stores sent news audit logs|
|`C:\\n8n-logs\\sent-links.json`|Stores already-sent links for duplicate prevention|

\---

## Discord Setup

This project uses Discord webhooks.

Recommended channels:

```text
#news-alerts
#n8n-errors
```

### News Webhook

Used by the main workflow to send news alerts.

### Error Webhook

Used by the error workflow to send workflow failure alerts.

\---

## Project Configuration Options

The project can be customized from the Project Config node.

### Change RSS Feed

```javascript
rssUrl: "https://news.google.com/rss?hl=en-PK\&gl=PK\&ceid=PK:en"
```

### Change Categories

```javascript
enabledCategories: \["pakistan", "technology"]
```

### Change Match Mode

```javascript
matchMode: "ALL"
```

Available modes:

```text
ANY
ALL
```

### Change Filtering Behavior

```javascript
strictFiltering: true
```

If set to `false`, all news pass but categories are still tagged.

### Change Max Articles

```javascript
maxArticles: 5
```

### Change Max Discord Embeds

```javascript
maxEmbeds: 5
```

### Change Log Directory

```javascript
logDir: "C:\\\\n8n-logs"
```

\---

## Example Use Cases

This automation can be adapted for:

* Pakistan technology news monitoring
* Economy and finance alerting
* Cybersecurity news alerts
* DevOps and cloud news monitoring
* Company or competitor news tracking
* Incident/news intelligence channels
* Research monitoring
* Internal team updates

\---

## What I Learned

This project helped practice real-world n8n concepts including:

* RSS feed automation
* Webhook-based Discord integration
* JavaScript inside n8n Code nodes
* Working with JSON data
* Using scheduled triggers
* Filtering and transforming data
* Preventing duplicate alerts
* File-based persistence
* Error workflow design
* Production-style alerting
* Workflow observability
* Config-driven workflow design

\---

## Current Project Status

This project is functional and portfolio-ready as a local self-hosted n8n automation.

Completed:

* Scheduled monitoring
* RSS ingestion
* Configurable filters
* Duplicate prevention
* Discord embeds
* Persistent local logging
* Error alerts
* Windows local setup

\---

## Future Improvements

Possible next improvements:

* Docker Compose deployment
* PostgreSQL database logging
* n8n queue mode with Redis
* Multi-feed monitoring
* Multiple Discord channels per category
* Admin command workflow
* Daily summary digest
* AI-generated article summaries
* Sentiment or priority scoring
* Dashboard for logs
* Environment-variable-based configuration
* GitHub repository with exported workflow JSON



## Author

**Muhammad Osama Asghar**  
Software Engineer 
Focused on automation, production-ready workflow systems.

