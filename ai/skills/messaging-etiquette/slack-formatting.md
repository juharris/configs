# Slack Formatting by Tool

Verified rendering behavior of the Slack tools that the `messaging-etiquette` skill uses.
Read this before drafting, sending, or editing a Slack message through any tool or API.
First verified on 2026-05-11, per the Git history of these notes; re-verify a claim when a Slack tool changes.

## Slack drafts (`tool-gateway`'s `slack_send_message_draft`)

Empirically verified by sending drafts to the user's self-DM and reading the compose box visually.

- **Success signal: `draft_id` in the response, not the `result` text.**
  The tool always returns `"result": "Draft message is created. They can edit it before sending."` regardless of whether anything was written.
  The real signal is whether the response includes a top-level `draft_id` field:
    - Response contains `draft_id` (e.g. `Dr0B2P26S2UX`): the draft was created and is visible in Slack.
    - Response contains only `widget_id` and no `draft_id`: a silent no-op despite the success-sounding text.
      Never assume the draft landed without checking for `draft_id`.
- **First-write-wins per channel.**
  While a draft exists in the target channel (typed by the user or created by a prior tool call), subsequent `slack_send_message_draft` calls are silent no-ops (no `draft_id` returned).
  To send a new draft, the existing compose box must be cleared first.
  If the response is missing `draft_id`, tell the user the existing draft is blocking the new one and ask them to clear it.
- **Backtick-wrapped user mentions trigger `invalid_blocks`.**
  A `message` containing `` `<@USERID>` `` (a Slack mention wrapped in inline-code backticks) makes the tool fail with `execution_failed: invalid_blocks`.
  Verified by isolating the construct in two independent tests.
  To discuss a mention's literal syntax in a draft, write it in prose without backticks, or use a fenced code block.
- **Both Slack mrkdwn and GitHub-style markdown render correctly.**
  Confirmed in the compose box for a single combined draft:
    - Slack mrkdwn: `*single-star bold*` renders bold, `_underscore italic_` renders italic, `~tilde strike~` renders strikethrough.
    - GitHub-style: `**double-star bold**` renders bold, `[text](url)` renders as a clickable anchor link.
    - Slack-native: `<url|anchor>` renders as a clickable anchor, plain URLs auto-link, `<@USERID>` renders as a clickable mention, `` `code` `` renders as inline code, fenced ```` ```block``` ```` renders as a code block, `> line` renders as a blockquote.
- **For drafts that contain multiple URLs, use the explicit `<url|label>` form for every link.**
  When a draft mixed plain URLs across top-level bullets and indented sub-bullets (e.g. several PR/issue links in a daily standup), only the first URL rendered as a clickable link in the compose box and the rest displayed as inert text.
  Switching every reference to `<url|label>` made them all render as proper anchor links.
  Plain-URL auto-linking is reliable for a single isolated URL, but not for a list of links.
