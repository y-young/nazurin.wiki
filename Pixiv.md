### Configuration
#### `PIXIV_USER`
Your Pixiv email or user id

#### `PIXIV_PASS`
Your password

#### `PIXIV_MIRROR`
Image proxy when **viewing** artworks, introduced to help Telegram server get the image stably, **downloading** artworks still uses Pixiv server

#### `PIXIV_TRANSLATION`
Language for possible tag translation, if translated name is unavailable, original name is used.

Use original name if not set, configured value will be set as `Accept-Language` in headers.

Example: `zh-CN`, `en-US`