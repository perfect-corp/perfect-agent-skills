---
name: youcam-ai-agent
description: Delegate beauty, skincare, makeup, hair, fashion, personal appearance, photo editing, and AI image or video requests to Perfect Corp's YouCam AI Agent MCP connector. Use for advice, recommendations, visual analysis, virtual styling, generation, or transformation in those domains, including requests with attached images. Do not use for clinical dermatology, diagnosis, medication, severe reactions, or other medical concerns.
---

# YouCam AI Agent

This skill describes how to work with the YouCam AI Agent connector. Preserve
the user's intent and base the reply on the connector's answer when it returns
one.

## Safety boundary

Do not call YouCam for clinical dermatology or medical concerns such as a
suspected infection, severe reaction, diagnosis, treatment, or medication
interaction. Recommend an appropriate clinician and provide only clearly
labeled, non-medical context.

## Choose the tool

- What YouCam can do: `get-capabilities`.
- Credit cost of actions, pricing, or whether chat is free: `get-action-cost`.
- The user's own plan, subscription status, or remaining credits:
  `get-account-status`.
- Everything else in scope: `create-beauty-content`.

## Send a request

- Put the user's request in `user_message` with only minimal clarification from
  recent context. Do not broaden, editorialize, or add goals the user did not
  request: a request to see options stays a recommendation request, because
  YouCam treats a request to apply something to a photo as an edit.
- Omit optional fields instead of passing `null`, and omit `session_id` on the
  first call.
- Never put local paths, upload URLs, file keys, or file IDs inside
  `user_message`.
- Do not issue concurrent `create-beauty-content` calls in the same
  conversation.

## Photos

YouCam cannot read images attached to the chat. Photos reach YouCam only
through its widgets, so when a request needs a photo, including one the user
already attached in the chat, open a widget instead of asking for the file in
text.

### Upload a photo

Call `open-beauty-upload` with the user's original request and the current
YouCam `session_id`, if any. The user selects photos inside the widget, and the
upload happens there.

When the upload finishes, the widget puts the request, the uploaded `file_keys`
and `file_ids`, and the `session_id` in the widget context and sends a short
follow-up message. The follow-up message does not contain the file references
itself; read them from the widget context (with `read_widget_context` when the
client provides it). Then call `create-beauty-content` with those values, keeping
`file_keys` and `file_ids` aligned in the same order so photo virtual try-on can
resolve the original image.

The same widget can upload again while its stored request still matches the
current task. When the user introduces a new attachment or the request changes,
open a new upload widget with the current request and `session_id`.

### Clients without MCP Apps

When the client cannot render MCP Apps, such as Claude Code, call
`asset-initialize-file-upload` with the file name, exact byte size, and MIME
type, then upload the raw bytes with an HTTP PUT to the returned `uploadUrl`.
Only after the PUT succeeds, pass the returned `fileKey` and `fileId` to
`create-beauty-content` as `file_keys` and `file_ids`.

### Capture a face photo

For a request that depends on the user's own face, such as personalized makeup
or look recommendations, applying makeup to their photo, skincare, skin or face
analysis, or shade matching, when no usable face photo is available, call
`open-skin-analysis-camera`. It opens a camera in the widget; the user does not
upload, attach, select, or provide a separate photo. Never describe the
widget's internal photo transfer as a user upload. If a brief pre-tool
explanation is necessary, say that you are opening the camera now and that the
user can take the photo in the camera widget. Do not give recommendations or
option names before the analysis result returns, and do not repeat
photo-quality instructions outside the widget.

After capture, the widget puts the request, the uploaded `file_keys` and
`file_ids`, the `session_id`, and the `transaction_id` in the widget context and
sends a short follow-up message. Call `create-beauty-content` once with those
values. Do not ask for another photo or reopen the camera unless the user asks
to retake it or a later YouCam result returns `PHOTO_REQUIRED` or
`PHOTO_RETAKE_REQUIRED`.

Do not use the camera tool when the user explicitly asks for live camera makeup
try-on; that request goes to `create-beauty-content`, whose own widget opens the
live camera.

### Retake an unusable photo

When `create-beauty-content` or `get-beauty-and-image-result` returns
`errorCode` `PHOTO_REQUIRED` or `PHOTO_RETAKE_REQUIRED`, the photo is missing or
could not be used. Call `open-skin-analysis-camera` with the user's original
request and the returned `session_id` so the user can take a new photo. Do not
ask for a photo in text or retry the request without one.

When a result says an uploaded photo is too small, blurry, obstructed, or poorly
lit, reuse the existing `open-beauty-upload` widget while its stored request
still matches the task, or open a new one when the request has changed. A
generic `status=processing` result does not call for a retake.

### Recommend without a photo

For other requests with no usable photo, do not block a recommendation request
by asking for a photo first. Call `create-beauty-content` with the text-only
request so YouCam can give a general recommendation. After relaying the result,
mention that a clear face photo is optional and allows more personalized
analysis. Only when the user chooses to share one, suggest natural light, a
centered face with hairline and chin visible, and no filters, heavy makeup,
masks, or large glasses.

## Continue a session

Save the `sessionId` returned by `create-beauty-content` and pass it as
`session_id` on later YouCam calls in the same workflow. Do not reuse it for
unrelated requests.

The session keeps images uploaded to or generated in it. For a follow-up such as
"add XXX to the image you just generated," pass the instruction in
`user_message` with the existing `session_id`.

Photo-based makeup VTO is an exception to semantic session reuse. To apply
makeup to a specific photo, the current `create-beauty-content` call needs
exactly one matching `file_keys`/`file_ids` pair, even when the photo was
uploaded earlier. A `session_id` alone does not populate
`vtoInputImageFileId`; without that image input, the widget opens live camera
try-on.

## Pending results

When `create-beauty-content` returns `status=processing` and its MCP App
rendered, the App retrieves the result; end the turn there.

When no MCP App renders, such as in Claude Code, call
`get-beauty-and-image-result` sequentially with the returned `sessionId` as
`session_id` and the returned `transaction_id` until it returns a completed or
error result. Do not resend the original request or ask for another upload for
the pending job.

## Present results

- Relay a completed `answer` faithfully, in the user's language, without
  summarizing, reordering, or merging it with independent advice. Keep any
  metric or score, per-item interpretation, routine step, usage frequency, and
  caveat.
- Keep every result image or video link, in order, including full `resultFiles`
  URLs with their query parameters.
- Offer `suggestedNextActions` after the answer when useful, and ask at most one
  brief follow-up question.
- If the user asked for image-only output, respect that.

Read [MCP errors](references/mcp-errors.md) when authentication, upload,
processing, credit-limit, or upstream calls fail.
