# Web Hadamu

Websites · Apps · සිංහල Chatbots — demo video library.

Add a video: put the mp4 in `videos/`, a poster jpg in `posters/`, and an entry in `videos.json`.

Add a post: put the images in `posts/` and an entry in `posts.json` (date, optional time, topic, kind, title, caption, images, posted links).
Videos and posts are shown in separate sections. `posted.<platform>.time` (HH:MM) is optional and shown next to the date.

Share page (`share.html`, not linked from the site): reads `schedule.json` and the media in `queue/`. Each platform button copies the caption and opens the phone's share sheet with the files; once shared it is marked with the date/time (saved to `schedule.json` through the GitHub token from the admin page, or on that device only without one).
