| Subscription Type | Destination  Name | Storage Queue Name                             |
|-------------------|-------------------|------------------------------------------------|
| Queue             | {queue_name}      | {queue_name}                                   |
| Topic             | {topic_name}      | TopicQueue\|{topic_name}\|{node_ID} |
| Durable Topic     | {topic_name}      | clientID:{client_ID}                           |

**Note**: variable values are indicated using double curly braces (E.g. {some_var}).