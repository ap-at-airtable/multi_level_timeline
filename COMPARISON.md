# Airtable Native Timeline vs Custom Gantt Extension: Gap Analysis

## I. UI / VISUAL DIFFERENCES

### Bar Rendering & Dimensions

| Property | Airtable Native | Custom Extension | Gap |
|----------|----------------|------------------|-----|
| Default row height | 32px (regular), 28px (compact) | 32px (regular), 24px (compact) | Compact height slightly different (28 vs 24) |
| Bar height | 28px (regular), 26px (compact) | 22px fixed | Bars are shorter than native |
| Lane height | 38px (28px item + 10px padding) | N/A (bar centered in row) | Native has explicit lane padding |
| Bar border | 0.5px rgba(0,0,0,0.25) | inset box-shadow 1px rgba(0,0,0,0.08) | Native uses real border, thicker visible stroke |
| Bar shadow | Multi-layer: 0px 0px 1px sharpener, 0px 1px 1px shadow, 0px 1px 2px rgba(0,0,0,0.05) | None (only inset shadow) | Native bars have elevation shadow |
| Bar hover | Border becomes rgba(0,0,0,0.5), handles fade in (120ms) | brightness(1.05) + elevated shadow | Different hover treatment |
| Bar corner radius | Rounded (via CSS) | 4px | May match, need to verify |
| Milestone size | 19px rotated square (27px diagonal) | 16px rotated square | Milestones smaller |
| Min bar width for labels | 30px | 40px | Custom hides labels sooner |
| Label font size | 13px | 11px | Bar text smaller in custom |
| Label font weight | Configurable (bold/italic/underline per column) | 400 (regular) | No font formatting options |
| Label gradient fade | 64px gradient to transparent | Hard truncation | Native fades label text gracefully |

### Bar Colors

