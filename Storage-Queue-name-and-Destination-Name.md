| Subscription Type | Destination  Name | Storage Queue Name                             | Target Queue Name |
|-------------------|-------------------|------------------------------------------------|-------------------|
| Queue             | {queue_name}      | {queue_name}                                   | {queue_name}      |
| Topic             | {topic_name}      | TopicQueue\|{topic_name}\|{node_ID}            | tmp_127_0_0_1_53030_1 |
| Durable Topic     | {topic_name}      | clientID:{client_ID}                           | clientID:{client_ID}   |

**Note**: variable values are indicated using double curly braces (E.g. {some_var}).