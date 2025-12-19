# Screenshots To Add

This file tracks screenshots needed for the quickstart guide.
Once a screenshot is added, check it off and delete from this list.

**Image Requirements:**
- Resolution: 1280x720 or higher
- Format: PNG preferred
- Save to: `docs/quickstart/images/`

---

## ✅ Completed Screenshots

These screenshots are captured and ready to be saved:

- [x] `storybook-sidebar.png` - Storybook sidebar with all component categories
- [x] `project-structure.png` - VS Code showing iblai-js folder structure  
- [x] `storybook-example.png` - Real World Examples page with code

**Action:** Save the captured images to `docs/quickstart/images/` with the filenames above.

---

## ⏳ Pending Screenshots (Require Auth Access)

These screenshots require access to a working ibl.ai organization:

### Authentication Flow
- [ ] `auth-redirect.png` - Browser showing redirect to Auth SPA
  - *Capture: Click login, show the redirect happening*
  
- [ ] `auth-login-page.png` - Auth SPA login page with options
  - *Capture: Show magic link, Google, Apple, password options*

- [ ] `sso-callback.png` - Browser URL bar showing `/sso-login?data=...`
  - *Capture: After successful login, before redirect completes*

### Mentor Selection
- [ ] `mentor-list.png` - UI showing available mentors
  - *Capture: Page/component displaying mentor cards or list*

- [ ] `mentor-selected.png` - Selected mentor with details
  - *Capture: Mentor detail view or selected state*

### Chat Interface
- [ ] `chat-empty.png` - Empty chat interface
  - *Capture: Chat UI before any messages*

- [ ] `chat-conversation.png` - Active chat with messages
  - *Capture: A few back-and-forth messages with mentor*

- [ ] `chat-streaming.png` (Optional) - Message being streamed
  - *Capture: While AI response is typing/streaming*

---

## How to Add a Screenshot

1. Capture the screenshot at appropriate resolution
2. Save to `docs/quickstart/images/filename.png`
3. Add to the quickstart guide where appropriate:
   ```markdown
   ![Description](./images/filename.png)
   ```
4. Check off from this list
5. Once all screenshots are added, delete this file

---

## Suggested Placements in Quickstart

| Screenshot | Add After Section |
|------------|-------------------|
| `project-structure.png` | "Contributing to the SDK > Project Structure" |
| `storybook-sidebar.png` | New section: "Exploring with Storybook" |
| `storybook-example.png` | Same section as sidebar |
| `auth-*` screenshots | "Authentication Setup" section |
| `mentor-*` screenshots | "Building a Complete App" section |
| `chat-*` screenshots | "Chat Integration" section |
