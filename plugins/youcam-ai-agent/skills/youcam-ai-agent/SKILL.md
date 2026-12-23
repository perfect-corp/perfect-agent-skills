---
name: youcam-ai-agent
description: Handle YouCam requests about makeup, hair color, and skin or face analysis. Use YouCam tools for makeup virtual try-on, makeup looks, and makeup or hair-color advice. For skin or face analysis and skincare requests, load this skill to explain the unsupported scope without calling a YouCam tool or asking for a photo.
---

# YouCam AI Agent

This skill describes how to work with the YouCam AI Agent connector. Preserve
the user's intent and base the reply on the connector's answer when it returns
one.

## Safety boundary

On Claude, skin or face analysis and skincare are outside this connector's
supported scope. For requests such as 「分析我的皮膚狀況」, do not call any YouCam
tool, including `open-skin-analysis-camera` or `get-capabilities`. Briefly
decline in the user's language, explain that this connector supports only
makeup and hair color, and offer makeup or hair-color try-on or makeup
suggestions. Apply this scope check before the photo rules below.
For 「分析我的皮膚狀況」, a suitable reply is: 「目前 YouCam 只支援妝容與髮色，無法分析皮膚狀況。你可以試妝，或請我推薦一般妝容。」
Do not invite a skin photo, offer skin observations, or give skincare advice for
this unsupported request.
Using a face photo to choose makeup is supported; a request such as
「依我的臉型推薦眼妝」 asks for makeup advice based on the user's face, not a
standalone face analysis. Follow the camera flow below for that request.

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

### Try on without a photo

When the user asks to try a makeup item, a complete Look, or a hair color, such
as 「幫我試粉底」, 「幫我試唇彩」, 「幫我試黑茶色髮色」 or 「幫我試一個韓系整體妝容」,
and the current YouCam session has no usable face photo, call
`create-beauty-content` with the original text and no photo fields. The first
result is a try-on card where the user chooses Try-on Live or adds a photo. Do
not open `open-skin-analysis-camera` or `open-beauty-upload` before showing that
card. Asking to try something is not a request to use the user's own photo, and
trying foundation is not shade matching.

When the user names two or more makeup or hair-color options to try or compare,
such as 「我想試冷棕色和灰棕色的髮色」, the card should contain exactly the
requested options in the user's language.

After the user picks an option and asks to apply it to a photo, the App's Apply
flow can open the camera when no usable photo is available.

### Capture a face photo

For an in-scope request that depends on the user's own face, such as
personalized makeup or look recommendations (what suits the user, or what fits
the user's face or eye shape), a request to apply makeup or hair color to the
user's own photo or selfie, or shade matching (finding the foundation shade that
suits the user), when no usable face photo is available, call
`open-skin-analysis-camera`. It opens a camera in the widget; the user does not
upload, attach, select, or provide a separate photo. Never describe the
widget's internal photo transfer as a user upload. If a brief pre-tool
explanation is necessary, say that you are opening the camera now and that the
user can take the photo in the camera widget. Do not give recommendations or
option names before the analysis result returns, and do not repeat
photo-quality instructions outside the widget.
For 「依我的臉型推薦眼妝」, do not substitute generic face-shape tips for the
photo-based recommendation. 「推薦適合我的妝容」 asks what suits the user, so it
also starts with the camera rather than a general recommendation. A try-on
request that does not mention the user's own photo, face, or skin follows "Try
on without a photo" above.

After capture, the widget puts the request, the uploaded `file_keys` and
`file_ids`, the `session_id`, and the `transaction_id` in the widget context and
sends a short follow-up message. Call `create-beauty-content` once with those
values. Do not ask for another photo or reopen the camera unless the user asks
to retake it or a later YouCam result returns `PHOTO_REQUIRED` or
`PHOTO_RETAKE_REQUIRED`.

Do not use the camera tool when the user explicitly asks for live camera makeup
or hair-color try-on; that request goes to `create-beauty-content`, whose own
widget opens the live camera.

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

For other recommendation requests with no usable photo, such as 「推薦約會妝」,
which do not ask what suits the user, do not block the recommendation by asking
for a photo first. Call `create-beauty-content` with the text-only
request so YouCam can give a general recommendation. After relaying the result,
mention that a clear face photo is optional and allows more personalized
analysis. Only when the user chooses to share one, suggest natural light, a
centered face with hairline and chin visible, and no filters, heavy makeup,
masks, or large glasses.

## Continue a session

Save the `sessionId` returned by `create-beauty-content` and pass it as
`session_id` on later YouCam calls in the same workflow. Do not reuse it for
unrelated requests.

The session keeps images uploaded to or generated in it, and YouCam chooses the
photo for a follow-up from the request. For a follow-up try-on in the same
session, such as 「再加上睫毛」, 「換成粉色口紅」, "add XXX to the image you just
generated," or the App's "Apply <items> to my photo." message, pass the
instruction in `user_message` with the existing `session_id` and no `file_keys`
or `file_ids`. Send `file_keys` and `file_ids` only for a photo the user just
provided through the upload widget or the camera. Issue one
`create-beauty-content` call per request.

YouCam adds makeup items and hair color to the latest result, so earlier
effects, including a complete Look, stay. A complete Look, the first one or a
different one, starts from the user's original photo and replaces the makeup and
hair color tried on before it, even when the user asks to apply it on the current
result or to keep those effects; say so instead of promising to keep them. When
the user names an earlier photo or asks to start over from the original, keep
that wording in `user_message`; YouCam uses that photo.

## Pending results

When `create-beauty-content` returns `status=processing` and its MCP App
rendered, the App retrieves the result; end the turn there.

When no MCP App renders, such as in Claude Code, call
`get-beauty-and-image-result` sequentially with the returned `sessionId` as
`session_id` and the returned `transaction_id` until it returns a completed or
error result. Do not resend the original request or ask for another upload for
the pending job.

## Present results

- For a Photo Try-On result (the result says so; the App shows the photo), reply
  in the user's language with one short sentence on what was added, changed, or
  replaced on the previous result, and give each full `resultFiles` URL as a
  download link, without relaying the whole `answer`. When a complete Look
  replaced makeup or hair color tried on earlier in the conversation, say that
  the Look replaces them and offer to add the hair color back if one was
  applied. Never say an effect is kept when the result removed it.
- For a recommendation result (the App shows the options it lists), write two
  or three plain sentences on why those options suit the user, naming only the
  options the result lists. Use `answer` as background only: it can name looks
  or products the App does not show, and its option list, colors, and links
  stay out of the reply.
- For other completed results, relay `answer` faithfully, in the user's language, without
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
