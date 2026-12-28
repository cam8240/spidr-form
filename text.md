Implement unread status indicators for chats in the sidebar.

- When an LLM response finishes in a chat the user is not currently viewing, mark that chat as unread.
- Display a small circular dot using the current theme's accent color in the same position as the existing trash icon.
- When hovering over an unread chat, hide the dot and display the trash icon as usual. Restore the dot when hovering ends.
- Automatically clear the unread indicator when the user opens the chat.
- Add a "Mark as unread" option with an appropriate icon to every chat's existing context menu. Change it to "Mark as read" when already unread.
- Manually marking the active chat as unread should persist until the user reopens it.
- Persist unread status across refreshes, sessions, and devices.
- Update indicators in real time without requiring a refresh.
- Support all chat types, including project chats and background agent tasks.

Keep the indicator subtle, avoid layout shifts, and follow DESIGN.md. Preserve existing sidebar functionality and test all state transitions end to end.


### **Prompt 1: Miscellaneous UI improvements**

```plaintext
Implement the following UI refinements throughout the application.

- Composer: Open the plus button menu directly above the chat input box, matching its full width, border styling, and horizontal alignment.
- Artifacts: Integrate the download button into the artifact container itself, keeping it within the existing border.
- Sidebar: Separate Projects and Recents into distinct sections, with Projects first. Recents should contain all folders and chats outside projects. If no projects exist, hide the Projects section and retain the normal chat list without unnecessary section headings.
- LLM messages: Display the message's timestamp at the top of its ellipsis menu, above the existing actions. Match the bot's timestamp formatting, using Today, Yesterday, or a readable date followed by the time.

Follow DESIGN.md, reuse existing components, preserve existing functionality, and verify responsive behavior across themes.
```

### **Prompt 2: Chat header and hierarchy navigation**

```plaintext
Add a compact navigation header at the top-left of every chat, vertically aligned with the existing Temporary Chat button.

- Display the current chat title with a dropdown indicator.
- If the chat belongs to a project or folder, display its parent hierarchy before the title using appropriate icons and breadcrumb separators.
- Clicking the chat title opens the exact same context menu used for that chat in the sidebar.
- Clicking a project or folder opens its existing sidebar context menu.
- Standalone chats should display only their title.
- Keep titles and hierarchy synchronized when chats, folders, or projects are renamed or moved.
- Handle long titles and nested hierarchies gracefully through truncation and tooltips.

Reuse the existing menu components, actions, and state. Keep the header compact and consistent with DESIGN.md.
```
