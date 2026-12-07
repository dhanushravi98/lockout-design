# Changelog

## v0.9.25 (draft)
- New screen: screens/Dispatch Home - Drill Banners.dc.html, the dispatch notices for scheduled drills: scheduled, 24 hours before, running (with a live dot), rescheduled and cancelled. Spec in specs/Drill Banners.md. 
- New component: Drill banner (components/DrillBanner.dc.html, docs/drill-banner.json, category Feedback). Five kinds: scheduled, upcoming (24 hours before), running (live dot), rescheduled, cancelled. Uses Pill solid xs, Icon and Button. The reference screen keeps its own inline copy and was not changed.
- Dispatch Home: now uses the Drill banner component, below the Secure Mode alert and above the news strip, seeded with a running and a scheduled banner (demo data). The demo row is not included.

## v0.9.24 (draft)
- New screen: screens/District Home - Device Health.dc.html, the District Home with device health. A primary split button Do a health check (the chevron part opens a settings pane to schedule the daily automatic check) and Check this facility on each row; a health row under each facility with the last updated time, healthy, low battery and offline counts (icons and numbers, tooltips on every status), a 10 second result and a Missed in the last check log; expandable details by device type with a needs attention list and Report an issue. A floating progress card follows the check through the backend steps (waiting, assigned, collecting, paused, saving, completed, failed), can be hidden to a small pill, and shows a "taking longer than usual" notice. Spec: specs/Device Health.md. The backend does not poll on a schedule yet.
- Stat card: new optional prop compact (stacks the icon above the number below 150px wide). Off by default.
- Facility row: new optional props logoSize (default 52) and viewMode ('button' | 'chevron'). Defaults leave existing rows unchanged.