| Property | Airtable Native | Custom Extension | Gap |
|----------|----------------|------------------|-----|
| Color source | Row-level color via `useColorForRowId()` (any colored field) | Single select field via custom property | Native supports any color source |
| Default color | White (#ffffff) with border | Blue (#2d7ff9) | Very different default appearance |
| Dark mode | Full dark mode color adjustment | No dark mode support | Missing dark mode entirely |
| Color application | Background + border + shadow all derive from record color | Background only (+ darker fill for %) | Less color integration |
| Colored bar shadow | rgba(colorClass, 0.2) elevation | None | Missing colored shadows |

### Dependency Arrows

| Property | Airtable Native | Custom Extension | Gap |
|----------|----------------|------------------|-----|
| Default color | #aaaaaa | rgba(0,0,0,0.22) | Slightly different gray |
| Hover color | #a0a0a0 with thicker stroke | #166EE1 (blue) | Native stays gray, custom turns blue |
| Stroke width | 1.01px (anti-aliased) normal, 1.5px hover | 1px normal, 1.5px hover | Very close |
| Arrow width/height | 6px wide x 8px tall | 7px wide x 10px tall open chevron | Different arrowhead style |
| Arrowhead style | Filled triangle (separate SVG path) | Open polyline chevron | Native uses filled arrow |
| Connection radius | 3px | 4px | Slightly different corner rounding |
| Path routing | Cubic Bezier curves with complex multi-segment routing | Simple L-path (down then horizontal) | Native has much more sophisticated routing |
| Gutter rendering | Routes around bars when backward arrows | No gutter support | Missing collision avoidance |
| Hover target | 8px invisible stroke for easier clicking | No click target expansion | Harder to click arrows in custom |
| Critical path color | Yellow (#ffc000 / #ffb300) | Red (#d44d3e) | Different highlight color |
| Invalid dep color | Red dashed (#dc043b) | Red dashed (#e67086) | Close but different red |
| Hover delay | 50ms debounce | None | Native debounces hover |

### Dependency Handles (Creation UI)

| Property | Airtable Native | Custom Extension | Gap |
|----------|----------------|------------------|-----|
| Source handle size | 8px default, 12px on hover | 4px default, 8px on hover | Handles much smaller |
| Source handle style | White bg, light-gray border, blue when active | Blue circle with white border | Different visual design |
| Handle shadow | rgba(45,127,249, 0.3-0.5) blue glow | None | Missing glow effect |
| Destination indicator | 12px blue filled node on target left edge | None visible | No drop target indicator |
| Drag preview | Blue line (#166EE1) following mouse | Gray line from bar edge | Different ghost arrow color |
| Handle fade animation | 120ms ease-in fade | CSS transition opacity | Close |

### Header & Grid

| Property | Airtable Native | Custom Extension | Gap |
|----------|----------------|------------------|-----|
| Grid line color | #cccccc | #f0f0f0 (non-day), #ebebeb (day) | Custom grid lines much lighter |
| Weekend highlighting | rgba(0,0,0,0.035) fill + #dddddd stroke | rgba(0,0,0,0.015) | Native weekends more visible |
| Chart background | #f9f9f9 | #ffffff (white) | Different base background |
| Today marker | Blue circle (5px) in header + vertical line | Red vertical line (2px) + triangle | Different today line style/color |
| Primary axis height | 44px | 48px (day: 64px) | Close |

### Sidebar / Left Panel

| Property | Airtable Native | Custom Extension | Gap |
|----------|----------------|------------------|-----|
| Default width | 300px | ~420px (1/3 of window) | Custom wider by default |
| Min width | 60px | 200px | Custom can't collapse as small |
| Max width | ~50% viewport | 50% viewport | Same |
| Resize handle | ViewSidebarResizeBar component | 5px div with animated grip | Different UX feel |
| Group indentation | 16px per level | 20px per level | Slightly different indent |
| Cover images | Supported (24-114px sizes) | Not supported | Missing cover image feature |
| Row dividers | Box shadow: 0 2px rgba(0,0,0,0.1) | 1px solid border-subtle | Different divider style |

### Group/Rollup Bars

| Property | Airtable Native | Custom Extension | Gap |
|----------|----------------|------------------|-----|
| Height | 6px (thin summary bar) | 4px | Custom thinner |
| Color | Inherits from group color | #bcbec3 / #8b8d94 | Custom uses fixed gray |
| Position | In group header lane, above records | In row, centered | Different placement |

---

## II. INTERACTION / UX DIFFERENCES

### Record Bar Interactions

| Interaction | Airtable Native | Custom Extension | Gap |
|-------------|----------------|------------------|-----|
| Click bar | Opens record detail/expansion view | Does nothing (double-click to open) | Single-click vs double-click |
| Double-click bar | N/A (single-click opens) | Opens record via expandRecord() | Different primary action |
| Hover bar | Shows drag handles with 120ms fade-in | brightness(1.05) filter, shows resize handles | Native has more distinct handle UI |
| Right-click bar | Context menu: Expand record, Delete record, multi-select items | Context menu: Open record, predecessors list | Different context menu content |
| Multi-select | Ctrl/Cmd+Click to add/remove from selection | Not supported | Missing multi-select |

### Drag & Drop

| Interaction | Airtable Native | Custom Extension | Gap |
|-------------|----------------|------------------|-----|
| Move bar | Drag center handle, ghost outline (2px dashed), snaps to day boundary | Drag entire bar via @dnd-kit, ghost at original position (0.3 opacity dashed) | Similar but different ghost styling |
| Resize left edge | 10px handle, col-resize cursor, changes start date only | 2px handle, ew-resize cursor, changes start date | Handle much narrower |
| Resize right edge | 10px handle, col-resize cursor, changes end date only | 2px handle, ew-resize cursor, changes end date | Handle much narrower |
| Drag between groups | Can drag record between grouping lanes | Not supported | Missing cross-group drag |
| Autoscroll during drag | Horizontal + vertical autoscroll near edges | Horizontal autoscroll only | Missing vertical autoscroll |
| Snap behavior | Snaps to day (or hour if time-enabled), workday-aware | Snaps to nearest day | Missing time precision and workday support |

### Dependency Creation

| Interaction | Airtable Native | Custom Extension | Gap |
|-------------|----------------|------------------|-----|
| Initiate | Drag from 12px circle at bar end (hover to reveal) | Drag from 4px circle at bar bottom-right | Smaller, less discoverable handle |
| Ghost line | Blue line (#166EE1) following cursor | Gray line from bar edge to cursor | Different visual feedback |
| Drop target | Blue filled 12px node appears on destination left edge | No visible target indicator | Missing drop target UI |
| Dependency type | Creates with type based on source/destination points | Always creates FS | Can't create SS/FF/SF interactively |
| Delete dependency | Hover arrow in delete mode, red X icon on midpoint | Not supported via UI | Missing dependency deletion |
| Edit dependency metadata | Click arrow to open metadata popup (in FIXED reschedule mode) | Not supported | Missing dependency editing |
| Permissions | Checks isDependencyDraggable, separate create/delete/edit perms | Basic permission check | Less granular permission model |

### Dependency Interaction

| Interaction | Airtable Native | Custom Extension | Gap |
|-------------|----------------|------------------|-----|
| Click on arrow | Opens dependency metadata popup (FIXED mode) or does nothing | No click handling | Missing arrow click interaction |
| Hover on arrow | 50ms delay, stroke widens, color changes per mode | Instant, stroke widens, turns blue | Different hover behavior |
| Delete mode | Gray turns red, X icon appears on midpoint, click to delete | Not available | Missing dependency delete UI |
| Connected row highlight | Source + destination rows highlight on arrow hover | Source + destination arrows highlight | Similar concept, different scope |

### Keyboard Navigation

| Shortcut | Airtable Native | Custom Extension | Gap |
|----------|----------------|------------------|-----|
| Arrow Up/Down | Standard (via accessibility) | Navigate rows | Custom has more keyboard nav |
| Arrow Left/Right | N/A explicitly documented | Collapse/Expand or navigate to parent | Custom has tree navigation |
| Enter | Next search result | Add sibling record / activate add row | Different function |
| Space | N/A | Open record detail | Custom adds this |
| Tab | Standard tab order | Indent/outdent subtask | Custom adds indent/outdent |
| +/- | N/A | Zoom in/out | Custom adds this |
| T | N/A | Scroll to today | Custom adds this |
| F | N/A | Fit to screen | Custom adds this |
| ? | N/A | Show keyboard help | Custom adds this |
| Delete/Cmd+Backspace | N/A (via context menu) | Delete selected record | Custom adds this |
| Ctrl+Z/Cmd+Z | Undo (via Hyperbase core) | Not supported | Missing undo |

### Scrolling & Navigation

| Feature | Airtable Native | Custom Extension | Gap |
|---------|----------------|------------------|-----|
| Scroll animation | d3-interpolate with easeCubic, 300ms | Instant (scrollBehavior: auto) | No smooth scroll animation |
| Scroll-to-today | Positions at 1/3 from left, animated | Positions at 1/3 from left, instant | Missing animation |
| Scroll-to-item | Auto-scroll on search/select with proportional positioning | scrollIntoView with nearest/smooth | Different positioning logic |
| Mouse wheel | Horizontal scroll via deltaX/deltaY detection | Native browser scroll | Less controlled scroll |
| Infinite scroll | N/A (bounded by date range + padding) | Extends 90 days when near edge | Different approach |

### Selection

| Feature | Airtable Native | Custom Extension | Gap |
|---------|----------------|------------------|-----|
| Single select | Click record bar | Click row in task list | Different click target |
| Multi-select | Ctrl/Cmd+Click | Not supported | Missing multi-select |
| Selection visual | Possible highlight on bar | Blue left border on row + active bg color | Different visual treatment |
| Selection scope | Records (bars) | Rows (task list rows including groups/add rows) | Custom selects more item types |

### Expand/Collapse

| Feature | Airtable Native | Custom Extension | Gap |
|---------|----------------|------------------|-----|
| Toggle | Click caret on group header | Click caret on any row with children | Same concept |
| Animation | Caret rotates 45deg | Caret swaps between CaretRight/CaretDown icons | Different animation |
| Default state | Expanded | Expanded (level <= 2) | Close |
| Persistence | Via viewState (persisted server-side) | Via localStorage | Different persistence |
| Expand/collapse all | Not visible in UI (maybe via menu) | Via context menu + keyboard | Custom has this accessible |

---

## III. FUNCTIONALITY DIFFERENCES

### Core Features

| Feature | Airtable Native | Custom Extension | Status |
|---------|----------------|------------------|--------|
| Dependency types (FS/SS/FF/SF) | All 4 supported | All 4 supported (read-only) | Partial - can't create SS/FF/SF interactively |
| Critical path | Yellow highlighting, computed server-side | Red highlighting, computed client-side (CPM) | Different colors, different computation |
| Auto-rescheduling | FIXED mode + auto-propagation modes | Not supported | Missing - major feature gap |
| Dependency metadata popup | Click arrow to see/edit lag, type, etc. | Not available | Missing dependency editing |
| Dependency deletion | Hover + click red X on arrow | Not available via UI | Missing |
| Click-drag to create record | Drag on empty timeline area | Not supported | Missing |
| Record width modes | Fit to content, Fixed pixels, Expand to fill | Fixed (based on dates) | Missing flexibility |
| Workday configuration | Hide weekends, workday-aware snapping | No workday support | Missing |
| Time precision | Hour-level precision when time enabled | Day-level only | Missing |
| Custom quarters | Configurable start month + names | Quarter zoom level only | Missing customization |
| Print/Export | SVG export, print mode with simplified styling | Not supported | Missing |
| Undo/Redo | Supported via Hyperbase core | Not supported | Missing |
| Search | Find bar with result navigation, highlighted rows | Not supported | Missing |

### Data & Configuration

| Feature | Airtable Native | Custom Extension | Status |
|---------|----------------|------------------|--------|
| Color source | Any row-level color field (computed per record) | Single select field only | Limited color source |
| Label columns | Multiple configurable columns with formatting | Name only (on bar), sidebar columns separate | Less flexible bar labels |
| Label lines | 1-4 configurable lines on bar | Single line only | Missing multi-line labels |
| Cover images | Supported in sidebar (24-114px) | Not supported | Missing |
| Field formatting | Bold/italic/underline per column | None | Missing |
| Grouping fields | Any field type for grouping | Fixed 3-table hierarchy (Project > Task > Subtask) | Different data model |
| Date range bounds | Auto-calculated or user-specified static range | Auto-calculated + infinite scroll | Different approach |

### Permissions & Safety

| Feature | Airtable Native | Custom Extension | Status |
|---------|----------------|------------------|--------|
| Granular drag permissions | Separate start/end/entry/dependency drag permissions | Basic table-level permission checks | Less granular |
| Delete confirmation | Context menu with permission check | Keyboard delete with permission check | Different UX |
| Dependency create permission | Dedicated permission check | Basic table write check | Less specific |
| Read-only mode | Full read-only with hidden handles | Hides drag handles | Similar |

### Layout Algorithm

| Feature | Airtable Native | Custom Extension | Status |
|---------|----------------|------------------|--------|
| Collision detection | Records stacked vertically when overlapping | Not implemented (bars overlap) | Missing collision handling |
| Lane computation | Multi-row lanes when records overlap | Single row per item | Missing |
| Gutter rendering | Extra space for backward dependency routing | No gutter | Missing |
| Group summary position | Dedicated header lane above group records | Inline rollup bar in group row | Different placement |

---

## IV. SUMMARY: TOP PRIORITY GAPS

### Critical (Core functionality missing)
1. **Click-drag to create records on timeline** - Native lets you drag on empty space to create a record with dates
2. **Dependency deletion via UI** - No way to remove dependencies
3. **Dependency creation for all types** - Can only create FS interactively
4. **Auto-rescheduling** - When predecessor moves, successors should optionally auto-adjust
5. **Bar collision/stacking** - Overlapping bars stack vertically in native, overlap in custom
6. **Undo/Redo** - No undo support for any operations

### High (Significant UX differences)
7. **Single-click to open record** (native) vs double-click (custom)
8. **Multi-select** (Ctrl/Cmd+Click) for bulk operations
9. **Dependency metadata editing** (click arrow to see/edit lag, type)
10. **Drag handles too small** - 2px resize handles (native uses 10px), 4px dep handle (native uses 8-12px)
11. **Missing drop target indicator** during dependency creation
12. **No search/find** functionality
13. **Smooth scroll animations** missing (native uses eased animations)
14. **Dark mode** not supported

### Medium (Polish & completeness)
15. **Bar dimensions** - Custom bars (22px) shorter than native (28px)
16. **Grid/background styling** - Different grid line colors, no chart background color
17. **Today line** - Red vs native blue, different marker style
18. **Critical path color** - Red vs native yellow
19. **Label gradient fade** - Text truncates hard instead of fading
20. **Weekend highlighting** too subtle
21. **Workday configuration** missing
22. **Print/export** not supported
23. **Cover images** not supported
24. **Custom quarter configuration** missing
