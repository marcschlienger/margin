# Apple Shortcuts Setup

Two iOS and macOS Shortcuts connect the Share Sheet to your Margin server —
one for URLs, one for PDF files. The server can run anywhere reachable from
the device: a Mac on your network, an Ubuntu server, or any machine over
Tailscale.

| Name | Accepts | How it talks to Margin |
|---|---|---|
| **Save URL to Margin** | URLs, articles | opens the server's result page in the browser |
| **Save PDF to Margin** | PDF files | uploads the file, shows the server's one-line answer |
| **Save PDF to Margin (no server)** | PDF files | Mathpix API directly — see appendix |

> **Why two shortcuts instead of one?**
> Shortcuts cannot reliably branch on whether the input is a URL vs a file — the
> `If … is URL` condition is inconsistent across share sources (Safari, RSS readers,
> Files app). Each shortcut declares the one type it accepts, and the Share Sheet
> offers it only when the input matches.

> **Why does the URL shortcut open the browser?**
> A page capture runs a headless browser, waits for the page's scripts and
> typesetting, and can follow with OCR. A shortcut that posts the URL has to
> wait for all of that and then parse a JSON answer, and each of those steps
> can fail. Opening `/save-page` in the browser is a single navigation: the
> browser waits, and the result page says what was saved or why not. The
> PDF shortcut has no such option, because a browser cannot hand over a file
> from the Files app.

Both shortcuts are thin clients. All conversion logic stays server-side. The
"no server" variant in the appendix calls the Mathpix API straight from
iOS and is only worth building if you can't run the server at all; it exists
for PDFs only, because there is no Mathpix call that turns a web page into
Markdown.

---

## Prerequisites

- The Margin server is running and reachable:
  - **Ubuntu**: `systemctl status margin@<user>` on the server — the unit is
    a template, one instance per person, as `deploy/add-instance.sh` sets up
  - **macOS**: started via `bash start.sh` or its Launch Agent
  - From any machine: `curl http://SERVER_ADDRESS:8000/health` returns JSON
