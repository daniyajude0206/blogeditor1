# Blogeditor1 Build Plan

## Goal

Build a beginner-friendly React + Vite blog editor with five page experiences: Home, Post View, Editor, My Drafts, and Login. The app will use a JSON seed file and browser localStorage for storage, with no backend or real authentication.

## Confirmed decisions

- Drafts are private: `/posts/:slug` returns a Not Found page for a draft.
- Deleting a post or draft requires confirmation and offers Undo after deletion.
- The editor has no autosave. Users save explicitly as a draft or publish explicitly.
- On mobile, the editor keeps separate write and preview areas side by side and uses horizontal scrolling rather than tabs or stacking.
- The Markdown preview must preserve readable heading structure, support image alt text, provide visible keyboard focus, and announce preview updates through a live region.
- Changes are not synchronized across browser tabs. Refresh is required to see changes made in another tab.
- Server sync remains outside this MVP and is not a 15-week build target.
- Users can export the local post collection and import a valid JSON file.
- Leaving or closing the editor with unsaved changes requires a confirmation; close-time confirmation should use the browser's `beforeunload` warning.

## Recommended folder structure

```text
src/
  components/
    layout/
      Header.jsx
      Footer.jsx
      AppShell.jsx
    posts/
      PostCard.jsx
      PostList.jsx
      PostView.jsx
      EmptyState.jsx
    editor/
      EditorToolbar.jsx
      EditorForm.jsx
      MarkdownEditor.jsx
      PreviewPane.jsx
      PostActions.jsx
    drafts/
      DraftCard.jsx
      DraftList.jsx
    auth/
      LoginForm.jsx
      ProtectedRoute.jsx
    ui/
      Button.jsx
      Input.jsx
      Textarea.jsx
      Modal.jsx
      Loading.jsx
    data/
      ExportImport.jsx
  context/
    AuthContext.jsx
    PostsContext.jsx
  hooks/
    usePosts.js
    useLocalStorage.js
  pages/
    HomePage.jsx
    PostViewPage.jsx
    EditorPage.jsx
    DraftsPage.jsx
    LoginPage.jsx
    NotFoundPage.jsx
  data/
    posts.json
  utils/
    storage.js
    posts.js
    markdown.js
  App.jsx
  main.jsx
  index.css
public/
  images/
```

Keep components small and add a context only after local component state works. React Router can supply page navigation and URL parameters.

## Page and component plan

- **AppShell/Header/Footer:** shared layout, navigation, login state, and mobile menu.
- **HomePage:** page heading, search/filter controls, and published post cards.
- **PostCard/PostList:** title, excerpt, category, author, date, and link to the post view.
- **PostViewPage/PostView:** full post content, metadata, and Edit action for the signed-in author.
- **EditorPage/EditorForm:** title, slug, excerpt, category, author, cover image, and Markdown content.
- **MarkdownEditor/PreviewPane:** side-by-side write and preview areas, responsive by horizontal scrolling on mobile.
- **Markdown accessibility:** semantic preview headings, image alt text, visible focus styles, labeled controls, and a live status for preview updates.
- **EditorToolbar/PostActions:** save draft and publish controls.
- **DraftsPage/DraftCard/DraftList:** show only drafts, with edit and delete actions.
- **ExportImport:** export posts to JSON and validate/import a JSON file.
- **LoginPage/LoginForm:** mock login form that stores a demo session locally.
- **ProtectedRoute:** redirect visitors away from create/edit/drafts routes.
- **EmptyState/Modal/Loading:** shared feedback, confirmation, and loading UI.

## Data model

Post records in `src/data/posts.json` and localStorage will use the same shape:

```js
{
  id: "post-001",
  title: "My first blog post",
  slug: "my-first-blog-post",
  excerpt: "Short summary for cards.",
  content: "# Heading\n\nPost body...",
  category: "Technology",
  authorId: "demo-user",
  authorName: "Demo Author",
  coverImage: "/images/example.jpg",
  status: "draft", // "draft" or "published"
  createdAt: "2026-12-29T10:00:00.000Z",
  updatedAt: "2026-12-29T10:00:00.000Z",
  publishedAt: null
}
```

Store two keys in localStorage:

- `blogeditor.posts`: complete post list, initialized from `posts.json` and merged after changes.
- `blogeditor.session`: demo user object or `null`.

Use an `authorId` rather than one global author so drafts and ownership remain straightforward. The app should treat localStorage as untrusted and validate or repair malformed JSON before using it.

When a draft URL is visited directly, look up the post but return the Not Found page unless it is published. Do not expose draft content in the rendered route or its query-state data.

Keep local state responsible for unsaved editor changes. Compare the current editor values with the last saved values, and ask before route changes or browser exit when they differ. Do not save or restore editor state automatically.

Export/import behavior:

- Export the complete post collection to a `.json` file using the same post shape as `posts.json`.
- Import a file using the browser file input, parse it with `try/catch`, and validate the array and required post fields.
- Reject malformed records with a visible error and do not overwrite existing posts.
- Decide imports are additive or replace-all in the UI, and clearly confirm before a replace operation.
- Exported posts include local drafts and published posts, but never the mock session.

