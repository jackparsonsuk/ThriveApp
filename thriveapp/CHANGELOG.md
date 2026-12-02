# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [3.8.0] - 2026-12-02

### Added
- **All-Time Session Totals**: Analytics now has an All Time section showing how many sessions have taken place since the app began, in total and split into gym, PT and group sessions. Only confirmed sessions that have already started are counted. A group class counts once, however many members were booked into it.

### Changed
- **Block Out Time In 15-Minute Steps**: PTs can now block out any length of time, from 15 minutes up to 16 hours, using − and + buttons that move in 15-minute steps. There are also quick picks for 1, 2, 4 and 8 hours. Lengths like 5h 15m now work, including for repeating blocks.

## [3.7.0] - 2026-11-04

### Added
- **Bonfire Night**: From 1 to 7 November screen titles carry a 🎆, the Dashboard says "Happy Bonfire Night" and your next session becomes your next *sparkling* session. A few fireworks go off over the Dashboard greeting when you open it — tap the 🎆 to set them off again. They don't play if your device is set to reduce motion. Admins can force Bonfire Night on from Admin → Settings, and anyone can turn it off for their own device from Profile → Appearance.

## [3.6.0] - 2026-10-23

### Added
- **Your Bookings In Your Own Calendar**: Everyone can now add their Thrive bookings to Apple or Google Calendar from the Profile tab, not just PTs. Members see their gym sessions, PT sessions and group classes, with PT requests that haven't been accepted yet shown as tentative. It stays up to date as bookings are made, moved or cancelled.

### Changed
- **Week View Always Starts On Monday**: The PT week view now always shows the week from Monday. Phones held upright show Monday to Friday, or the whole week for PTs who work weekends. Turn the phone sideways to see Monday to Sunday, with the booking panel beside the grid instead of over it. The installed app can now rotate.

## [3.5.0] - 2026-10-23

### Added
- **Add Thrive To Your Home Screen**: Thrive can now live on your phone's home screen and open full screen, like an app. Profile → Get the App shows the steps for iPhone and Android, and on Chrome there's a one-tap Install app button. The guide disappears once you're using the installed app.

### Changed
- **Faster Loading**: The app downloads about 40% less when it first opens, and each screen loads only when you open it. The Dashboard fetches everything at once instead of one piece at a time, so it's ready sooner, especially for PTs with lots of clients.
- **Your Profile Stays Up To Date**: Changes to your profile, like being assigned a PT, now show on every screen straight away without a refresh.
- **Security And Reliability Updates**: Updated the app's and the booking emails' underlying libraries to fix known security issues, and added automated checks of the booking rules that run before every website update.

## [3.4.0] - 2026-10-23

### Added
- **Seasonal Themes**: Thrive gets into the spirit of the season. From 17 to 31 October screen titles carry a 🎃, the Dashboard says "Happy Halloween" and your next session becomes your next *spooky* session; through December it is 🎄, "Merry Christmas" and *festive* sessions. Colours stay Thrive Orange. Admins can leave it on Auto, switch it off, or force either season from Admin → Settings, and anyone can turn it off for their own device from Profile → Appearance.

## [3.3.0] - 2026-10-23

### Added
- **Your Sessions In Your Own Calendar**: PTs can add their Thrive sessions to Apple or Google Calendar from the Profile tab. It's a calendar you subscribe to, so confirmed sessions, pending requests, blocked time and the classes you run stay up to date as they're booked, moved or cancelled. The link is private, and Reset link replaces it if it's ever shared by mistake. Google Calendar can take a few hours to show changes.
- **Week View (Trial)**: PTs can see their week as a calendar grid from the Schedule tab, with sessions, requests, blocked time and classes laid out by day and hour. Tap an empty hour to book a client or block the time, move it 15 minutes at a time or change its length, and see straight away if it clashes with you, the client or the gym. Tap a booking to accept or decline a request, move a session, or remove a block. Phones show three days at a time; wider screens show the whole week.

