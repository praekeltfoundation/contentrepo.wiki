# Understanding the V3 API

The API is implemented on top of Wagtail's API, [documentation can be found here](https://docs.wagtail.org/en/latest/advanced_topics/api/v2/usage.html)

The V3 API was developed to clean up and simlify the API, add support the new Standalone Whatsapp Templates functionality, while keeping the [V2 API](Understanding-the-API.md) functioning as normal in parallel.

For now, the V3 API only supports the `/pages/` and the new `/whatsapptemplates/` endpoints.

You can view the V3 API Endpoint documentation by going to this URL (relative to any CMS instance)  `/api/schema/swagger-ui/` and looking at the "v3 API" tagged endpoints at the bottom of the page

## Core Changes
- Remove uneccessary fields and complicated structures
- Use Slugs instead of IDs
- Rename fields or parameters or data structures to better reflect their purpose


### QA / Return Drafts

In the V2 API there is an undocumented `?qa=<true-or-false>`parameter on some of the endpoints, that was used by our internal team to check unpublished content on live sites, to make sure it displays correctly before publishing that content item.  Essentially, if `qa` was set to `True`, we would return the latest revision of that content item, regardless of whether it was published or still in draft.

This parameter as now been renamed to `?return-drafts=<true-or-false>`, as this better reflects its function.

### Platforms are now Channels
The five channels currently supported by the content repo are **Web**, **Whatsapp**, **Viber**,  **Messenger** and **SMS**. The API only returns results for one channel at a time depending on which channel is requested.

The channels can be conceptually grouped as follows:
|Name|Description|
|----|-----------|
|web|The default channel.  Uses the `Page` object for things like `title`, `subtitle` etc|
|whatsapp|The most used channel at this point.  The CMS support for this channel is more advanced, with support for things like Standalone Whatsapp Templates, Buttons, Example Values, Images, Media, etc|
|generics|These are channels that we have basic support for in the CMS, with no additional advanced functionality at this stage.  These include `viber`,`messenger`, `ussd` and `sms`

### Channel Filtering

In the V2 API, channel filtering is handled by multiple channel-named parameters with a Boolean argument, for example `?whatsapp=True`, `?viber=True` etc.  
In V3 it is now done via a single `channel` parameter, which takes a single `channel-name` argument, for example `?channel=whatsapp`, `?channel=viber`

In order to retrieve content for a specific channel, you can use the `channel` query parameter at any of the V3 page endpoints, for example:

- `/api/v3/pages/?channel=<channel-name>` some test
- `/api/v3/pages/<page-id>/?channel=<channel-name>`
- `/api/v3/pages/<page-slug>/?channel=<channel-name>`

# Standalone Whatsapp Templates

We have added functionality for standalone templates. This allowed us to build much more sophisticated support for templates into the CMS (e.g. variables and approval status indicators). It also simplifies the design of the ContentPages, therefore making the application more extensible and easier to maintain. 

## Query Parameters
|Name|Description|
|----|-----------|
|return_drafts|If `True`, returns the latest revisions of the content requested, whether it is published or still in draft. Defaults to `False`.|
|channel|Returns the channel specific content. If not specified, returns the `web` content|
|slug|Search for a full or partial match of the slug|
|return_drafts|If `True`, returns the latest revisions of the content requested, whether it is published or still in draft.   Defaults to `False`.|
|search(deprecated)| This parameter was supported by earlier versions of the API, but has been deprecated going forward, in favour of searching via specific fields like `slug` or `title`







<!-- 
## Content Pages Filtering

`/api/v2/pages/?tag=relationships` will give all the articles that have been tagged for relationships

More information about fetching content from the API can be seen [here](https://docs.wagtail.io/en/stable/advanced_topics/api/v2/usage.html)

## Content page fields
All content pages have the following fields:
|Name|Description|
|----|-----------|
|slug|This, together with the locale, form the unique identifier for this page|
|detail_url|The API URL for this page's details|
|locale|The language code for the locale of this page|
|title|xxxxThe title of the content to display to the user. This changes depending on the channel|
|subtitle|xxxxThe subtitle to display to the user. This is only present for the web channel type|
|messages|xxxxThe body of the content to show to the user. This differs depending on the channel type|
|tags|The tags of the content page, as strings in an array. Used to organise and classify pages|
|triggers|The keywords that should trigger this content page, as strings in an array|
|has_children|The keywords that should trigger this content page, as strings in an array|
|related_pages|A list of pages that are related to this one| -->

### Generic Message fields
These are the fields that fall under the `messages` field.
|Name|Description|
|----|-----------|
|text|The text content of the message|

### Whatsapp Message Specific fields
|Name|Description|
|----|-----------|
|type|The type of message object|
|image|The integer ID of the image linked to this message, else `null`|
|media|The integer ID of the media linked to this message, else `null`|
|document|The integer ID of the document linked to this message, else `null`|
|buttons|A list of Button objects representing.|
|buttonsType|somestuff|
|text.value.buttons.type|
|text.value.buttons.value|The value of the button. Contains `title`, the button's title. For go_to_page, there's a `page` field, whose value is an integer page ID. For go_to_form, there's a `form` field, whose value is an integer form ID.`|


### Button fields
|Name|Description|
|----|-----------|
|type|The type of button. Can be `next_message`, `go_to_page`, or `go_to_form`|
|title|The button's title |
|slug|The slug of the page being linked to|

### Whatsapp Template Specific fields
|Name|Description|
|----|-----------|
|example_values|xxx|
|category|xxx|
|submission_name|xxx|
|submission_status|xxx|
|submission_result|xxx|

#### All Messages

### Template Messages
<!-- 
|text.value.footer|A string containing the message footer|
|text.value.list_items|(deprecated)A list of objects representing list items. Each object has a `value`, which is the text for the list item. See `list_items_v2` for the full list item values.|
|text.value.list_title|The title of the list, used for the button that opens the list|
|text.value.next_prompt|(deprecated)The text for the button that goes to the next message. Rather use `buttons` here|
|text.value.example_values|For template messages, a list of examples for the variables|
|text.value.variation_messages|A list of variations for this message. Each variation contains `profile_field` and `value`, which determines what the value of the contact's profile field should be for this variation to apply, and `message`, which is the text that should be used if the variation condition applies|
|text.value.list_items_v2|An array of objects representing the list items. Same format as `buttons`|
|revision|The integer ID for the revision of this content page|
|is_whatsapp_template|A boolean that represents whether this is a whatsapp template or not|
|whatsapp_template_name|If this is a whatsapp template, the name that was used to submit this to the Meta API|
|whatsapp_template_category|If this is a whatsapp template, the category that this was submitted under to the Meta API| -->
<!-- 
|message|Which number this is. Only one message is shown per request, and the `message` query parameter controls which one|
|next_message|The message number for the next message, if there is one, else `null`|
|previous_message|The message number for the previous message, if there is one, else `null`|
|total_messages|The total number of WhatsApp messages present in this content page| 



-->








