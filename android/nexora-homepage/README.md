# Nexora Homepage

Time to put your XML skills to the test! This one's a campus companion dashboard with a greeting header, welcome card, quick actions grid, horizontally scrolling announcements, a timetable card and a footer.

Right now, `activity_main.xml` is completely messed up on purpose. Fix the layout bugs to match the Target UI below as closely as you can, then go all out and make it your own for bonus points!

## Target UI

This is what the screen should look like right after fixing the initial bugs in `activity_main.xml`.

| <img width="458" height="1024" alt="Top View" src="https://github.com/user-attachments/assets/289f6e05-b25d-4b84-98d8-a5170db2c23c" /> | <img width="458" height="1024" alt="Scrolled View" src="https://github.com/user-attachments/assets/339e4c7c-53e0-49af-b739-621cebb9a311" /> |
| :---: | :---: |
| **Top View** | **Scrolled View** |

Make sure you actually run the app on a phone or emulator to check your fixes, since Android Studio's Design Preview does not always show everything accurately.

## Things to Keep in Mind

- Focus on editing XML files inside `res/layout/`, `res/drawable/` and `res/values/`. Leave `MainActivity.kt` as it is (unless you want to add interactivity for bonus points).
- Give proper `android:id` names to interactive and key views, following standard Android naming conventions (descriptive `camelCase` or `snake_case` like `cardTimetable` or `btn_view_timetable`).
- Move hardcoded text and colors into `res/values/strings.xml` and `res/values/colors.xml`.
- Use `dp` for dimensions/spacing and `sp` for text sizes and add `android:contentDescription` to meaningful icons for accessibility.
- Fix the underlying layout issues rather than stacking quick visual workarounds, check the full screen from top to bottom for alignment, spacing, overlap and scrolling.

## What to Check in `activity_main.xml`

1. **Root & section flow:** Check the overall scrolling setup, screen spacing and compare the order of sections against the Target UI.
2. **Header & welcome card:** Look closely at how the greeting, weather chip and the welcome card's internal content are positioned, sized, and aligned.
3. **Quick actions:** Compare the section heading and both rows of shortcuts for consistent alignment, sizing and spacing.
4. **Latest announcements:** Check the horizontal scrolling behaviour, card dimensions and how adjacent cards sit relative to one another.
5. **Today's classes & footer:** Inspect the internal arrangement of the timetable card and check how the footer behaves at the bottom of the screen.
6. **Also look out for:** Non-visual best practices (IDs, strings, colors, accessibility) and any other UI/UX issues when running on a real device.

## Bonus Ideas

Once the bugs are fixed, you can try these to take your UI further (or come up with your own creative ideas for extra points!):

1. Replace the default icons with custom Material or vector assets in `res/drawable/` and add ripple/pressed states to the quick action buttons.
2. Expand the dashboard, show multiple classes in the timetable, add a search bar or add category chips / "Read more" details to announcements.
3. Try organizing parts of the screen with `ConstraintLayout` to reduce nesting or replace the `HorizontalScrollView` announcements with a `RecyclerView`.
4. Add a bottom navigation bar (e.g., Home, Campus, Calendar, Profile) without covering the scrollable content or make quick actions open simple dialogs/detail screens.
5. Add a Dark Theme or refine the typography, spacing and responsiveness across different screen sizes.

## Setup and Submission

Check the root `README.md` for how to open this folder in Android Studio and the Pull Request steps.

All the best!  
We hope to see some crazy submissions!