## [3.2.0] - 2026-10-21

### Changed
- **Clearer Reasons Around Your Own Bookings**: When picking a PT time, an hour-long request or session no longer makes the slots around it look like extra bookings. Only the time it starts at says "You already requested this time" or "You have a session booked"; the slots before it say "Runs into your 09:00 request" and the ones during it say "Overlaps your 09:00 request" (or "session").

## [3.1.0] - 2026-10-20

### Added
- **Reschedule PT Sessions**: PTs can move a session to a new time from the Dashboard or the Admin schedule, instead of cancelling it and booking again. Moving one session in a recurring series leaves the rest of the series where it was.
- **Emails When A PT Books For You**: Clients now get a confirmation email with a calendar invite when their PT books a session for them, one email for a new recurring series, and an updated invite when a session is moved.

## [3.0.0] - 2026-10-13

### Changed
- **A Redesigned App**: Every screen now uses the same buttons, inputs, switches, tabs and lists, so things look and behave the same wherever you are. Disabled buttons are grey instead of a faded orange, secondary buttons are visible in light mode, and booking types keep one colour throughout (orange for PT, blue for gym, purple for groups).
- **Booking Times Are Easier To Scan**: The Gym, PT and Group booking screens group times into Morning, Afternoon and Evening, show when each session would finish, and use a lighter day picker.
- **The PT Screen Is Split Into Tabs**: Clients, Schedule and My Training each get their own tab, so requests and clients are no longer buried under working hours and setup. The PT code is a compact card with a Copy button, and repeat and block-length options wrap instead of running off the screen.
- **A Compact Admin Schedule**: The day is now a timeline that fits in a couple of screens, jumps to the current time, lists each booking once, and has block and unblock controls on each row. Members are compact rows, and the History breakdown shows the top five clients with an option to see the rest.
- **A Cleaner Analytics Screen**: One header, consistent colours, 24-hour times, and labels that no longer break mid-word.
- **Back Links**: Gym, PT and Groups have a link back to the Dashboard, and every sub-screen links back to where you came from.
- **A Calmer Dashboard**: The announcement banner no longer looks like an error, and the duplicate booking buttons under an empty calendar are gone.
- **Booking Only Active Clients**: PTs can only book sessions for active clients. Move a client back to Active to book them.

### Fixed
- **Expired PT Requests**: Requests whose time has already passed sit in their own "Missed" list with a Dismiss button, instead of being offered for approval.
- **Clipped Tab Labels**: The bottom tab labels were cut off on the web.
- **Hidden Content Behind The Tab Bar**: On iOS the last item in a list could sit behind the tab bar.
- **Wrong Day In The PT Date Picker**: Jumping to a date on the PT screen could land on a different day.
- **Invisible Sign-Up And Password-Reset Errors**: On the web these errors were never shown. They now appear on the page.
- **Confirmation Dialogs**: "Cancel this session" and "Cancel the whole series" no longer look the same, and custom button labels are respected.

## [2.10.1] - 2026-09-01

### Fixed
- **"Your PT Is Booked" On Hours They Were Free For**: When a requested hour ran into the trainer's next commitment, the slot said they were booked — which read as though the time itself was taken, and clients skipped the run-up hours rather than asking about a shorter session. Those slots now say the trainer has less than one hour available, and only hours that genuinely fall inside a booking still read as booked.

## [2.10.0] - 2026-08-18

### Added
- **Active And Inactive Members**: Clients who have left, or who are taking a break, can now be moved out of the working list instead of sitting in it indefinitely. "Your Clients" on the PT screen splits into Active and Inactive tabs, and each row has a one-tap control to move a client between them. Admins get the same split under Members, plus an Active Member switch on each member's detail page. Marking someone inactive is purely a filing change — their history, their login and their existing bookings are all untouched, and switching them back restores everything.

