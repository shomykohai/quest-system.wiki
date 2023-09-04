# QuestSystem API

## `QuestSystem`

### Description

The `QuestSystem` class is the main entrypoint to the Quest API.<br>
It handles all the [quest pools] and also provide helpers to add more pools or manage your quest resource.<br>

### Properties

| Name           | Type        | Description |
| ---------------| ------------| ------------| 
| `available`    | [AvailableQuestPool]()| Reference to the default "available pool" |
| `active`    | [ActiveQuestPool]()| Reference to the default "active pool" |
| `completed`    | [CompletedQuestPool]()| Reference to the default "completed pool" |

### Methods

| Name | Return Type |
| ---- | ----------- |
| [`start_quest`]() | [Quest]() |





 