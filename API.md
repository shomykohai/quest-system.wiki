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
| [**start_quest**]()**(quest:** [Quest](#quest)**)** | [Quest]() |
| [**complete_quest**]()**(quest:** [Quest]()**)** | [Quest]() |
| [**mark_quest_as_available**]()**(quest:** [Quest]()**)** | **void** |
| [**get_available_quests**]()**()** | [Array](https://docs.godotengine.org/en/stable/classes/class_array.html)**[**[Quest]()**]** |
| [**get_active_quests**]()**()** | [Array](https://docs.godotengine.org/en/stable/classes/class_array.html)**[**[Quest]()**]** |
| [**is_quest_available**]()**(quest:** [Quest]()**)** | [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) |
| [**is_quest_active**]()**(quest:** [Quest]()**)** | [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) |
| [**is_quest_completed**]()**(quest:** [Quest]()**)** | [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) |
| [**call_quest_method**]()**(quest_id:** [int](https://docs.godotengine.org/en/stable/classes/class_int.html), **method:** [String](https://docs.godotengine.org/en/stable/classes/class_string.html),  **args:** [Array](https://docs.godotengine.org/en/stable/classes/class_array.html)**)** | **void** |
| [**add_new_pool**]()**(pool_path:** [String](https://docs.godotengine.org/en/stable/classes/class_string.html), **pool_path:** [String](https://docs.godotengine.org/en/stable/classes/class_string.html)**)** | **void** |
| [**move_quest_to_pool**]()**(quest:** [Quest](), **old_pool:** [String](https://docs.godotengine.org/en/stable/classes/class_string.html), **new_pool:** [String](https://docs.godotengine.org/en/stable/classes/class_string.html)**)** | [Quest]() |
| [**quests_as_dict**]()**()** | [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) |
| [**dict_to_quests**]()**(dict:** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), **quests:** [Array](https://docs.godotengine.org/en/stable/classes/class_array.html)**[**[Quest]()**])** | **void** |
| [**serialize_quests**]()**(pool:** [String](https://docs.godotengine.org/en/stable/classes/class_string.html)**)** | [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) |


--------------
**start_quest**


--------------

## `Quest`