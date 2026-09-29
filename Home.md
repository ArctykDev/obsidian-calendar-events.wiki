# Calendar Events

Calendar Events is an Obsidian plugin that brings your public calendar feeds into a dedicated sidebar view, making it easy to track upcoming meetings, appointments, and events without leaving your notes workspace.

It supports multiple iCal (.ics) feeds from services such as Google Calendar, Outlook, Apple Calendar, and SharePoint, and displays them in a simple, readable daily layout.

## Overview

Calendar Events reads one or more public ICS URLs and turns them into a unified event list inside Obsidian. It groups events by day, keeps them sorted chronologically, and presents them with color-coded calendar sources so you can quickly distinguish where each event came from.

The plugin is designed for people who want a lightweight, no-authentication calendar experience inside Obsidian. It works with public calendar exports and does not require an account connection or API integration.

## Key Features

- Display events from any public iCal feed
- Support for multiple calendars at the same time
- Color-coded event sources
- Per-calendar visibility toggles
- Collapsible day sections
- Search and filtering within the event list
- Configurable date range for past and future events
- Support for recurring events
- All-day event handling
- Clickable meeting links for services like Zoom, Teams, and Google Meet
- Daily note integration for adding events into your notes
- Auto-refresh support for keeping events current
- Optional ribbon icon and command palette actions

## How It Works

The plugin fetches ICS calendar data from configured public URLs, parses the event information, normalizes time and timezone details, and renders everything in a calendar panel. It handles recurring events, all-day entries, and timezone-aware scheduling so the data is displayed in a consistent format.

Once the data is loaded, the view groups events by date, sorts them by time, and lets you expand or collapse sections for a cleaner overview.

## Supported Calendar Sources

Calendar Events is built for public calendar exports and works with feeds that expose standard iCal data, including:

- Google Calendar
- Outlook / Microsoft 365 calendars
- Apple Calendar
- SharePoint-based calendar feeds
- Other public ICS feeds

> Public ICS URLs only. This plugin does not support authenticated calendar providers or private feed access.

## Daily Notes Integration

One of the most useful features is the ability to add events directly into your daily notes. This makes it easy to capture upcoming events in the context of the day you are planning, and to keep your notes tied to the calendar without switching applications.

You can insert the day’s events as Markdown and use them as a quick reference or planning checklist.

## Commands and Workflow

Calendar Events includes actions such as:

- Refresh events
- Insert today’s events into the active note
- Toggle sort order
- Scroll to today

These actions make the calendar useful both as a passive overview and as a working tool inside your Obsidian workflow.

## Why Use It

Calendar Events is useful for users who want a calendar view inside Obsidian without relying on a separate app or external service. It fits well with note-taking and planning workflows, especially when you want to keep schedules, tasks, and writing in one place.

## Summary

Calendar Events is a flexible, lightweight calendar panel for Obsidian that connects to public ICS feeds, supports multiple calendars, and integrates with daily notes to support planning and note-taking workflows. It is especially useful for users who want to stay organized without leaving their Obsidian workspace.

