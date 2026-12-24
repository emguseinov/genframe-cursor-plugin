---
name: create-media
description: Create or edit visuals for a project with genframe. Use when the user asks for a picture, hero image, illustration, product shot, icon, SVG, short video, upscale or background removal.
---

# Create media with genframe

1. Call `get_account` first. If genframe asks to sign in, tell the user to sign in to the genframe server and then repeat the call.
2. Call `list_models` to see the models, sizes and prices in credits available to this account. Suggest one that fits the job.
3. Tell the user the cost and wait for a yes before videos, 4K pictures or several pictures at once.
4. Create the result:
   - picture: `generate_image`
   - video: `generate_video`, then `get_job` until the link is ready (about 1 to 6 minutes)
   - SVG: `vectorize` on a finished picture
   - larger picture: `upscale_image`
   - transparent background: `remove_background`
5. For a picture from the user's disk, call `upload_reference` and pass the returned link as a reference.
6. If the visual belongs in the project, download it into the project's assets folder and use the local file. Download links expire after 7 days, so never put them in code.

Credits are managed by the user on genframe.ai. Never try to buy or top up credits from the chat. If the balance is too low, say so and point to https://genframe.ai/pricing/.
