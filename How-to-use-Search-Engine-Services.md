### `buildfire.searchEngine`

This is a built in API that allows your control or widget to access search engine services.
This service requires you to include buildfire/services/searchEngine/searchEngine.js with your plugin.

### **Methods**

#### `buildfire.searchEngine.insert(options,callback)`
  * options: object
    * `linkedUser`: boolean (optional), This will make the data linked to the current logged user, which means it will be private.
    * `tag`: string (required), A unique key for your data, this is important for categorizing your data.
    * `title`: string (required), title for your data, this will be searchable by our search engine.
    * `description`: string (optional), description for your data, this will be searchable by our search engine.
    * `keywords`: string (optional), any keywords related to your data, this will be searchable by our search engine.
    * `image_url`: image url (optional), this will be searchable by our search engine.
    * `data`: object (optional), you can add whatever you want here, this won't be searchable by our search engine.

  * `callback(err, data)`: callback function after the data is saved. Data contains an id property, which is the id of the newly saved data.

#### `buildfire.searchEngine.update(options,callback)`
  * options: object
    * `id`: string (required), An id for your document to update it. 
    * `linkedUser`: boolean (optional), This will make the data linked to the current logged user, which means it will be private.
    * `tag`: string (required), A unique key for your data, this is important for categorizing your data.
    * `title`: string (required), title for your data, this will be searchable by our search engine.
    * `description`: string (optional), description for your data, this will be searchable by our search engine.
    * `keywords`: string (optional), any keywords related to your data, this will be searchable by our search engine.
    * `image_url`: image url (optional), this will be searchable by our search engine.
    * `data`: object (optional), you can add whatever you want here, this won't be searchable by our search engine.

  * `callback(err, data)`: callback function after the data is saved. Data contains an _id property, which is the id of the newly saved data.

#### `buildfire.searchEngine.search(options,callback)`
  * options: object
    * `search_text`: string (required), Your search text.
    * `linkedUser`: string (optional), If true this will return all public data and the data added by the current logged user.
    * `page_index`: string (optional, default: 0), Index of returned page.
    * `page_size`: string (optional, default: 10), Size of data returned per page size.
    * `pre_highlight_tag`: string (optional), Use in conjunction with post_tags to define the HTML tags to use for the highlighted text.
    * `post_highlight_tag`: string (optional), Use in conjunction with pre_tags to define the HTML tags to use for the highlighted text.

  * `callback(err, data)`: callback function. Data contains the result for your search.

#### `buildfire.searchEngine.feeds.insert(options,callback)`
  * options: object
    * `tag`: string (required), A unique key for your data, this is important for categorizing your data.
    * `title`: string (required), title for your feed.
    * `description`: string (optional), description for your feed.
    * `feed_type`: string (required), type for your feed, available types:
       * **rss**
    * `feed_config (object, required)`:
        * `url`: feed url (required)
    * `feed_item_config (object, required)`:
        * `unique_key (string, required)`: the unique key for each item returned from rss service.
        * `title_key (string, required)`: the title key for each item returned from rss service.
        * `description_key (string, optional)`: the description key for each item returned from rss service.
        * `url_key (string, optional)`: the url key for each item returned from rss service.
        * `publish_date_key (string, optional)`: the publish date key for each item returned from rss service.
        * `image_url_key (string, optional)`: the image url for each item returned from rss service.

  * `callback(err, data)`: callback function. Data will return true if feed has been attached.

#### `buildfire.searchEngine.feeds.delete(options,callback)`
  * options: object
    * `tag`: string (required), A unique key for your data, this is important for categorizing your data. 
    * `feed_id`: string (required), feed id that will be return from **feeds.list method**.
    * `remove_feed_data`: boolean (optional)`: if true, this will remove all feed data inside the app that's related to this feed.

  * `callback(err, data)`: callback function. Data will return true if the feed has been detached.

#### `buildfire.searchEngine.feeds.get(options,callback)`
  * options: object
    * `tag`: string (required), A unique key for your data, this is important for categorizing your data. 
    * `feed_type`: string (required), type for your feed, available types:
       * **rss**

  * `callback(err, data)`: callback function. Data will return all the attached feeds related to the specified **tag & type**.
