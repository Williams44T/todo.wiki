# Initial Design

## Overview
A todo server will be hosted on an AWS EC2 instance. DynamoDB will be used as a database. A command line interface will be used as the initial user interface. All will work together to provide the features listed below.

## Features

### Primary Feature
The primary feature of this program will be generating a todo list for the day. The list will always include tasks and events that are scheduled for the day and then, if there is room, suggested tasks for the user to complete.

The suggested tasks will be selected based on a number of factors:

- task priorities
- estimated time to complete tasks
- how much time left in the day
- age of tasks
- user preferences for type of tasks
- parent/child relationships between tasks
- and maybe other factors...

There might be too many scheduled tasks/events for the day. This initial implementation will not acknowledge this, but the user will have the ability to edit their tasks/events if they want to resolve this issue.

### Other Features

#### CRUD
Users will be able to perform various create, read, update, and delete (CRUD) actions regarding their tasks and events. For this intial implementation, users can only CRUD a task/event and its properties one at a time, unless it turns out to be trivial to do otherwise. Users will __not__ be able to perform any CRUD actions on tasks/events that do not belong to them.

- `update/read` task status
- `create/read/update` task/event titles and descriptions
- `create/read/update` task estimated completion times
- `create/read/update/delete` task due dates
- `create/read/update/delete` tasks parent/child relationships
- `create/read/update/delete` task/event recurring settings
- `create/read/update/delete` task/event tags
- `create/read/update` event time frames

#### Reading Specifics
Users can read tasks/events by providing a time frame and/or a tag(s).

Examples of what these commands might look like:
- `todo get` # returns all future events and uncompleted tasks
- `todo get --time tomorrow` # returns all tasks/events scheduled for tomorrow
- `todo get --type event --time next-week` # returns all events scheduled for next week, mon-sun
- `todo get --tag health` # returns all uncompleted tasks and upcoming events tagged with health
- `todo get --recurring` # returns all recurring tasks and their next scheduled time
- `todo get --recurring --tag gym,cats --tag-exclude daily` returns all recurring tasks tagged as gym or cats and not tagged as daily
- `todo get --tag cleaning&daily` returns all uncompleted tasks tagged as cleaning and daily

#### Settings & Defaults
Users will be able to adjust settings that influence how todo suggestions are made and how read request responses are formed. Users will be able to set default values for certain task/event properties.

## Detailed Overview

### Authentication
Passwords will be hashed and salted with a modern algorithm.

### Todo Server

### Database

### CLI 