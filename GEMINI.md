# PostWire

PostWire publishes and schedules posts to the social accounts the user connected at postwire.io.

- The first call signs in with OAuth in the browser; no API key to paste.
- Before a batch of scheduled posts, or when a post failed, run `check_connections`: it signs in to each connected account on its own network and returns what is broken and the one thing to do about it.
- Before scheduling an important post, run `forecast_post` with the platform, text, format and time: it compares the plan with the account's own measured posts and suggests the change that did better (often the time slot). Pass on its sentence as it is, including that it is not a promise.
- A network's "OK" is not proof the post is public. PostWire reads each post back from the network (10 min, 1 h, 6 h, 24 h, 72 h); `get_post_status` returns that verification (live, processing, not_public, gone).
- TikTok, YouTube and Instagram need a photo or video. A local file does not reach PostWire: `create_upload_link` gives a page to upload it, then `get_uploaded_file` returns its URL.
- Show the user the text before publishing; results carry `message_for_user`, one sentence that can be passed on as it is.