## v0.9.23 (draft)
- Status: all 21 components that were In review are now Approved (docs/*.json). No props or values changed.
- README: corrected the component count (45, all Approved) and documented that support.js has two copies (root and components/) that must stay identical.

## v0.9.22 (draft)
- School screen: new Schedule a drill button and overlay. Two tabs (Schedule, Upcoming and past) in the standard grey tab bar. A school chooses Lockdown, Secure mode or both, a future date and start time, a duration window (30 minutes, 1 hour, 2 hours) and optional notes for dispatch. Drills are Scheduled, Running, Completed or Cancelled; scheduled drills can be edited (Cancel while editing returns to the list) or cancelled with confirmation; every change tells dispatch (dispatch side not built, see specs/Scheduled Drills.md). Only the panel under the tabs scrolls.
- Chip: new prop tone ('error' | 'warning'), used for the Lockdown (red) and Secure mode (yellow) chips.
- School screen catches up with earlier changes: contact type Primary or Secondary (max 3 each), red danger Delete buttons and confirmations, Wi-Fi Delete after password verification, section headers keep their fill while open.

## v0.9.21 (draft)
- Service requests are now three steps: Created, In progress, Resolved. Action needed is a pause on In progress. The assignee is shown beside the title, not as a step. Progress steps defaults to three steps.
- New screens: Ticket Inbox and Services Dashboard (support side, screens/). Dashboard: New requests, Open requests and Overdue stat cards, Recent requests, Overdue, Workload by person, Activity, Create request dialog. Inbox: three stat cards (Waiting on school, In progress, Overdue), search and status chips, 5 / 10 / 25 rows per page, summary panel with Message to school and Internal note, full request page, Back to Services, optional visit-time request for the school.
- School Requests - Self Service: attachments are part of the Activity with a preview and a preview dialog (the Photos section is gone); Attach a file is a link button; requests, Needs attention and History log use the three-step pipeline.
- Timeline: an event's attachment shows as an image thumbnail or a file chip and opens a preview dialog.
- Comment box: Attach a file is a Link button.
- Pagination: new props controlled (parent owns the page) and hidePerPage.
- New folder specs/ with three functional specs.

## v0.9.20 (draft)
- New components (all In review): Progress steps (numbered steps with a Waiting state), Timeline (events with dots and a line, newest first, optional file), Collapsible bar (icon, title, hint and a round chevron; the content slides open), Side panel (slide-in summary with header, scrolling body and footer buttons) and Comment box (comment field with an Attach a file button, one file up to 3 MB).
- New screen: School Requests - Self Service (screens/), the services page at school level for Bath Middle School, for schools that fix their own devices or ask for a technician. Tabs: Requests (search, status chips, table with a status pill, pagination with rows per page, a summary panel and a full request page with a five step progress line, Created, Assigned, In progress, Technician out and Resolved, plus Action needed, a timeline, comments with image attachments up to 3 MB, devices with rooms and photos), Needs attention (devices that need a report, with a count badge) and History log. It has a collapsed Fix it yourself bar and a Suggest a time for the visit block when a technician asks.
- Report an issue overlay (Service Request Classic): optional Photos on the review step (images only, 3 MB each); onSubmit sends deviceList, comments, contact, photos and by in addition to the earlier fields.
- Maintenance Mode screen: turning the mode off opens a Maintenance summary dialog: stat cards (checked, replaced, comments), a Replacements and notes table with its own scroll, the devices checked with no issues as icon counts, and Email report pinned in the footer.
- Link button: new prop iconPosition ('left' | 'right'); right with a caret is used for View steps.
- Modal shell: new prop hideCloseButton (hides the top × while onClose still closes on the backdrop).

## v0.9.19 (draft)
- Trainings page updated: no Next up or Start here; the progress (small) sits at the right of the role chips row; tab icons go solid when selected; no Handout on the Violence Prevention and Response cards or dialog; video cards 20% bigger.
- Progress bar: new size prop ('md' | 's'). s is a small count with a 4px bar.

## v0.9.18 (draft)
- Focus ring is now keyboard-only (:focus-visible) on Button, Icon button, Chip, Tab, Checkbox, Radio and Link button. It no longer stays on a control after a mouse click. Text field is unchanged. Forced state="focus" in the docs still shows the ring.

## v0.9.17 (draft)
- New screen: screens/District Texting.dc.html. Texting Options with SMS and Email tabs and a one-line tip beside the tabs. SMS is set per district: SMS Enabled checkbox (asks for confirmation in a Modal shell), Add a contact with name, phone, Low priority (Yes or No) and the alerts that contact receives (critical alerts always; Low Battery alerts too when Low priority is Yes). Email is set per facility: choose a facility, add email addresses. Both lists are held in the page only.
- Icon button: new variant "danger" (red icon on a light red fill, for Remove or Delete icons). Removing a contact or email asks for confirmation in a Modal shell with a red button.
- Tab: new prop iconWeight ('regular' | 'fill').

## v0.9.16 (draft)
- Grouped list modal: optional alert status pill per row (status, statusVariant) and optional group pagination (paginated, per, page, perOptions, onPage, onPer). Groups without paginated keep the Show more button.
- Dispatch screen: dialog titled District List, 672px wide, per-facility alert status pill, 5 facilities per page in each district, cards show "N Districts".

## v0.9.15 (draft)
- Profile card: clicking the card opens a menu above it with Account preferences and Logout (new props onAccount and onLogout); the gear opens it too. Sidebar passes both through.
- Dispatch School: the per-page chevron in the table footer is now the same 12px grey icon the Pagination component uses, centred beside the number (it was a text glyph that sat low).

## v0.9.14 (draft)
- New screens for the dispatch role: Dispatch App (shell with a menu that stays put), Dispatch Home (county districts and security events), Dispatch District (schools, Facility map link, district security events), Dispatch School (read-only; Recent Alerts with safety alerts only, and Facility Information). Side menu: Dispatch Home and Districts. Districts use the building-office icon; schools use buildings.
- Facility row: new optional props subtitle, showHealth, onMap and onRowClick; device counts are optional (the row uses three columns without them). Existing rows are unchanged.
- Stat card: minimum height 88px.
- Facility map dialog: Modal shell showing the school's map image from its facility record (placeholder until wired). Nothing is uploaded by the user.

## v0.9.13 (draft)
- New: Grouped list modal (In review). A dialog with a search box and collapsible groups of rows, each group showing 10 rows with a Show more button. Built on Modal shell, Text field, Section header and Button.
- Dispatch screen: the Facilities List overlay is built on Grouped list modal and uses library styling throughout. Districts start collapsed; opening one closes the others.
- Section header: the chevron is a round button.

## v0.9.12
- New: Progress bar, Training card and Video modal (all In review). Progress bar is a count with a thin bar; Training card is one video with a gradient cover, status pill, play badge, title, Watch and optional Handout; Video modal is a Modal shell with a 16 / 9 player, Handout, Open on YouTube, Mark as complete and Next training.
- New screen: screens/Trainings.dc.html. Program tabs (Lockout Smart System, Violence Prevention and Response) with an icon and a count, a progress strip with a Start here / Next up button, a Show row of role chips (Administrators, Teachers and faculty, Students, For all roles; the page opens on the first chip) and cards with a light gradient cover, a status pill, a Watch button and, when available, a Handout button, both at the right of the card. The whole card opens a video modal with a Handout button, Open on YouTube, Mark as complete (toggles back to not complete) and Next training. Coming soon cards are not clickable.
- Button: new size prop (lg 46, md 40, sm 34, xs 28). Default lg changes nothing on existing screens.
- Tab: new iconName prop for a Phosphor icon.
- Modal shell: new hideCancel prop.

## v0.9.11 (draft)
- New: Stat card, Activity row, Device counts and Facility row (all In review), in the Cards category. Facility row is one school in a district list (logo, name, attention link, alert pill, device counts, recent lockdowns, View) and rearranges itself as its own width shrinks; Device counts collapses from four counts to two plus a +2 button to a single N devices button; Stat card is a headline number with an optional action badge; Activity row is one line of a Recent activity list.
- New screen: screens/District Home.dc.html, for the district admin login, built from these components. School logo and name header with My requests and Report an issue; Secure Mode banner with a pulsing alert pill on the school row; news banner; stat cards; Facilities and Recent activity. Attention items open a list with a Raise request action that opens the Service Request overlay on its review step with the devices chosen; submitted requests appear under My requests and in Recent activity, and the school row shows a request-raised pill that collapses to a check after 10 seconds.
- Sidebar and Nav item: items can be disabled (Assessments and Emergency Prep are disabled on this screen; Reports is removed from the district menu).
- Profile card: gear button and an unclipped last-login line.
- Link button: new tone prop ('warning'). Pill: text centred.
- Service Request Classic: new props preset and onSubmit.

## v0.9.10 (draft)
- New: Toast (In review). Pop-up confirmation with a round navy icon, title, optional second line and close button; floating places it at the top centre of the page.
- New: Mode button (In review). Round outlined icon button that grows into a primary Button with a label and green dot while a mode is on (Maintenance Mode).
- New: Rich text field (In review). One-line comment box that grows while typing and collapses when left; toolbar for bold, italic, underline and lists; paperclip for images only, 3 MB each.
- Icon button docs: weight and disabled props listed.
- New screen: screens/School Screen - Maintenance Mode.dc.html. Maintenance Mode on Tablet List, Smart Boot, Pull Box and Smart Light adds Checked, Replaced and Comments columns.

## v0.9.9 (draft)
- New: Contact card (In review). One contact with role, Primary or Secondary pill, name, phone and an outline Edit button; edit mode takes the fields as children, stacks Save and Cancel and puts Delete in the bottom right corner.
- New: Notice (In review). One-line success or error feedback bar with an optional close button.
- Button: new variant "danger" (fill #fef2f2, text #b91c1c, border #fecaca) for destructive actions.
- BREAKING (visual): Text field default is now a rectangle with 8px corners (was a pill). Pill stays available as shape="pill". Fill is white; hover darkens only the border; focused fields fill #eaeef5. Hover and focus are tracked inside the component, which also fixes a border that stayed dark after hover.
- Pill: new size "xs".
- Section header: keeps a light fill while its section is open.
- Modal shell and Confirm dialog: new prop confirmVariant; delete confirmations use "danger".

## v0.9.8 (draft)
- Compact School screen for 13-inch laptops (new screens/School Screen Adjusted.dc.html). Breadcrumb, school strip, tabs row, search and filter row and pagination footer are shorter. Device count removed from the school strip. Secondary links sit edge to edge.
- Tab: padding 11px 14px 12px becomes 6px 14px 7px; tab bar top padding 10px becomes 7px.
- Pagination: padding 14px 20px becomes 11px 20px.
- New: Link button (In review). The quiet secondary link with an icon for Site Map, Trainings, Emergency Prep and Assessments. Icon turns solid and a light background appears on hover.
- Compact values for the School screen are listed in Foundations.

## v0.9.7 (draft)
- New: Modal shell (Approved). The frame for dialogs: backdrop, white box, title with optional icon, scrolling body, footer with Cancel and a primary button.
- Confirm dialog and the Add Wi-Fi network and Add contact dialogs are built on Modal shell. Fields inside dialogs are 44px (the Confirm dialog password field was 46px).
- Still to build: dropdown with checkboxes, review layout. The Facilities List modal in the Dispatch screen is still inline; move it onto Modal shell later.

## v0.9.6 (draft)
- Library: removed the duplicate queued "Modals and overlays" tab (the real category with Confirm dialog stays). Still to build: modal shell, dropdown with checkboxes, review layout.
- All components Approved. The 10 that were In review (Icon button, Section header, Confirm dialog, Sidebar, Nav item, Nav divider, Sidebar toggle, Profile card, Avatar, Tooltip) are now signed off in their docs/*.json. Every library component is Approved.
- Screens: School Screen updated to the current design (Button, Icon, Text field, Icon button, Section header, Confirm dialog). The Dispatch menu item opens the Dispatch screen.
- Dispatch: Facilities List modal is an accordion (districts open one at a time).
- School Screen, Facility Information: four collapsible sections that open one at a time (Facility overview, Facility details, Direct contacts, Wi-Fi networks). Section headers are 50px (compact). Inline edit with Cancel and Save per section, Direct contacts edit per contact (Role, Name, Phone) with add and delete, Wi-Fi networks with add, show password (verify dialog) and update password. Every save shows a confirmation bar that closes after 10 seconds. Saved values are held in the page only.
- Section header: new compact prop (50px row); the action button shows only while the section is open.

## v0.9.5 (draft)
- New: Icon button, Section header, Confirm dialog (all In review).
- TextField: new type prop ('text' | 'password'). Not breaking.
- New screen: Dispatch (screens/Dispatch Screen.dc.html) with the Facilities List modal, grouped by district in collapsible Section headers. Each district shows 10 facilities in a scrolling box with a Show 10 more button.
- Screens: School Screen and the Report Issue overlay updated to the current design. They import library components (Button, Icon, Text field, Icon button, Section header, Confirm dialog). The Dispatch menu item opens the Dispatch screen.
- support.js: components can load from another folder (component-dir meta) and from a path. Not breaking.
- Confirm dialog docs: playground now has a password field placeholder control (on by default), so the password field shows in the preview.
- Text field docs: playground gains Type (text / password) and Value controls, so the password option can be seen in the preview.
- Housekeeping: README registry wording, docs/index.json version, removed components/INSTRUCTIONS.md.

## v0.9.3 to v0.9.4 (draft)
The Navigation components below were In review here and are Approved as of v0.9.6.
- Sidebar (new component). The main menu: logo and product name, Nav item groups split by Nav dividers, Profile card at the foot and Sidebar toggle on the right edge. 264px expanded, 80px collapsed. In the new Navigation category.
- Nav item (new component). One menu destination (icon and label, fully rounded row) with an active state; collapsed it is a 44px icon-only circle with its label in a Tooltip. In the Navigation category.
- Nav divider (new component). A thin decorative rule between groups of nav items. In the Navigation category.
- Sidebar toggle (new component). The flap on the sidebar's right edge that collapses and expands the menu. In the Navigation category.
- Profile card (new component). The signed-in person at the foot of the sidebar: Avatar, full name and last login; collapsed shows only the Avatar. In the Navigation category.
- Avatar (new component). A person's initials in a navy circle (36px in the sidebar profile, 44px on the user card). In the Navigation category.
- Tooltip (new component). A one-line label for an icon-only control, shown on hover and keyboard focus. In the Navigation category.
- Icons: the hand-drawn SVG icons inside the shared components now use the Icon component (Phosphor). Checkbox check (check), Chip and Dropzone remove (x), Dropzone upload (upload-simple, regular), Pagination per-page chevron (caret-down) and Prev / Next (caret-left / caret-right, were text ‹ ›), User card counter (caret-up) and open button (caret-right), Icon explorer category dropdown (caret-down). Sizes and colors unchanged; small controls use bold to match the old 2.4 to 3px strokes. Pagination Prev / Next gain a 4px gap between icon and text. Props unchanged. Screens not changed.
- Playgrounds: new icon picker control (search and pick from the Phosphor icon library only). Used by Button, Chip, Pill and Icon.
- Icon picker: icons in the field and the grid are shown in Phosphor fill.
- Button, Chip and Pill: icons are now drawn in Phosphor fill (was regular), matching the picker. Size and color unchanged.
- Icon: fixed icons sitting 1px high beside text (Button, Chip, Pill). The glyph is now a block exactly `size` px square, so its wrapper no longer adds 2px of line space below it. Sizes and colors unchanged.
- BREAKING: Button, Chip and Pill `icon` now takes an icon library name (e.g. "wrench") instead of SVG path data, and draws it with the Icon component (Phosphor regular, same 18px / 14px size, color follows label). No screens imported these components, so none needed changes.
- Button: fixed real hover, pressed and focus, which never showed. support.js does not fill {{ }} values in style-hover/active/focus, so the rules were empty. Button now sets those states with fixed classes (same values).
- Button playground: added a State control (default, hover, pressed, focus). Icon controls are now Icon (Off, On), then Icon position and Icon name, shown only when Icon is On.
- Chip and Pill playgrounds: Leading icon (Off, On), then Icon name when On.
- Playgrounds: a control can set "when": "<prop>" to show only while that control is on.
- Component Library: content column now spans the full width beside the sidebar (was capped at 920px).
- Button: renamed variants filled, outlined, ghost to primary, secondary, tertiary. Values and states unchanged.

## v0.9.2 (draft)
- Icons: Icon component (Phosphor, six weights) and Icon explorer (search, weight, size, color, category, copy code).

## v0.9.1 (draft)
- Chips, pills and badges rebuilt as four components: Chip (clickable: toggle, removable, icon, count), Chip group (single or multi select), Pill (read-only text or status, optional dot or icon), Badge (count or dot, inline or corner).
- BREAKING: Pill no longer takes `count` or `onClick`. Use Badge for counts and Chip for anything clickable.
- Library category renamed to "Chips, pills and badges".
- Chip: fixed lost right padding after toggling removable off, and lost border color after leaving a forced state. Padding and border are now set without mixing shorthand and longhand. Values unchanged.

## v0.9.0 (draft)
- Component Library: Foundations (color scales), Buttons, Pills and chips, Form fields (text field, text box, checkbox, radio, drag and drop), Tabs, Cards (user card), Tables and pagination.
- Shared components in components/: Button, Pill, Chip, TextField, TextArea, Checkbox, Radio, Dropzone, Tab, UserCard, DataTable, Pagination.
- Screens: School Screen, Service Request overlay, User Management.
- Emails: service request (with and without requests), suggestion.
- Not yet in the library: Modals and overlays, Icons, device card.
