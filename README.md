# Coursera saved courses

Sign in with the installed Chrome at the saved-courses page. This program never asks for or stores your password. When Chrome is not already open, sign-in reuses that Chrome profile so an existing Coursera login is kept. When Chrome is already open, sign-in uses a separate Chrome profile and you sign in once in that window. A headless Chrome window then opens [your saved courses](https://www.coursera.org/my-learning?myLearningTab=SAVED), reads every course name and URL, and keeps moving while Next or a &gt; control can be selected. It stops when that control can no longer be selected.

## Desktop window

```bash
mvn package
java -jar target/coursera-saved-1.9.0.jar
```

Open http://localhost:8040 on this computer. The server binds to 0.0.0.0 on port 8040, so another machine on the network can open http://&lt;this-pc-ip&gt;:8040. The port does not change.

**Browser.** On Windows the app runs `where /R "C:\Program Files" chrome.exe`, then the same search under `C:\Program Files (x86)`. The first `chrome.exe` line is passed to Playwright. If that finds nothing, it searches the same way for `msedge.exe`. You can paste either path and click **Save Chrome path**. The window does not print registry output. Installed Chrome or Edge is used. There is no bundled Chromium.

**Saved Courses.** Click **Sign in**. Click **Finished signing in** when the saved-courses page is ready. **Collect saved courses** sets Results per page to 20, reads every course name and URL on that page, then clicks Next or &gt; until that control cannot be selected. Select one row or many rows, then **Download .xlsx**. The columns are "Name of the courses" and "url of the course". If nothing is selected, no file is written.

**Completed.** After you sign in, **Collect completed courses** opens the completed tab, sets Results per page to the highest option on that page, and reads every course name and URL on the page. It then clicks Next or &gt;. When that click does not open the next page, it clicks the page numbers, through page 8 and any later page that is shown. The run stops only when there is no further page. A course link deeper than /learn/{slug} is still kept. The grid and Excel use the same columns.

**Clear.** Empties the Explore, Saved, and Completed course grids. It does not delete the saved login.

**Explore courses.** Enter a keyword such as Artificial intelligence and how many pages to load, then click **Search**. 10 presses Page Down 10 times. 100 presses it 100 times. A blank or non-positive number is rejected. The grid and Excel use the same columns.

The full list is also written to `saved-courses.json`. Session cookies stay in `~/.local/share/coursera-automation/session.json` with password fields removed.

## Tests

```bash
mvn test
```

Tests use local fixtures and do not contact Coursera.
