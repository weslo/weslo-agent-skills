---
name: figma-use
description: Read before reading or changing a Figma file from an agent session through the Figma MCP (`use_figma`, `upload_assets`, `get_screenshot`). Covers checking access; loading Figma's own API skills and opening a file session; which tool does what; building pages that a later agent can update in place, with named layers as keys; screenshots as content; uploading images in bulk; fonts; checking the result with numbers and then a preview; and saving a version. Use it before the first Figma call of a session. The Plugin API itself is documented by Figma's own `figma-use` skill, served by the MCP, which this one tells you when to load.
---

# Using Figma from an agent session

How to drive Figma reliably through its MCP. Figma's server ships its own skills, one of them also called `figma-use`: they are the reference for the Plugin API, and this skill is the discipline around them. Project specifics, such as which file and page to change and what belongs on them, live in the project's own guidance or skills, which win where the two disagree.

## Starting
1. **Check access** with `whoami`. If it fails or the Figma tools are missing, ask the user to sign in to the Figma connector. It also shows their plan and seat; a view-only seat can't write.
2. **Load the tools in one search:** `use_figma`, `upload_assets`, `get_screenshot`, `get_metadata`, `create_session` and `save_file_version`.
3. **Open a file session** with `create_session`, once per task, and pass its `sessionId` to every later call.
4. **Load Figma's own skills** before the first `use_figma`:
   - its `figma-use` for any call, listed as `figma:figma-use` or served as `skill://figma/figma-use/SKILL.md`;
   - its `figma-generate-design` as well, before changing anything visible.

   Name the ones you loaded in `skillNames`, with the `resource:` prefix when they came from the MCP.
5. **Read before writing.** List the pages and the target page's top-level layers. A script that expects an empty page, or a certain layer, checks for it and returns without changing anything when it isn't so. Leave layers you don't own alone.

The file key is in the URL: `figma.com/design/<fileKey>/…`. A `node-id=1-2` there is node `1:2` in the API.

## Which tool
| Job | Tool |
|---|---|
| Read or change layers, text, layout, page names | `use_figma` |
| Put PNGs or JPEGs into frames | `upload_assets`, then a POST per file |
| See the result | `get_screenshot` |
| Mark a restore point in the version history | `save_file_version` |

`use_figma` can't fetch an image from a URL, and its whole request is limited to 100 KiB, so images never go through it.

## Build it so it can be updated
A page that agents keep current is updated far more often than it is built.
- **Layer names are the keys.** Name each layer a later run must find by role and a short stable key, such as `step/login` and `shot/login`. Don't number them, since inserting one would rename the rest. Figma doesn't keep names unique, so a script looks a layer up by name and stops unless exactly one matches.
- **Change in place.** Replace a frame's image or a text's characters rather than deleting and recreating the layer. The node keeps its ID, so links to it keep working.
- **Add by cloning.** Clone a sibling and change its name, text and image. The new one matches without anyone restating sizes and colors.
- **Auto layout everywhere.** Rows and columns then make room for an added or longer item by themselves.
- **Keep each fact in one place on the page.** A date or version repeated in a title and a subtitle goes stale in one of them.
- **Return what you touched:** IDs, counts and sizes. No state survives between calls, so later calls take IDs from earlier results.

## Screenshots as content
Figma's `figma-generate-design` forbids delivering a screenshot of an interface, and wants it rebuilt as editable layers. That rule is for requests to design or recreate a screen. When the user asks for a board of screenshots, screenshots are the content: put them in frames as image fills, and keep the titles, captions, arrows and layout as real layers.

Use plain frames for the image slots, not component instances. `upload_assets` accepts only plain node IDs (`12:34`), and a layer inside an instance has a longer one (`I12:34;5:6`).

## Uploading images
1. Create the frames first, named and sized, and keep their IDs.
2. Call `upload_assets` with `count` and `nodeIds` in the same order. It returns one URL per frame, at most 60 a call.
3. POST each file to its URL as raw bytes with the right `Content-Type`:
   ```bash
   curl -sS -X POST -H "Content-Type: image/png" --data-binary @shot.png "<submitUrl>"
   ```
   Raw bytes leave the frame's name alone. Figma documents that a multipart upload uses the file's name as the layer name, which would overwrite a key.
4. Check `placedOnNodeId` in every reply. It is the proof that the image landed on the frame you meant.

- **A URL works once, for 10 minutes.** Ask for URLs when the files are ready. A second POST fails with "Upload has already been submitted"; ask for a new URL to retry.
- **Send several at a time.** Six in parallel has been reliable.
- **Limits:** 10 MB a file. A 1920×1080 PNG is usually under 2 MB and needs no shrinking.

## Text and fonts
- **Check a font before using it:** filter `figma.listAvailableFontsAsync()` by family and copy the style name exactly (`Semi Bold`, not `SemiBold`).
- **Load every family and style** a text uses before changing it, including changing only its characters.
- **Wrapping text** needs `textAutoResize = 'HEIGHT'` and a fixed width.
- **Size text for the zoom it is read at.** On a wide board people zoom out, so captions under a 960 px screenshot need about 28 px.

## Checking the result
1. **Numbers first,** in one read-only `use_figma` call: how many layers of each kind, any frame without an image fill, how many distinct image hashes (fewer than expected means the same image went to two frames), the font families in use, and any text narrower than 20 px, which has collapsed.
2. **Then look once** at the whole thing with `get_screenshot`. It returns a short-lived URL to download with `curl -f -L`.
   - `maxDimension` defaults to 1024, which makes a large board unreadable. About 3800 shows whether each image is in the right place.
   - To read detail, screenshot one row or frame by its node ID. Cropping the big image is no substitute: macOS `sips --cropOffset` returned the wrong region.
3. **Look again only after a visible fix.**

## Finishing
- **Rename or stamp last.** If a title states what the page was built from, change it only once everything on the page matches.
- **Save a version** with `save_file_version`, titled with what the page now shows. Save one before a large change to a page that already has content, too.
- **After an error,** read `safeToRetryWithoutCanvasRead` in the reply. When it is false, read the page before retrying, because part of the script may have run.

## Keep this skill current
Whoever uses this skill also maintains it. When you finish a task that used it:
- **Recommend improvements** to the user: a step that was missing, a trap that cost time, a limit that has changed.
- **Point out what is stale or wrong,** and recommend removing it. Figma's MCP changes often, so check tool names, limits and the rules quoted from Figma's own skills against what the tools say now.
- **Cut as well as add.** Drop anything Figma's own skills now cover, and anything that wouldn't change what an agent does.
- **Keep it general.** Files, pages and conventions of one project belong in that project's guidance.