## 15-week build order

One week equals about 3 hours. The final week is deliberately reserved for recovery and polish.

1. **Weeks 1-2: Setup and shell**
   - Replace the starter screen, install React Router and Tailwind, and configure `/`, `/posts/:slug`, `/editor`, `/editor/:id`, `/drafts`, and `/login`.
   - Create the shared header, footer, container, and responsive navigation.

2. **Weeks 3-4: Seed data and post reading**
   - Add `posts.json`, storage utilities, and post list/detail components.
   - Make Home show published posts only and make Post View render by slug.

3. **Week 5: State and ownership**
   - Add PostsContext and AuthContext.
   - Define create, update, delete, save-draft, and publish operations.

4. **Weeks 6-8: Editor**
   - Build the form, editor/preview layout, toolbar, title-to-slug helper, and basic validation.
   - Support creating and editing posts, with explicit draft and publish actions.
   - Add unsaved-change detection for route navigation and browser closing.
   - Use side-by-side areas with horizontal overflow on narrow screens.

5. **Week 9: Draft management**
   - Build My Drafts, draft cards, edit/delete actions, empty states, and confirmation plus Undo for deletes.

6. **Weeks 10-11: Authentication simulation**
   - Build the login form and persist a demo session.
   - Protect editor and drafts routes, with clear unauthorized behavior.

7. **Week 12: Search and categories**
   - Add title/content/category search and category filtering.
   - Keep the filtering logic small and derived from the posts state.

8. **Week 13: Accessibility and responsive quality**
   - Add labels, keyboard-friendly controls, focus styles, image fallbacks, and mobile layouts.
   - Verify the core flow at desktop and mobile widths.
   - Verify preview heading structure, image alternative text, live preview status, and keyboard focus.
   - Test direct draft URLs and confirm they show Not Found.

9. **Week 14: Persistence and edge cases**
   - Handle corrupted/old localStorage, empty state, missing posts, and unsaved form changes.
   - Test create, edit, draft, publish, delete, refresh, logout, and login flows.
   - Test export/import validation and confirm that separate tabs remain independent until refresh.

10. **Week 15: Production pass**
    - Run lint/build, fix failures, remove starter assets, and improve final copy and visual polish.
    - Record a short setup/test checklist in the README.

## Minimum dependencies

- `react-router-dom` for routes and URL parameters.
- `tailwindcss` for the requested UI implementation.
- Optional: a small Markdown renderer package. It must generate semantic HTML and support safe rendering.

Avoid heavyweight state libraries or a component library during the course. React state, context, and localStorage are sufficient.
Do not begin server synchronization. JSON export/import is the MVP portability feature.

## Main implementation sequence

1. Create the folder structure and app shell.
2. Add routes and placeholder pages.
3. Add seed post data and storage helpers.
4. Implement Home and Post View.
5. Implement create/edit in the editor.
6. Add draft and publish workflows.
7. Add mock login and protected routes.
8. Add search/filter, polish, and validation.

## Risks and mitigations

1. **localStorage is browser-specific**
   - Mitigation: document this limitation and keep data access in dedicated storage utilities.

2. **Seed JSON is accidentally overwritten**
   - Mitigation: treat `posts.json` as read-only defaults and only update localStorage in the app.

3. **Invalid JSON or old data shapes**
   - Mitigation: parse inside a `try/catch`, validate required fields, and fall back to seed posts.

4. **localStorage quota or privacy-mode restrictions**
   - Mitigation: catch write failures and show a visible message instead of silently losing work.

5. **Unsafe Markdown preview**
   - Mitigation: never use `dangerouslySetInnerHTML`; use a Markdown package that renders safely or an escaped plain-text preview.

6. **Duplicate slugs**
   - Mitigation: generate a base slug and append `-2`, `-3`, and so on when saving.

7. **Unsaved editor work is lost**
   - Mitigation: save drafts explicitly, compare saved and current values, warn on navigation, and use `beforeunload` for browser closing.

8. **Scope grows beyond the time budget**
   - Mitigation: ship core CRUD and routing first; treat search, Markdown toolbar, images, and server sync as stretch goals.

9. **Authentication feels real**
   - Mitigation: label it as demo/local login and never store passwords or imply server-side security.

10. **Multiple browser tabs show stale data**
    - Mitigation: do not listen for cross-tab updates in the MVP; document that refresh synchronizes changes.

11. **Deleting content is irreversible or confusing**
    - Mitigation: require confirmation and show an Undo action for enough time to restore the deleted record.

12. **Imported JSON contains malformed or conflicting posts**
    - Mitigation: validate the file before it changes state, reject invalid records, and confirm replace-all imports.

13. **Mobile editor is difficult to use**
    - Mitigation: preserve side-by-side areas, prevent page-level horizontal overflow, and constrain only the editor workspace to horizontal scrolling.

14. **Markdown preview is inaccessible**
    - Mitigation: use semantic heading levels, require meaningful image alt text, keep visible focus states, and announce preview updates through a live region.
