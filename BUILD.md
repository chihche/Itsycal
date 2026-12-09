### Code Signing

This project uses a Local.xcconfig file to handle code signing so that signing info stays out of the repo (`project.pbxproj`). Copy `Local.xcconfig.example` to `Local.xcconfig`. You can leave the defaults for local development. See the comments in the file for more info.

```
cp Local.xcconfig.example Local.xcconfig
```

### Per-calendar all-day display

In **Settings → Events**, each event calendar has independent **Highlight dates**
and **Show event titles** options. Display requires that the calendar is also
checked. Both options default to off. Calendar colors come from the system
calendar and can be changed in Calendar.app.

`PrefsEventsVC` stores a bitmask per EventKit calendar identifier in the
`CalendarDisplayOptions` user default. `ViewController` observes it and
decorates the month grid from the same filtered daily EventKit entries used by
the agenda. `EventCenter` assigns multi-day events to dates in the query range
using an exclusive end date. Only actual all-day events contribute color or
titles. The first eligible calendar color in agenda order wins, and eligible
original titles are joined in the same order. `MoCalendar` gives the date grid
more room when at least one selected calendar enables titles. `MoCalCell`
truncates the title line, and the full event names are available in the agenda.
Event dots use their existing color rules.

### Local builds

Use Xcode 26 or later. The Debug command builds with a separate bundle
identifier and stores its output under `.build`. It has its own preferences
and macOS Calendar permission, so it can run next to the installed app.

```sh
xcodebuild -project Itsycal.xcodeproj -scheme Itsycal -configuration Debug \
  -destination 'platform=macOS' -derivedDataPath .build/calendar-highlighting/Debug \
  PRODUCT_BUNDLE_IDENTIFIER=com.chihche.Itsycal.CalendarHighlighting build
```

Build the replacement with `-configuration Release`, a separate derived data
path, and the project's default bundle identifier (`com.mowglii.ItsycalApp`).
This identifier preserves the existing preferences and Application Support
locations. Local signing may require granting Calendar and Reminders access
again. The fork's build does not initialize Sparkle and has no upstream update
feed.

To install, quit the installed app and keep its bundle as a backup outside the
Applications folder. Place the Release app at `/Applications/Itsycal.app` and
open it from that path. If Launch at login needs to be refreshed, toggle it in
Settings → General. For rollback, quit the fork and restore the backed-up app to
the original path.

### Build and Notarize

1. In Xcode, choose Product > Archive

2. In Xcode Organizer, choose Distribute App and follow flow
   for uploading Developer ID app for notarization. The default
   selections should be ok.

3. Wait for notification that app is successfully notarized.

4. Export notarized app to the Desktop.

5. Run ./make_zips_and_appcast.sh

### Resources

[Notarizing Your App Before Distribution](https://developer.apple.com/documentation/security/notarizing_your_app_before_distribution?language=objc)

[Customizing the Notarization Workflow](https://developer.apple.com/documentation/security/notarizing_your_app_before_distribution/customizing_the_notarization_workflow?language=objc)

[Resolving Common Notarization Issues](https://developer.apple.com/documentation/security/notarizing_your_app_before_distribution/resolving_common_notarization_issues?language=objc)