### Fixed
- **PT Screen Showed Stale Requests And Clients**: Tab screens stay mounted, so a request made elsewhere in the app never appeared on the PT screen until a full reload — incoming client requests most of all. The screen now refreshes whenever you return to it.
- **One Unreadable Profile Emptied The Requests List**: If a single requester's profile couldn't be loaded, the whole batch failed and the PT was left looking at an empty Client Requests section. Requests now load with the name shown as "Unknown Client" rather than disappearing.

## [2.9.1] - 2026-08-11

### Fixed
- **PTs Who Have Their Own Trainer Can Book Again**: 2.9.0 rebuilt PT booking for clients only, which left a PT or admin with their own trainer unable to book a session at all — their PT screen said their trainer would book for them, with no way to do it. "Your Own Training" now has a Book button that opens the same availability view.
- **A PT's Own Coaching Now Blocks Their Own Training**: When a PT books their own session, hours where they're already coaching someone else are no longer offered — those sessions are stored under the attending client's record, so they weren't being counted as a clash.

## [2.9.0] - 2026-08-10

### Added
- **Book PT Sessions From The PT Screen**: The PT screen now shows your trainer's bookable hours for any date and lets you send a session request directly. Hours your trainer can't do are still listed, with the reason — so a gap in the day is explained rather than mysterious.
- **PT Working Hours**: PTs can set the weekly window clients may request inside, day by day, from the new Working Hours section on the PT screen. Availability was previously negative-only (block out what you can't do), which meant a trainer who hadn't blocked anything looked free 07:00–20:00 every day. PTs who haven't set hours keep exactly that behaviour until they do.

### Changed
- **One Place To Book A PT Session**: Booking a PT session used to happen behind a choice modal on the gym screen, while the PT screen said your trainer would book for you. The gym screen now books gym sessions only, and the PT screen is the single route to a 1-to-1. Clients without gym access are no longer sent to a screen titled "Gym Session" to book something that isn't one.
- **Dashboard Quick Actions**: The Gym shortcut is hidden for clients without gym access, since it only led to a lock screen, and Book PT becomes the primary action for them.

### Fixed
- **Misleading Slot Reasons**: Hours blocked by your own pending request read as though someone else had taken them.
- **Stale Availability After Cancelling**: Cancelling a request freed the hour but left it greyed out until the screen was reloaded.

## [2.8.0] - 2026-07-16

### Added
- **Design System**: Introduced a shared `components/ui/` library (`Card`, `Button`, `Badge`, `EmptyState`, `ListRow`, `ScreenHeader`, `SectionHeader`, `StatBox`) and an expanded `theme.ts` token set, and rolled it out across the auth, dashboard, gym, PT, groups, admin, and profile screens for a more consistent look.
- **Welcoming Dashboard**: The dashboard now greets you by name with a time-of-day message, shows a "Today"/"Tomorrow" badge on your next session, and offers a friendlier empty state with direct booking shortcuts.
- **Quick Actions & Streamlined Navigation**: Added Gym/PT/Groups quick-action shortcuts to the top of the dashboard and removed the corresponding tabs from the bottom navigation bar to reduce redundancy. The pending PT request indicator (previously a tab badge) now shows on the dashboard's PT quick action instead.

### Changed
- **Firestore Security Rules**: Tightened rules for `users`, `groups`, and `group_invites` — group membership updates can now only add/remove the requesting user (not others), and group invites are now scoped so only the invited user (by email), the owning PT, or an admin can read, accept/decline, or delete them.

### Fixed
- **PT Client Booking Names**: Fixed an issue on the dashboard where a PT session's client name could display incorrectly.

## [2.7.0] - 2026-06-03

### Added
- **Past Bookings History**: Added a dedicated "History" tab in the Admin panel visible to both PTs and Admins. PTs can filter and see their own sessions and billing breakdown. Admins can view global history and filter by PTs.
- **Interactive Analytics**: Added day-by-day date navigation to the Analytics dashboard and implemented click-through details modals to explore the sessions list of each category.
- **Member Activity & Engagement Reports**: Admins can now drill down on any member in the "Members" list to view lifetime stats (completed counts, next booking highlights, past booking checklists/trainer reports).
- **Client Profile Stats**: Display completed session counts (PT, Gym, Group) and the next upcoming booking on the client's profile page.

### Fixed
- **Analytics Compilation/ReferenceError**: Fixed a block-scoping transpilation TDZ issue with `monthGroupSnapshot` by avoiding direct destructuring from `Promise.all` in `getAnalyticsData`.
- **Service Typo**: Cleaned up the trailing `};ats;` syntax error in `bookingService.ts`.

## [2.6.0] - 2026-05-18

### Added
- **Email Notifications**: Added email sending functionality.
- **EU West 2 Region**: Updated the region configuration to EU West 2.

### Changed
- **Filter Updates**: Removed the "upcoming" filter.

## [2.5.0] - 2026-05-02

### Added
- **Extended PT Availability Window**: Personal Trainers can now manage their availability up to 6 months (180 days) in advance, up from the standard 6-week booking window.
- **Admin Block Duration Selector**: Administrators can choose between 15-minute, 30-minute, and 1-hour durations when blocking out slots on the schedule.
- **Full-Day PT Availability Blocking**: PTs can now block off their entire availability for a day with a single "All Day" button, with optional recurring support (weekly, bi-weekly, monthly).
- **Dynamic Month Indicator**: All date selectors (Gym, PT, Groups, Admin) now display a dynamic month label that updates as the user scrolls through dates.
- **App Update Banner**: Web users now see a notification banner when a new version is deployed, prompting them to refresh for the latest features.
- **Firebase Version Sync**: Added `sync-version` script to push the current app version to Firestore, enabling the update banner to detect new releases.

### Changed
- **PT Availability Controls Redesign**: Replaced the old block duration row with a compact, two-row chip-based UI featuring separate Repeat and Duration controls for a cleaner experience.
- **Recurring Frequency on Availability Blocks**: PTs can now apply recurring frequency (none, weekly, bi-weekly, monthly) directly when blocking availability slots.
- **Date Selector Compaction**: Reduced padding and card sizes on the PT date selector for a more information-dense layout at longer time horizons.

---

## [2.4.0] - 2026-04-10

### Added
- **Paired PT Sessions**: Personal Trainers can now add a second client to any existing solo PT booking. This facilitates "paired workouts" while correctly managing gym capacity and instructor availability.
- **PT Partner Selection**: Implemented a client selection modal for trainers to quickly assign a partner to a session.

### Changed
- **Intelligent Session Grouping**: Dashboard and Gym screens now automatically group paired sessions into a single visual entry (e.g., "PT Session with User A and User B") for a cleaner, unified view.
- **Unified Session Cancellation**: Cancelling a paired PT session as a trainer now triggers automated cancellation for both participants simultaneously, with a clear confirmation alert.
- **Admin Schedule Refinement**: Consolidated redundant "PT" labels in the Admin Panel and added instructor names to all PT sessions for better visibility of trainer assignments.
- **Instant UI Refresh**: The dashboard now re-fetches booking data immediately after a partner is added, ensuring the UI reflects changes without a manual reload.

## [2.3.0] - 2026-04-10

### Added
- **Extended Booking Window**: Clients and trainers can now book sessions up to 6 weeks (42 days) in advance across all booking tabs (Gym, PT, Groups, Admin).
- **High-Performance Date Selector**: Implemented a smooth "slide-to-scroll" date selector using the new `useMouseDragScroll` hook, optimized for touch-precision and mouse-drag interaction without bulky scrollbars.
- **Centralized Configuration**: Moved global booking settings to `constants/config.ts` for consistent window management across the codebase.

### Fixed
- **PT Screen Type Errors**: Resolved missing state variables for client pending sessions in `pt.tsx`.

---

## [2.2.0] - 2026-04-01

### Added
- **PT Blockout Slot Grouping**: Consecutive administrative blockouts on Gym and PT calendars are now grouped into unified visual blocks with a single outline for better clarity.
- **Contextual Blockout Labels**: Blocked slots now display specific reasons (e.g., "Sarah is in the gym", "PT has a class", "You have a PT session") instead of generic labels.
- **Unified Blockout Outlines**: Enhanced UI to recognize sequential 15-minute blockout slots and apply a continuous border around the grouping.

## [2.1.1] - 2026-03-17

### Added
- **Default Gym Access**: New users are now granted gym booking access by default upon registration.

## [2.1.0] - 2026-03-13

### Added
- **Contextual Conflict Labels**: Unavailable slots on the PT tab now show specific reasons instead of a generic "Booked" — e.g. "Sarah is in the gym", "PT has a class", "You have a PT session", "Fully Booked".
- **PT Busy Indicator on Gym Tab**: When a client views the gym booking screen, slots where their assigned PT already has a booking show a "PT Busy" badge. Tapping the slot offers gym-only booking and blocks the PT session request.
- **Instructor Block Labels**: When a PT views the gym tab, their own PT sessions are labelled "PT Session with {Client}" rather than "PT Session Admin". Pending sessions include a "(Pending)" suffix.
- **PT Signup Codes**: Clients can now sign up using a PT-specific code in addition to the global signup code, automatically assigning them to that PT on registration.

### Fixed
- **Pending Bookings Ignored in Availability**: `getPTBookingsForDate` now includes pending PT sessions, so a pending request from one client correctly blocks that slot for other clients.
- **PT's Own Gym Sessions Not Blocking PT Availability**: The PT's personal confirmed and pending bookings (gym, group, etc.) are now included in the availability check, preventing clients from requesting a PT session when the PT is already in the gym.
- **Client Schedule Not Checked When PT Books**: When a PT books a session for a client, the client's existing bookings are now checked — the PT can no longer double-book a client into a slot they're already using.
- **Cancelled By Attribution**: Cancellation attribution now uses booking ownership rather than the user's role. A PT cancelling their own gym session is recorded as "client" not "pt".
- **Gym Sessions Showing Cancelled By Client**: Gym session cancellations now show a plain "Cancelled" label — the who-cancelled distinction only applies to PT and group sessions.
- **Availability Not Refreshing After Approve/Decline**: Approving or declining a PT session request now refreshes the availability slot calendar immediately, reflecting the change without a manual reload.
- **Gym Tab Not Refreshing After Navigation**: The gym tab now re-fetches availability when focused, so cancelled sessions disappear immediately when returning from the dashboard.

### Changed
- **Firestore Rules**: Clients can now read their assigned PT's bookings (by `userId` and `ptId`) to support availability checking. Users can read any booking where they are listed as the PT.
- **Pending Session Effect**: `fetchClientPendingSessions` is now in its own effect and no longer re-fires on every date change.
- **Gym Tab Availability Queries**: Replaced two separate booking fetches (`getUserBookingsForDate` + `getUserPendingBookings`) with a single `getPersonAllBookingsForDate` call, reducing redundant network requests. Combined PT availability data is now deduplicated.

---

## [2.0.1] - 2026-03-13

### Fixed
- **PT Code Assignment**: Resolved `FirebaseError: Missing or insufficient permissions` when a client entered a PT code. The Firestore read rule for the `users` collection now permits reading profiles with `role == 'admin'`, matching the `getAllPTs()` query which fetches both `pt` and `admin` roles.

### Changed
- **PT Code Entry UI**: Redesigned the client PT code entry screen with OTP-style individual character boxes, a prominent icon, larger title, and a full-width connect button.

---

## [2.0.0] - 2026-03-12

### Added
- **Membership-Based Gym Access**: Admins can toggle gym booking access per client in the Members tab. New clients default to no gym access on signup; existing users without the field default to full access.
- **PT Session Request Workflow**: Clients with a PT assigned can request a PT session from the Gym tab, creating a `pending` booking. Clients with gym access and a PT get a choice modal (gym session or PT request); clients without gym access go straight to the request flow.
- **Pending Slot Blocking**: Pending PT request slots are blocked on the client's calendar to prevent duplicate requests.
- **PT Approval Dashboard**: PTs see a "Pending Requests" section at the top of their PT tab with Approve/Decline buttons per request.
- **Dashboard Pending Requests**: Pending PT session requests appear on the client dashboard labelled "PT Session Request (Pending)" with a Withdraw button.
- **PT Tab Badge**: PT tab shows a live badge count of outstanding pending requests.
- **Enhanced Analytics**: Added Today's Snapshot, Group Sessions breakdown (by group, weekly/monthly), Peak Booking Hours bar chart, Pending PT Requests count, Membership Access progress bar, and PT Breakdown by month (for billing).

### Changed
- `Booking.status` now includes `'pending'` in addition to `'confirmed'` and `'cancelled'`.
- `UserProfile` now includes optional `canBookGym` field.
- Analytics screen redesigned with grouped sections and richer data.

---

## [1.9.0] - 2026-03-12

### Added
- **Signup Code Verification**: New required signup code field on the registration screen. Codes are validated against a global setting before account creation is allowed.
- **Announcements Banner**: Admins can now publish a dismissible announcement banner on the dashboard, visible to all users when enabled.
- **Admin Settings Tab**: New Settings tab in the admin panel for managing the global signup code and announcement banner (text and visibility toggle).
- **Settings Service**: Added `settingsService.ts` to read and write global app settings stored in Firestore (`settings` collection).

### Fixed
- **PT Profile Permissions**: Clients could not load their assigned PT's profile due to a Firestore security rules limitation. Fixed by adding an explicit rule allowing clients to read the profile of their assigned PT, and updating the client code to use a direct document fetch rather than a collection query.

---

## [1.8.2] - 2026-03-11

### Changed
- **Admin PT Privileges**: Admins are now treated as Personal Trainers throughout the app, including visibility in the Analytics breakdown, displaying in the client PT selector, and gaining access to PT-specific booking flows on the PT tab.

---

## [1.8.1] - 2026-03-11

### Changed
- **Admin Panel Access**: Restricted Personal Trainers from accessing the Analytics and Members tabs within the Admin console.

---

## [1.8.0] - 2026-03-10

### Added
- **Group Bookings**: Implemented core group bookings functionality.
- **Group Deletion**: Added capability to safely delete group bookings.

### Fixed
- **Loading Issue**: Fixed loading and rendering issues during group booking operations.

---

## [1.7.1] - 2026-03-10

### Added
- **Admin Members Tab**: New Members tab in the admin panel, displaying a list of all registered members with role-based filtering.

### Changed
- **Admin Schedule Filter**: The schedule view now filters out past time slots when viewing the current day, showing only current and upcoming slots.
- **Login Error Messages**: Login flow now provides descriptive error feedback for specific failure scenarios (e.g., incorrect password, account not found).

---

## [1.7.0] - 2026-03-10

### Added
- **Analytics Page**: New dashboard for admins to track daily/weekly bookings, PT sessions, and cancellations.
- **Robust Error Logging**: Implemented system-wide error logging to Firebase, including stack traces and user context for easier debugging.

### Changed
- **Dynamic Changelog**: Improved the changelog display to use markdown rendering for better readability and ensured it updates dynamically.

---

## [1.6.0] - 2026-03-10

### Added
- **Recurring Bookings**: PTs can now set up recurring weekly, bi-weekly, or monthly sessions for clients.
- **Automated Session Generation**: Implemented a daily cron job (Cloud Function) that automatically generates future booking instances for active recurring templates.

### Changed
- **Backend Infrastructure**: Upgraded Cloud Functions runtime to Node.js 22 and migrated to the Firebase Blaze plan for reliable automated task execution.

---

## [1.5.0] - 2026-03-10

### Security
- **Firebase API Keys**: Secured Firebase configuration by moving API keys to explicitly typed environment variables to resolve GitHub leak alerts.

---

## [1.4.0] - 2026-03-09

### Added
- **Apple Design Language**: Comprehensive UI redesign using semantic colors, unified variables, and dynamic Light/Dark mode transitions.
- **Copy PT Code**: Added a clipboard copy button next to the Trainer Code on the PT Booking screen for easier sharing.

### Changed
- **Navigation & Layouts**: Refactored application Navigation Bars to use native-feeling themes.
- **Booking Screens**: Upgraded Gym and PT booking slots from basic grids to Apple-styled vertical grouped lists.
- **Forms & Profiles**: Redesigned all authentication forms, admin screens, and the profile tab with modernized card inputs, pill-shaped buttons, and rounded radiuses.

---

## [1.3.0] - 2026-03-03

### Added
- **PT-Client Dual Role Support**: Personal Trainers can now also be clients of other PTs.
    - Updated PT tab to handle dual roles, ensuring seamless transition between trainer and client views.
    - Added validation to prevent self-assignment and improved booking display for dual-role users.
- **Improved Booking Visibility**: Refined booking logic to ensure all relevant sessions are displayed correctly for PTs who are also clients.

---

## [1.2.1] - 2026-03-03

### Added
- **Browser Page Titles**: Added descriptive titles across all pages for improved SEO and browser navigation.

### Fixed
- **Dashboard Refresh Issue**: New bookings now appear immediately on the dashboard without requiring a manual refresh.
- **Profile Page Styling**: Corrected the background color of the profile page to match the app's charcoal theme.

---

## [1.2.0] - 2026-03-03

### Added
- **PT-Initiated Client Bookings**: Personal Trainers can now book sessions for their connected clients directly from the **PT** tab.
- **Enhanced Dashboard (Home)**:
    - PTs can now see their upcoming instructional sessions on their dashboard.
    - Instructional sessions are clearly labeled (e.g., "PT Session with John Doe").
- **App Version Display**: Added a visible version number ("Version 1.2.0") to the bottom of the **Profile** screen for easy identification.
- **Double-Booking Prevention**:
    - Implemented a system-wide check to prevent users from booking overlapping sessions.
    - When a slot is blocked by an existing booking, the UI now displays the specific conflict (e.g., "PT Session", "Gym Session") instead of just "Full".
- **Backend Service Helpers**: Added `getPTBookingsForInstructor` and `getUserBookingsForDate` to `bookingService.ts`.

### Changed
- **PT Tab User Experience**:
    - Clients now see their assigned trainer's name and a message that bookings are managed by the trainer, instead of a booking calendar.
    - PTs see a "Book Session" button for each client in their list.
- **Gym Availability UI**: Conflicting slots now hide the attendee count (e.g., "0/4 booked") and show the conflict description for a cleaner look.

### Removed
- **Groups Tab**: Completely removed the "Groups" feature from bottom navigation and deleted the associated code.
- **Profile Cleanup**: Removed the "Client Management" section from the Profile tab to streamline the user experience.

---

## [1.1.0] - 2026-03-02

### Added
- **Admin Schedule Tab**: Visibility for PT/Admin roles to see all bookings per slot and block out times.
- **Attendee Tracking**: Displaying number of attendees per gym slot.

### Changed
- **About Page**: Updated content and professional background for Tom.

---

## [1.0.0] - 2026-02-27

### Added
- **Initial Release**: Basic gym and PT booking functionality.
- **Landing Page**: Modernized landing page with updated copy and animations.
