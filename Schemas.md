## Schemas
Defining schemas here as proto messages.

### Task
```
message Type {
    string id
    string userid
    string title
    string description
    Status status
    repeated string tags
        # parents are tasks that have to be done before this task
    repeated Task parents
        # due_date is represented as a timestamp
    string due_date
    RecurringRule recurring_rule
}
```

### Event
```
message Event {
    string id
    string userid
    string title
    string description
    repeated string tags
      # start_time is represented as a timestamp
    string start_time
      # end_time is represented as a timestamp
    string end_time
    RecurringRule recurring_rule
}
```

### RecurringRule
```
messsage RecurringRule {
    int frequency
    FrequencyType frequency_type
    string day_of_week
    int day_of_month
    int week_of_month
    string end_date
}
```

### FrequencyType
```
enum FrequencyType {
    DAY
    WEEK
    MONTH
    YEAR
}
```

### Status
```
enum Status {
    COMPLETE
    INCOMPLETE
}
```

### User
```
message User {
    string id
    string first_name
    string last_name
    string email_address
    Settings settings
}
```

### Settings
```
message Settings {
    string first_day_of_week
    int default_estimated_task_time_seconds
    repeated string tags_used
    
}
```