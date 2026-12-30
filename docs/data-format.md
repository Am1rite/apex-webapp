# APEX Data Format

## 1. Purpose

This document defines every piece of information APEX saves and exactly how each piece is shaped. Front-end pages, the storage module and any backend must all follow it. To change anything, open a pull request that edits this file.

Last updated: 2026-12-30

## 2. Conventions

- Ids: text. The app creates an id when an item is created, using the browser's built-in randomUUID. A backend keeps that id and never replaces it.
- Date and time: ISO 8601 text, for example 2026-12-19T09:00:00. The app treats it as the user's local time.
- Date only: text in the form YYYY-MM-DD. Used only when needed.
- Field names: camelCase.
- Allowed choices: lower case, written exactly as listed. A choice made of two or more words uses camelCase.
- Empty values: an optional single value holds null when empty. An optional list holds an empty list.
- Required fields are never null.
- createdAt and updatedAt are set by the app, never typed by the user.
- Units: durations are whole numbers of minutes. Goal hours are numbers and may have decimals.
- Weeks start on the day chosen in goal settings (resetDay).
- Browser storage: each list type is saved under one key holding the whole list. The keys are apex.tasks, apex.tags, apex.folders, apex.notes, apex.events, apex.focusSessions and apex.scratchpad. Single items are saved under apex.profile, apex.goalSettings and apex.focusSettings.

## 3. Additional info

- Notes folders are created by the user.
- Task subjects and tags are created by the user. One Tag type covers both. A task holds a list of tags, and the screen shows the first tag in the list as the task's subject chip.
- Recurring tasks and streaks are included.
- A backend is optional. Every shape in this document works for browser storage, and any backend uses the same shapes.
- The calendar shows events and also tasks that have a due date. Tasks are never copied into events.

## 4. Types that have many items

### Type: Task

What it is: something the user needs to do, shown on the Today, Tasks, Calendar and Insights screens.

Fields:

- id, text, required, unique id
- title, text, required, the name of the task
- status, choice (open, completed), required, default open. For a recurring task this stays open, see completedDates
- priority, choice (high, medium, low), required, default medium
- list, choice (inbox, todo, upcoming, someday), required, default inbox. The list the task belongs to
- dueDate, date and time, optional, when the task is scheduled. For a recurring task this is the first occurrence
- durationMinutes, whole number, optional, planned length in minutes
- subtasks, list of small items, required, default empty list. Each small item has id (text), title (text) and done (true or false)
- notes, text, optional, extra detail shown in the task details panel
- tagIds, list of ids of Tags, required, default empty list
- recurrence, choice (none, daily, weekly), required, default none. A weekly task repeats on the weekday of its dueDate
- completedDates, list of dates (date only), required, default empty list. Used only for recurring tasks. Each entry is a day on which that occurrence was completed
- completedAt, date and time, optional, set when a non-recurring task is completed
- createdAt, date and time, required
- updatedAt, date and time, required

Relationships:

- A task can have many tags and a tag can be on many tasks. The link is the tagIds list on the task. It is optional. If a tag is deleted, its id is removed from every task.
- Subtasks live inside their task and do not exist on their own. If the task is deleted, its subtasks are deleted with it.

Example:

- id: 3f7c0a52-1d4e-4b86-9e2a-7a1c55d0b9e1
- title: Finish APEX wireframe
- status: open
- priority: high
- list: todo
- dueDate: 2026-12-19T09:00:00
- durationMinutes: 90
- subtasks: four items, two with done true
- notes: null
- tagIds: the id of the tag named UI/UX
- recurrence: none
- completedDates: empty list
- completedAt: null

### Type: Tag

What it is: a coloured label the user creates, used for both subjects (for example Coursework) and any other grouping.

Fields:

- id, text, required, unique id
- name, text, required, the label shown, for example Coursework
- color, choice (seaMist, gulfStream, marzipan, linkWater), required, default seaMist. Names match the colours in the design tokens
- createdAt, date and time, required

Relationships: tasks point to tags through tagIds. A tag does not store tasks.

Example:

- id: 8b21c9de-44f0-4f6a-a0b3-0c2d7e5a11f4
- name: Coursework
- color: linkWater
- createdAt: 2026-12-19T08:30:00

### Type: Folder

What it is: a folder for grouping notes, created by the user.

Fields:

- id, text, required, unique id
- name, text, required, for example Study
- createdAt, date and time, required

Relationships: notes point to a folder through folderId. A folder does not store notes. If a folder is deleted, the folderId of every note in it is cleared and those notes stay, with no folder.

Example:

- id: c4a0e7b1-6d93-4a2f-8b15-3e9f02d7a6c8
- name: Study
- createdAt: 2026-12-19T08:30:00

### Type: Note

What it is: a written note, shown on the Notes screen.

Fields:

- id, text, required, unique id
- title, text, required, default Untitled
- content, text, required, may be empty text
- folderId, reference to a Folder, optional, which folder the note is in
- pinned, true or false, required, default false
- favorite, true or false, required, default false
- createdAt, date and time, required
- updatedAt, date and time, required

Relationships: a note belongs to at most one folder, through folderId. Many notes can share a folder.

Example:

- id: 5e1d3a9c-7b28-4c40-a6f1-90d4be2c8a37
- title: Lecture notes
- content: Database normalization, keys and relationships
- folderId: the id of the folder named Study
- pinned: true
- favorite: false

### Type: Event

What it is: something on the calendar at a set time, such as a meeting or a study block.

Fields:

- id, text, required, unique id
- title, text, required
- start, date and time, required
- end, date and time, optional
- category, choice (study, personal, deadline), required, default study
- location, text, optional
- createdAt, date and time, required
- updatedAt, date and time, required