- Find the server address to put into the shortcuts:
  - Same Wi-Fi / LAN → the server machine's local IP, e.g.
    `http://192.168.1.42:8000`
  - Away from home → install [Tailscale](https://tailscale.com) on the phone
    and the server; use the server's Tailscale IP, e.g. `http://100.x.y.z:8000`
    (full guide: "Remote access via Tailscale" in the README)
- If the server sets `MARGIN_TOKEN`, each shortcut needs the token — the build
  steps below mention where.

---

## Shortcut 1 of 2 — "Save URL to Margin"

Five actions, no response to parse.

**Step 1 — Create and configure**

1. Open the **Shortcuts** app → tap **+** (iOS) or **File → New Shortcut**
   (macOS).
2. Name it **Save URL to Margin**.
3. Open the shortcut's details (**ⓘ**) → turn on **Show in Share Sheet**.
4. Under **Share Sheet Types**, leave **URLs** and **Articles** selected and
   deselect everything else. The first action then reads
   *Receive URLs and Articles from Share Sheet*; leave
   *If there's no input* on its default, **Stop and Respond**.

**Step 2 — Add the actions**

5. **Get URLs from** → **Shortcut Input**. Safari can pass a page and its
   article together; this reduces the input to its links.
6. **Get First Item from** → **URLs**.
7. **URL Encode** → **Item from List** (the *Encode* mode). Without this, a
   `&` or `#` inside the page's own address would be read as part of the
   server's query string and cut the URL short.
8. **URL** → type `http://SERVER_ADDRESS:8000/save-page?url=` and, after it,
   insert the variable **URL Encoded Text**. Optional additions:
   - `&formats=pdf,md` — pin the formats for this shortcut (`pdf`, `md`,
     `tex`, `org`, comma-separated). Without it the server's default
     applies, the same as the bookmarklet.
   - `&token=YOUR-TOKEN` — only if the server sets `MARGIN_TOKEN`. The server
     stores it in a cookie and redirects to the address without it.
9. **Open URLs** → the **URL** from the previous action.

Run it from the Share Sheet in Safari. The browser opens Margin's result page:
**Saved**, **Already saved**, or the reason it failed, with a link back to the
queue. After a success the page tries to close its tab; a browser may refuse
to, and the page then simply stays. A link that already serves a PDF is saved
as that PDF, with Markdown and LaTeX produced by OCR when Mathpix is
configured.

---

## Shortcut 2 of 2 — "Save PDF to Margin"

Use this for a PDF *file* — from the Files app or Finder, or a PDF Safari
shares as a file. A PDF that has an address is simpler with Shortcut 1.

**Step 1 — Create and configure**

1. Open **Shortcuts** → tap **+**.
2. Name it **Save PDF to Margin**.
3. Tap **ⓘ** → turn on **Show in Share Sheet**.
4. Tap **Share Sheet Types** → deselect everything except **PDFs** → tap **Done**.
5. Tap **Done** to close the details panel.

**Step 2 — Add the request action**

6. Tap **Add Action** → **Get Contents of URL**.
7. URL field: `http://SERVER_ADDRESS:8000/save-pdf`
8. Tap **Show More**.
9. Set **Method** to **POST**.
10. Set **Request Body** to **Form** (not JSON — this sends multipart/form-data,
    which is required for file uploads).
11. Tap **Add new field** → set Type to **File**.
    - Key: `file`
    - Value: **Shortcut Input**
12. In the **Headers** section, tap **Add new field**:
    - Key: `Accept`
    - Value: `application/json`

    *If your server sets `MARGIN_TOKEN`*: add a second header — Key:
    `Authorization`, Value: `Bearer YOUR-TOKEN`.

**Step 3 — Parse the response**

13. Tap **Add Action** → **Get Dictionary from Input** → Input: **Contents of URL**.

14. Tap **Add Action** → **Get Dictionary Value** → Key: `summary`,
    Dictionary: **Dictionary** (pre-formatted by the server: filename on
    success, error message on failure).

**Step 4 — Notify**

15. Tap **Add Action** → **Show Notification**.
    - Title: `Margin`
    - Body: tap the variable icon → pick **Dictionary Value**.

16. Tap **Done**.

---

## Using the shortcuts

| Share source | What to share | Which shortcut appears |
|---|---|---|
| Safari | current page | Save URL to Margin |
| NetNewsWire / Unread | article link | Save URL to Margin |
| Files app / Finder | a PDF file | Save PDF to Margin |
| Safari | a PDF opened in the browser | whichever matches what Safari passes — URL or file |

---

## Icons and the Home Screen

**Shortcut icon inside the Shortcuts app / Share Sheet:** iOS only allows a
glyph + background color here, not custom images — tap the shortcut's icon
while editing to pick them (the bookmark glyph on a red background is a
reasonable match for Margin).

**Shortcut on the Home Screen with the real Margin icon:** custom images
*are* allowed there. First save the icon to Photos: open
`http://SERVER_ADDRESS:8000/static/icon-512.png` in Safari, long-press the
image → **Add to Photos**. Then: Shortcuts → ⋯ on the shortcut → **Add to
Home Screen** → tap the icon thumbnail → **Choose Photo** → select it.

**The Margin queue as a Home-Screen app:** open
`http://SERVER_ADDRESS:8000/` in Safari → Share → **Add to Home Screen**.
It installs with the Margin icon and opens full-screen like an app. Note:
the installed app has its own cookie storage, so if the server uses
`MARGIN_TOKEN` you'll see the token prompt on first launch — enter it once
and it's remembered.

---

## Troubleshooting

**Save URL to Margin: a 401 page appears**
The server sets `MARGIN_TOKEN` and the address carries no valid token. Add
`&token=YOUR-TOKEN` to the address in step 8.

**Save PDF to Margin: "Get Dictionary from Input" fails**
The server returned something other than JSON (an error page, or no response).
Check the server logs:

```bash
journalctl -u margin@<user> -n 30   # Ubuntu (systemd, one unit per person)
tail -30 server.log                 # macOS (in the app directory, when launchd-run)
```

Also verify the server is running:
```bash
curl http://SERVER_ADDRESS:8000/health
```

**Save PDF to Margin: debugging with `/echo`**
The server has a debug endpoint that returns whatever it received. Temporarily
change the shortcut URL from `/save-pdf` to `/echo`, run the shortcut, and
inspect the notification — it will show the exact request the server got. Swap
back to `/save-pdf` once confirmed.

---

## Appendix — a standalone PDF shortcut (no server, Mathpix direct)

This calls the Mathpix API directly from iOS and writes the result to iCloud
Drive; no Margin server involved. It is a fallback for PDFs and is weaker than
the server pipeline: a 100 s polling ceiling, and none of the title handling,
front matter or duplicate detection. Credentials are stored as plain text
inside the shortcut — do not share the shortcut file.

### Credential variables (add these at the top of the shortcut)

1. **Add Action** → **Text** → paste your Mathpix `app_id` → tap the result
   variable name and rename it `MX_ID`.
2. **Add Action** → **Text** → paste your Mathpix `app_key` → rename result `MX_KEY`.

### URLs, without a server — there is no such shortcut

There is no Mathpix-only path from a web page to Markdown, so this appendix
has nothing for URLs. Mathpix's `POST /v3/text` reads an *image*: `src` takes
an image URL or a base64 data URI, and the formats it returns are `text`
(which is Mathpix Markdown), `html`, `data` and `latex_styled` — there is no
`mmd` ([Process Images][mx-text]). Handing it a page's HTML and reading an
`mmd` key back is a call that cannot succeed.

Fetching the article, finding the content inside the page and turning MathJax
into LaTeX is the server's own pipeline, and Shortcuts cannot stand in for
it. For URLs, use "Save URL to Margin" above.

[mx-text]: https://docs.mathpix.com/reference/post-v3-text

### "Save PDF to Margin (no server)" — PDFs

Share Sheet Types: **PDFs only**

After the two credential actions:

4. **Add Action** → **Get Contents of URL** *(upload PDF to Mathpix)*
   - URL: `https://api.mathpix.com/v3/pdf`
   - Method: **POST**
   - **Headers** section:
     - Key `app_id` → Value **MX_ID**
     - Key `app_key` → Value **MX_KEY**
     - Key `Accept` → Value `application/json`
   - **Body** section — set type to **Form**, add two fields:
     - Type **File**, Key `file` → Value **Shortcut Input**
     - Type **Text**, Key `options_json` → Value:
       `{"math_inline_delimiters":["$","$"],"math_display_delimiters":["$$","$$"],"rm_spaces":true}`
       — the same options the server sends. `.mmd` is produced for every
       upload, so there is no conversion to ask for; `conversion_formats` is
       for the extra outputs (DOCX, `tex.zip`) this shortcut does not want.
   - Rename result: `UPLOAD_RESP`

5. **Add Action** → **Get Dictionary from Input** → Input: **UPLOAD_RESP** →
   rename result `UPLOAD_DICT`

6. **Add Action** → **Get Dictionary Value**
   - Key: `pdf_id`
   - Dictionary: **UPLOAD_DICT**
   - Rename result: `PDF_ID`

7. **Add Action** → **Repeat** → Count: `20`

8. *(inside the Repeat block)* **Add Action** → **Wait** → `5` seconds

9. *(inside the Repeat block)* **Add Action** → **Get Contents of URL**
   - URL: tap field → type `https://api.mathpix.com/v3/pdf/` → tap variable icon →
     **PDF_ID**
   - Method: **GET**
   - **Headers**: `app_id` → **MX_ID**, `app_key` → **MX_KEY**,
     `Accept` → `application/json`
   - Rename result: `STATUS_RESP`

10. *(inside)* **Add Action** → **Get Dictionary from Input** → Input: **STATUS_RESP**
    → rename result `STATUS_DICT`

11. *(inside)* **Add Action** → **Get Dictionary Value** → Key: `status`,
    Dictionary: **STATUS_DICT** → rename result `PDF_STATUS`

12. *(inside)* **Add Action** → **If**
    - Input: **PDF_STATUS**
    - Condition: **is**
    - Value: `completed`
    - *(inside the If block)* **Add Action** → **Exit Repeat**
    - Tap **End If**

13. Tap **End Repeat**

14. **Add Action** → **Get Contents of URL** *(download the finished Markdown)*
    - URL: `https://api.mathpix.com/v3/pdf/` + **PDF_ID** + `.mmd`
    - Method: **GET**
    - **Headers**: `app_id` → **MX_ID**, `app_key` → **MX_KEY**
    - Rename result: `MD_BODY`

15. **Add Action** → **Format Date** → format `yyyy-MM-dd` → rename `TODAY`

16. **Add Action** → **Text**:
    ```
    ---
    date_saved: [TODAY]
    tags: [readlater, math]
    ---

    [MD_BODY]
    ```
    Replace each `[placeholder]` with its variable. Rename result: `FILE_CONTENT`

17. **Add Action** → **Save File**
    - Storage: **iCloud Drive**
    - Navigate to **ReadLater/inbox**
    - File name: **TODAY** + `-document.md`
    - Ask where to save: **Off**

18. **Add Action** → **Show Notification** → Body: `Saved to iCloud Drive`

19. Tap **Done**.

> **Limitation:** The polling loop runs for up to 100 s (20 × 5 s). PDFs over
> ~50 pages may exceed this — use the server shortcut for those.

---

## Quick reference — server endpoints

| Endpoint | Method | Body | Returns |
|---|---|---|---|
| `POST /save` | POST | JSON `{"url":"…"}` (formats optional, default `pdf,md,tex`) | `{"status":"ok","files":[…],"summary":"..."}` |
| `POST /save-url` | POST | JSON `{"url":"https://..."}` (Markdown only, legacy; refuses when `DEFAULT_FORMATS` names no text format) | `{"status":"ok","files":[…],"summary":"..."}` |
| `POST /save-pdf` | POST | multipart form, field `file` (keeps PDF + OCRs to md/tex) | `{"status":"ok","files":[…],"summary":"..."}` |
| `GET /save-page` | GET | query `?url=…&formats=pdf,md` | HTML result page (desktop bookmarklet) |
| `POST /echo` | POST | anything | mirrors back headers + body |
| `GET /health` | GET | — | server status + config check |

Every row answers HTTP 200 once the request reaches its handler, with the
outcome in `status`. Before that it can still be refused outright: 401
without the token, 403 for a cross-site write, 413 for an upload over the
cap. Those carry the same JSON shape, so the `summary` step in the shortcuts
above shows the reason either way.
