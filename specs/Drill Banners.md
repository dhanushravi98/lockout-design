# Drill banners: functional specification

Screen: `screens/Dispatch Home - Drill Banners.dc.html`. This is the dispatch side of Scheduled Drills (`specs/Scheduled Drills.md`, section 9). Only the banners are in this package, not the rest of the Dispatch Home. All data is demo data held in the page; replace it with real data.

## 1. Purpose
Tell dispatch about a school drill ahead of time and while it runs, so dispatch does not respond or send resources. Dispatch is only informed. It approves nothing.

## 2. Where it goes
On the Dispatch Home, below any live alert banner and above the news strip. Banners are stacked, full width, with 18px rounded corners.

## 3. The five banners
Every banner has the same layout: a 44px round icon (solid white icon on a gradient circle with a soft ring), a **DRILL** pill (solid, xs), the title (17px, bold), meta chips, an optional school note, an info line, and an optional **Acknowledge** button on the right.

| Banner | Title | Tone | Meta chips | Note | Info line | Acknowledge |
|---|---|---|---|---|---|---|
| Scheduled | Drill scheduled | Blue | school, alert type, date and time, duration | School's note | "No action is needed. Do not send resources to the school." | yes |
| 24 hours before | Drill in 24 hours | Blue | school, alert type, date and time, duration | School's note | "No action is needed. Do not send resources to the school. This notice stays until the drill ends." | no |
| Running | Drill in progress, with a pulsing dot and **LIVE** | Blue | school, alert type, "Until {end time}" | none | "Any alert from this school is part of the drill. No action is needed. Do not send resources to the school. This notice stays until the drill ends." | no |
| Rescheduled | Drill rescheduled | Blue | school, alert type, "Was {old time}", "Now {new time}" | none | "No action is needed. Do not send resources to the school." | yes |
| Cancelled | Drill cancelled | Grey | school, alert type, "Planned {time}" | none | "Nothing to do. The school was not tested." | yes |

Meta chips: 28px high, fully rounded, 13px semibold, white at 85% with a 1px border in the tone, and a 16px regular icon. School chip uses the buildings icon and the alert type chip uses shield-warning. The icons are calendar-check (scheduled), clock-countdown (24 hours), play-circle (running), calendar-dots (rescheduled) and calendar-x (cancelled).

Tones: Blue card is a 135 degree gradient `#eaf1fe` to `#f7faff` to `#ffffff` with border `#c9d9f7`, icon circle `#25395c` to `#3f5f94`, title `#25395c`. Grey card is `#f1f3f6` to `#f8f9fb` to `#ffffff` with border `#dfe3ea`, icon circle `#6b7280` to `#9aa1ac`, title `#374151`.

## 4. Behaviour
- **Order:** running or 24 hours first, then cancelled or rescheduled, then scheduled.
- **Replace, never duplicate:** a banner replaces any earlier banner of the same kind. Running and 24 hours share one slot, so the 24 hours banner turns into the running banner.
- **Acknowledge:** removes that banner for this dispatcher. The 24 hours and running banners have no Acknowledge button; they stay until the drill ends.
- **Drill ends:** the running banner is removed.
- **Rescheduled:** shows the old and new times, and the scheduled and 24 hours banners then show the new time.
- **Cancelled:** removes the scheduled, rescheduled, 24 hours and running banners for that drill and shows the grey cancelled banner.
- **Several drills:** the screen shows one drill (Bath Middle School). How banners behave when several schools have a drill at once is not designed yet.
- The live dot pulse stops when the person has reduced motion turned on.

## 5. Data
Per banner: kind (`scheduled`, `persist` with stage `upcoming` or `running`, `changed`, `cancelled`), school, district, type (`Lockdown`, `Secure mode` or `Lockdown + Secure mode`), start, end, duration, note (optional), and for rescheduled and cancelled the old time (and the new time). The values come from the school's drill record in `specs/Scheduled Drills.md`, section 7.

## 6. What to build for real
- Send a banner when the school schedules, changes or cancels a drill, 24 hours before, and while it runs.
- Drill alerts must be marked as drills so they are never treated as real events.
- Remember an acknowledgement per dispatcher.

## 7. Demo only
The row labelled "DEMO: SIMULATE A DRILL NOTICE" (chips: Drill scheduled, 24 hours before, Drill running, Drill ended, Rescheduled, Cancelled, Clear all) is only there to show each banner. Do not build it.

## 8. Library components used
Pill (variant `solid`, size `xs`), Icon, Button (secondary, 40px, for Acknowledge). The demo chips use Chip. No new components, no new props.
