# Getting Started

**To begin watching** follow these steps:

1. Create a **`subscriptions.json` file** in the `/watcher` container directory.
2. Use the [**subscriptions.json generator**](https://www.online-python.com/5w9JMmfQid) to get a **custom JSON string** and **paste it into** `subscriptions.json`.
3. ***(Optional)*** Create a **`webhooks.json` file** in the `/watcher` container directory.
4. ***(Optional)*** Use the [**webhooks.json generator**](https://www.online-python.com/tmoXYrqd6A) to get a **custom JSON string** and **paste it into** `webhooks.json`.
5. Start the watcher.

> **Important Notes**
> 
> * Any JSON file that is missing from the `/watcher` container directory will be generated at startup.
> * The watcher will need to be restarted **after making any changes** to a JSON file.
> * If the generator links break, the scripts can be found in the `/utils` directory.

# Triggering Download

When the watcher searches for new torrents, the **subscriptions are checked sequentially**, and only reads the latest torrents **since the last search**.

Each **torrent title** is compared to **every `watchlist` entry within a subscription** and will download a torrent file if **one of the following** conditions are met:

* When a `tag` value finds a match and there are **no** `regex` patterns.
* When a `regex` pattern finds a match and there are **no** `tag` values.
* When **both** a `tag` value and a `regex` pattern finds a match.

**In any case**, if a **`exclude_regex` pattern** finds a match, the torrent file **will not be downloaded**.

> See the [***subscriptions.json* section**](https://github.com/resort-io/nyaa-watcher/blob/main/SETUP.md#subscriptionsjson) in the setup documentation for more information on `watchlist` values.


# Supported Domains

Text.