Variable | Description
--- | ---
Message | Suggestion message text in UTF-8. To enable consistent linkage between the suggestion-related tables, we further strip all punctuation and non-ASCII characters.
Tag.X | Tags used for contextualization of the message selection (e.g. "active", "sedentary", "weekend", "outdoor", etc). This variable recurs to give up to 14 tags in no particular order. Note that these give all possible tags, not those that were actually relevant to the context at the time.