Relationships: none. Tasks with a due date appear on the calendar without being copied into events.

Example:

- id: a92f6d14-3c7e-4d58-b0a1-5e8c1f7d2b60
- title: Group meeting
- start: 2026-12-21T12:30:00
- end: 2026-12-21T13:00:00
- category: study
- location: Room 04

### Type: Focus session

What it is: one run of the timer, either a focus period or a break.

Fields:

- id, text, required, unique id
- taskId, reference to a Task, optional, the task being worked on
- type, choice (focus, shortBreak, longBreak), required
- startedAt, date and time, required
- plannedMinutes, whole number, required, the length chosen when it started
- completedMinutes, whole number, required, the minutes actually run. Equals plannedMinutes if it ran to the end
- completed, true or false, required, true only if it ran to the end

Relationships: a focus session may belong to one task, through taskId. Many sessions can point to the same task. If the task is deleted, the session is kept and taskId is cleared, so past focus time and streaks stay correct.

Example:

- id: d3b8f0a7-92c5-41e6-8f03-6a7e9c1b5d24
- taskId: the id of the task Finish APEX wireframe
- type: focus
- startedAt: 2026-12-19T09:05:00
- plannedMinutes: 25
- completedMinutes: 25
- completed: true

### Type: Scratchpad entry

What it is: the free text from the daily scratchpad on the Today screen. There is one entry per day.

Fields:

- date, date only, required, the day. Unique, so it identifies the entry
- text, text, required, may be empty text
- updatedAt, date and time, required

Relationships: none.

Example:

- date: 2026-12-19
- text: Send Figma link to Group 3
- updatedAt: 2026-12-19T10:40:00

## 5. Single items (only one of each)

### Profile

Fields:

- name, text, required, shown in the greeting and the sidebar footer

### Goal settings

Fields:

- weeklyTargetHours, number, required, default 20
- dailyTargetHours, list of seven numbers, required, Monday to Sunday, hours aimed for on each day
- resetDay, choice (monday, tuesday, wednesday, thursday, friday, saturday, sunday), required, default monday, the day each week starts
- remindersOn, true or false, required, default true

### Focus settings

Fields:

- focusMinutes, whole number, required, default 25
- shortBreakMinutes, whole number, required, default 5
- longBreakMinutes, whole number, required, default 15
- sessionsBeforeLongBreak, whole number, required, default 4
- backgroundSound, true or false, required, default false
- doNotDisturb, true or false, required, default false
- autoStartBreaks, true or false, required, default false
- notificationsOn, true or false, required, default false, whether browser notifications are allowed

## 6. Derived values

None of these are saved. Pages work them out from the types above, using one shared function for each so every screen agrees.

- Tasks planned today: tasks scheduled for today, including non-recurring tasks whose dueDate is today and recurring tasks that occur today.
- Tasks completed today: non-recurring tasks whose completedAt is today, plus recurring tasks that have today in completedDates. The Today card shows completed out of planned.
- Focus time (today or this week): the sum of completedMinutes over focus sessions of type focus in that period.
- Sessions today: the number of focus sessions of type focus with completed true today.
- Current focus streak: the number of consecutive days, ending today, with at least one focus session of type focus and completed true. If today has none yet, count back from yesterday, so the streak does not read zero all morning. Used by the Today and Focus cards.
- Best focus streak: the longest run of such days ever. Used by the Insights card.
- Recurring task streak: for one recurring task, the number of consecutive occurrences ending at the latest one, using completedDates.
- Weekly hours logged: focus time this week divided by 60. Remaining hours: weeklyTargetHours minus hours logged, never below zero. Percent complete: hours logged divided by weeklyTargetHours, capped at 100.
- Daily progress bars: for each weekday, hours logged that day against that day's value in dailyTargetHours.
- Goal milestones: the four checkpoints at 25, 50, 75 and 100 percent of weeklyTargetHours. A milestone is ticked once hours logged reaches it.
- Goal streak: the number of consecutive finished weeks in which hours logged reached weeklyTargetHours.
- Insights weekly activity: focus minutes per day for the chosen week.
- Insights task completion: completed tasks grouped by tag.
- Insights productivity: tasks completed in the chosen week divided by tasks due in that week (including recurring tasks that occur that week), shown as a percentage. If no tasks are due that week, show 0 percent.
- Stopped-early sessions: a focus session of type focus that is stopped before the end has completed false. Its completedMinutes still count toward focus time. It does not count toward the sessions number or any streak
- Insights peak focus hours: focus minutes grouped by weekday and hour, using startedAt.
- Up next: today's tasks that have a time and today's events, sorted by time, not yet passed.
- Smart list counts: the number of open tasks in each of inbox, todo, upcoming and someday.
- Priority counts: the number of open tasks at each priority.
- Notes views: All notes is every note, Favorites is notes with favorite true, Recent is notes sorted by updatedAt, newest first.
- Calendar items: events, plus tasks with a dueDate.
- Sidebar weekly goal widget: hours logged out of weeklyTargetHours, and the percent complete.

## 8. Relationships overview

- Task to Tag: many to many, optional, stored as tagIds on the task.
- Task to Subtask: one to many, nested inside the task.
- Note to Folder: many to one, optional, stored as folderId on the note.
- Focus session to Task: many to one, optional, stored as taskId on the focus session.

## 9. Notes for the backend

- Use one table or collection per type with the same field names as this document.
- Subtasks, tagIds and completedDates can be stored inside the task row as JSON, or in child tables. Either is fine if the API returns the shapes above.
- The API accepts and returns exactly these shapes. It does not rename fields.
- List types need list, get one, create, update and delete. Single items need get and update.
- The id is created by the front end and kept by the backend.

## 10. Change log

- 2026-12-30, first version, Kweku Hackman
