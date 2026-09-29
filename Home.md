# Calendar Events

Calendar Events is an Obsidian plugin that displays public iCal (.ics) calendar feeds in a dedicated sidebar panel. It lets you keep track of meetings, appointments, and upcoming events from multiple sources without leaving your notes workspace.

## Overview

This plugin reads one or more public ICS feed URLs, parses the event data, and renders it in a clean daily layout. It supports multiple calendars at once and keeps each calendar visually distinct with its own color.

The plugin is designed for people who want a lightweight calendar experience inside Obsidian, especially for note-taking, planning, and daily review.

## Features

- Display events from multiple public iCal feeds
- Group events by day
- Support for recurring and all-day events
- Separate color coding for each calendar
- Calendar visibility toggles
- Search and filtering
- Configurable date range
- Daily note event insertion
- Meeting link support
- Auto-refresh options
- Optional ribbon icon for quick access

## Calendar View

The main calendar panel shows a grouped view of upcoming events by day.

![Calendar Events Panel](src/assets/obsidian-calendar-events-panel-0-7-0.png)

*Figure 1: The main Calendar Events panel showing grouped daily events.*

---

## Settings View

The settings page is where you add calendars, validate feed URLs, and adjust display options.

<img width="600" alt="Calendar-Events-Settings-Overview" src="https://github.com/user-attachments/assets/054a7d31-e519-4d9f-bfb9-fd938b7518d6" />


*Figure 2: The Calendar Events settings screen for configuring sources, date ranges, and display preferences.*

---

## Installation

### Option 1: Community Plugins

1. Open Obsidian.
2. Go to Settings → Community Plugins → Browse.
3. Search for Calendar Events.
4. Click Install and then Enable.

### Option 2: Manual Installation

1. Download the latest release from GitHub.
2. Extract the plugin into your vault’s plugin folder:
   `.obsidian/plugins/ical-calendar-events/`
3. Reload Obsidian.
4. Enable the plugin from the Community Plugins section.

---

## Configuration

### 1. Add a calendar source

Open the plugin settings and click Add calendar.

<img width="600" alt="Calendar-Events-Add-Calendar" src="https://github.com/user-attachments/assets/1408d937-95dd-4ea0-9474-56e90cfe09a1" />

*Figure 3: Adding a new calendar source in the plugin settings.*

Fill in:

- Calendar name
- Public ICS URL
- Color
- Enabled toggle

For example:

- Name: Work Calendar
- URL: https://example.com/work-calendar.ics
- Color: Blue

---

### 2. Test the calendar URL

Each calendar row includes a Test URL button. Use this to verify that the feed is valid.

A valid ICS feed should contain event data such as `BEGIN:VEVENT`.

If the test fails, check that:

- The URL is public
- The feed is valid iCal data
- The URL is accessible from your machine
- It is not an HTML page or restricted/private feed

---

### 3. Set the date range

Use the date settings to determine how many days before and after today should be visible.

<img width="600" alt="Calendar-Events-Date-Range" src="https://github.com/user-attachments/assets/bae11a05-2004-41a3-9c3a-a8daf1545185" />

*Figure 4: Set the date range.*

Typical values:

- Days before today: `0`
- Days after today: `7`

This creates a simple, readable weekly view.

---

### 4. Choose sorting and display behaviour

You can configure:

- Ascending or descending sort order
- Whether today’s events are pinned
- Whether to show location, description, links, or calendar names

These options help keep the calendar panel clean and focused on the information you need most.

---

### 5. Enable auto-refresh

If you want the plugin to refresh automatically, set a value in minutes.

<img width="600" alt="Calendar-Events-Auto-Refresh" src="https://github.com/user-attachments/assets/09483044-4012-47a1-b73e-95ea55f6ea16" />

*Figure 5: Enable auto-refresh.*

For example:

- `5` minutes for a busy schedule
- `15` to `30` minutes for general use
- `0` to disable auto-refresh

---

### 6. Add events to daily notes

Calendar Events supports placing events into your daily note.

To use it:

1. Enable Add events under heading from the plugin settings
2. Set the heading name (default is **Calendar Events**)
3. Close plugin settings and hover over an event card
4. Click the add icon '(+)' to insert today’s events into the active note

<img width="400" alt="Calendar-Events-Add-Note" src="https://github.com/user-attachments/assets/13053475-820e-4cd3-b954-f72655064d5c" />

*Figure 6: Configure add events to daily notes settings.*

This is useful for journaling, planning, and keeping event context close to your notes.

---

## Supported Sources

This plugin is intended for public calendar feeds from services such as:

- Google Calendar
- Outlook / Microsoft 365
- Apple Calendar
- SharePoint calendar feeds
- Other public ICS sources

> Public ICS URLs only. Private or authenticated calendar feeds are not supported unless they provide a public export.

---

## Troubleshooting

### Events are not appearing

Check the following:

- The calendar is enabled
- The URL is correct
- The feed is public
- The date range includes the relevant dates

### The URL test fails

Verify that the feed is a valid iCal file and not a page that simply links to a calendar.

### Recurring events do not display correctly

Recurring event support depends on the feed format and the event metadata provided by the source calendar. Standard ICS recurring rules are supported, but some feeds may vary in how they export recurring information.

---

## Summary

Calendar Events is a lightweight Obsidian plugin for managing public calendar feeds directly in your workspace. It is especially useful for people who want to combine note-taking, planning, and schedule awareness in one place.

With multiple calendar feeds, configurable display settings, and daily-note integration, it provides a practical way to keep upcoming events visible without leaving Obsidian.

---

## Related Links

- GitHub Repository: https://github.com/ArctykDev/obsidian-calendar-events
- Changelog: https://github.com/ArctykDev/obsidian-calendar-events/blob/main/CHANGELOG.md