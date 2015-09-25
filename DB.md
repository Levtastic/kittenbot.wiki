# DB

The DB module attaches itself directly to the bot object to allow all modules access to its functions, and handles the storing and retrieving of information.

## Functions

#### **get(key_filter, value_filter = '', default_value = '')**

Used to retrieve a single value from the database. Returns a `string` value.

#### **get_all(key_filter, value_filter = '', default_value = [])**

Used to retrieve all values from the database that match. Returns a `list`.

#### **get_key_value(key_filter, value_filter = '', default_value = '')**

Used to retrieve a single value from the database. Returns a `(key, value)` tuple.

#### **get_random(key_filter, default_value = '', channel = '_')**

Retrieves a single random result from the available matches. Will not return the same result twice in a row for the same `channel`.

#### **get_reply(message, message_type_code, default_value = '', channel = '_')**

Retrieves a single random reply from the available matches. Will not return the same result twice in a row for the same `channel`. Uses the `levenshtein_threshhold` value from the database to handle typos, and uses a complex sorting method to match messages against the `~`, `-`, `*` message matching rules.

#### **list(results_per_page, page_number, search_string, key_filter = '', messages_only = True, default_value = [])**

Retrieves paginated values based on a user search. Returns a `list`

#### **list_keys()**

Retrieves all non-message-trigger database keys as a `list`

#### **check_exists(key_filter, value_filter = '')**

Returns the number of items in the database that match the filters

#### **set(key, value, value_filter = '')**

Overwrites all entries for a key with the value provided. Returns a `bool` representing success.

#### **add(self, key, value)**

Adds a new value to the database. Returns a `bool` representing success. Will fail if the key/value combination already exists in the database.

#### **delete(self, key_filter, value_filter = '', override_check = False)**

Deletes a value from the database. Returns a `bool` representing success. Will fail if it matches more than 1 record, unless `override_check` is set to `True`

#### **sql(self, connection, reply_target, command)**

Executes arbitrary SQL on the database. If the statement returns results, will send the table definition and results to `reply_target` using `connection`. Returns a `bool` representing success