- **`*single-star*` semantics differ from `send_message`.**
  `*foo*` in a draft renders as bold (Slack's native mrkdwn behavior).
  The same input via `playground-slack-mcp`'s `send_message` `markdown_text` is rewritten to `_foo_` and renders as italic.
  Same string, different result depending on the tool, so be deliberate about which one you're using when copying content between them.

## Slack link formatting

Slack's native mrkdwn uses `<url|anchor text>` for links, not GitHub-style `[text](url)`.
`playground-slack-mcp`'s `send_message` tool accepts GitHub markdown via its `markdown_text` parameter and converts it before posting.
Its `text` parameter is a thin pass-through to raw `chat.postMessage` and does no conversion.
`chat.update` (edits) also does no conversion and has additional escaping gotchas.
The rules below follow from those distinctions:

- Sending a **new** message via `playground-slack-mcp`'s `send_message` tool (`markdown_text` param): `[text](url)` works because the tool rewrites it to `<url|text>` before calling the API.
  Plain URLs and `<url|text>` also work.
- Sending a **new** message via `playground-slack-mcp`'s `send_message` tool (`text` param) or raw `chat.postMessage` via `execute_js` (`text` field): these are equivalent, with no conversion.
  Use Slack's native `<url|text>` or a plain URL.
  Do not use `[text](url)`: the brackets render as literal characters, and the URL inside the parentheses still auto-links separately, producing output like `[text](https://example.com)` with the URL underlined.
- **Editing** an existing message (`chat.update` with the `text` field): no conversion runs, and angle-bracket escaping applies to link syntax specifically.
  - `<url|text>` is not parsed: the angle brackets are HTML-escaped to `&lt;` / `&gt;` and show up literally.
    Verified.
  - `[text](url)` is not parsed: the brackets render as literal characters, and the URL inside parentheses auto-links separately.
    Verified.
  - **Plain URLs do auto-link on edit.**
    If you don't need anchor text, just use the bare URL.
  - **`<@USERID>` mentions do still parse on edit.**
    The angle-bracket escape only affects link syntax, not mention syntax.
    Verified.
  - **If you need anchor text on edit**, pass a Block Kit `blocks` payload with an explicit `link` element, which works on both new messages and edits (verified):

    ```json
    {
      "type": "rich_text",
      "elements": [{
        "type": "rich_text_section",
        "elements": [
          { "type": "text", "text": "See " },
          { "type": "link", "url": "https://...", "text": "this post" },
          { "type": "text", "text": " for details." }
        ]
      }]
    }
    ```

    Also pass a `text` fallback for notifications and accessibility, but the `blocks` payload is what renders.

## `chat.postMessage` options (raw API via `execute_js`)

- **`blocks` only, no `text`:** blocks render in-channel; the `text` field is used only for notifications and accessibility and is not displayed.
- **`mrkdwn: false`:** does not prevent formatting when Slack auto-generates blocks from text.
  Verified ineffective for `*bold*`, `_italic_`, `<url|text>`, and `<@USERID>`.
  Don't rely on it to send literal text.
- **`parse: "full"`:** avoid for mentions.
  It escapes existing `<@USERID>` mentions to literal `&lt;@USERID&gt;` and does not auto-link naked `@username` strings.
  Verified.
- **`link_names: true`:** converts naked `@username` strings to clickable user mentions.
  Use this when you have a username string but not the user ID.
  Verified.
- **Restricted in this enterprise workspace** (not testable here): `chat.scheduleMessage`, `chat.meMessage`, `chat.postEphemeral`.
  They returned `not_allowed_token_type` / `enterprise_is_restricted`.

## `send_message` with both `text` and `markdown_text`

Don't pass both; pick one.
When both are provided:

- The **`text` param's content wins** (the `markdown_text` body is discarded).
- But the `markdown_text` path's `*` to `_` rewrite is still applied to the `text` content.
  Verified: input `*star-bold-text*` was stored as `_star-bold-text_` and rendered italic.

This produces a confusing hybrid: text from one param, semantics from the other.
Pass exactly one of `text` or `markdown_text`.

## Slack bold/italic formatting

- Sending a **new** message via `playground-slack-mcp`'s `send_message` tool (`markdown_text` param): the MCP converts GitHub-style markdown to Slack's native mrkdwn.
  `**bold**` becomes bold, and `_italic_` stays italic.
  Beware: `*single-star*` is converted to italic (not bold), because the MCP maps `*` to `_`.
  For bold via `markdown_text`, use `**bold**` on send.
  Verified.
- Sending a **new** message via `playground-slack-mcp`'s `send_message` `text` param or raw `chat.postMessage`: these are equivalent.
  Use Slack-native mrkdwn directly:
  - `*bold*` (single asterisks) is bold, which differs from the `markdown_text` behavior.
  - `_italic_` is italic.
  - `~strike~` is strikethrough.
  - `**bold**` renders literally with the asterisks visible.
    Verified.
- **Editing** an existing message (`chat.update` with the `text` field): no conversion runs.
  The text must already be in Slack's native mrkdwn (same rules as raw `chat.postMessage`).
  `*bold*`, `_italic_`, `~strike~`, and `` `code` `` all work; `**bold**` renders literally.
  Verified.
- When editing a message you previously sent with `**bold**`, rewrite it as `*bold*` or the asterisks will show up in the client.
  The failure is silent: the API returns `ok: true` but the rendered message is broken.

## Replying in a thread

- **`send_message` (`playground-slack-mcp`) with `thread_ts`** and **raw `chat.postMessage` with `thread_ts`** both work as expected: the reply lands in the thread with the parent's `thread_ts` preserved.
  Verified.
- **Reading thread replies back:** regular thread replies do not appear in `conversations.history`.
  Use `conversations.replies` (or `slack_read_thread`) to fetch them.
  The thread parent in `conversations.history` reports `reply_count` and `latest_reply` only.
- **`reply_broadcast: true`** (raw `chat.postMessage`): the reply gets `subtype: "thread_broadcast"` and appears in both the channel timeline and the thread.
  Use it sparingly because it's noisy.
  Verified.

## Unfurl behavior

- **Default (`unfurl_links:true`, `unfurl_media:true`)**: URLs that the workspace has an unfurl integration for (e.g. github.com via the GitHub app) get an `attachments` card appended to the message after a short delay.
- **`unfurl_links:false`, `unfurl_media:false`**: no `attachments` card.
  The URL is still clickable as a plain link.
  Use these flags when posting a link summary where the auto-card would be redundant or noisy.
  Verified.
- Unfurl is async: reading the message immediately after posting may show no attachments, and reading seconds later shows them.
  Don't assert on unfurl content at post time.

## `chat.update` with both `text` and `blocks`

Blocks win: the blocks content renders in the channel, and the `text` field becomes the notification and accessibility fallback only.

The `chat.update` angle-bracket escape is still applied to the text field (`<url|text>` becomes `&lt;url|text&gt;` in stored text), but because blocks render, the escape is invisible to the reader.
The escape would resurface if the message were later edited again with text only.

**Practical recommendation when editing a message that needs anchor links:** always pass `blocks` with an explicit `link` element.
Pass a plain-string `text` fallback, and avoid `<url|text>` in the fallback to keep it clean, since bare URLs auto-link.

## Linking to a Slack message in a thread

Use the canonical permalink format: `https://{workspace}.slack.com/archives/{channel_id}/p{ts_without_dot}?thread_ts={root_ts}&cid={channel_id}`.

- `ts_without_dot` is the reply message's timestamp with the `.` removed (16 digits).
- `thread_ts` is the thread root message's timestamp (with the dot).
- Without `thread_ts` and `cid`, the link may fail to open the correct thread context.
- When embedding the URL in a Slack message being sent as raw text, leave the `&` as-is (don't HTML-encode it to `&amp;`).
- When in doubt, call `chat.getPermalink` to get the canonical URL, but note that some enterprise workspaces restrict this API, in which case construct the URL manually using the pattern above.
