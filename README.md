# Five Day Bible

A simple checklist for the [Five Day Bible Reading Schedule](https://www.fivedaybiblereading.com/five-day-bible-reading-schedule/). Drop in the schedule PDF and it becomes a daily list you can tick off, with catch-up readings, search and streaks.

It is one file. Run it inside your own Claude account, or open it in a browser without Claude.

<p>
  <img src="images/add-plan.jpg" width="32%" alt="Adding the schedule PDF, with the 2027 plan found">
  <img src="images/today.jpg" width="32%" alt="A day's readings with two of three ticked off">
  <img src="images/progress.jpg" width="32%" alt="Year and week progress with reading streaks">
</p>

## What you need

- **The app:** [five-day-bible.html](five-day-bible.html). Open that link and click the **Download raw file** button (the down arrow). GitHub says the file is too big to show; that's normal.
- **The plan:** the free schedule PDF from [fivedaybiblereading.com](https://www.fivedaybiblereading.com/five-day-bible-reading-schedule/). Standard and large print both work. Other reading plans don't.

The readings aren't included here, so you need the PDF.

## Which way should I use it?

| | In Claude | In a browser |
|---|---|---|
| **Account** | Claude Pro, Max, Ultra, Team or Enterprise | None |
| **Progress is saved** | In your Claude account | In that browser, on that computer |
| **Setup** | About 5 minutes | Open the file |

## Set it up in Claude

You make your own private copy, called an artifact. Nobody else can see it unless you share it.

1. Install the [Claude desktop app](https://claude.com/download) and sign in.
2. Put `five-day-bible.html` in a new, empty folder.
3. In the app, open the **Code** tab, start a new session and choose that folder.
4. Paste this message and send it:

   ```text
   Publish five-day-bible.html as a new private artifact called "Five Day Bible".
   Publish the file exactly as it is. Don't rewrite it.
   Give it these capabilities: {"db": {}, "user": {}, "desktop": {}, "ui": {"claims": "all"}}
   Then give me the link.
   ```

5. If Claude asks for permission to publish, allow it.
6. Open the link and bookmark it. You can also find it later in [your Claude artifacts](https://claude.ai/artifacts).

Claude is only needed for this setup. The app doesn't use AI when you read or tick things off.

If you already use Claude Code in a terminal, run `claude` in that folder and paste the same message.

## Use it without Claude

1. Double-click `five-day-bible.html`. It opens in your browser.
2. Bookmark the page.

Keep the file in the same place and use the same browser each time. Clearing that browser's data erases your progress, so make a backup now and then. This works best on a computer; phones often won't run a downloaded web page.

## First time in the app

1. **Add your plan.** Choose the schedule PDF or drop it on the page. It's read on your device; the file isn't uploaded.
2. **Check the first day**, then choose **Use this plan**.
3. **Enter your name** and pick a color.
4. **Choose where you are.** Start this week, or choose a different week.

## Everyday use

- **Today:** tick each passage as you read it. Swipe left or right anywhere on the screen, or choose a date, to see other days.
- **Catch-up:** passages you miss are listed until you tick them.
- **Search:** the magnifying glass finds a passage, such as `1 Cor 13`, and takes you to its day.
- **Progress:** see your year, your week and your streaks.
- **Profile:** change your starting week, replace the PDF, switch between light and dark, or make a backup.

Every book of the Bible has its own icon and color: teal for Law, History and Poetry, coral for the Prophets, and blue for the New Testament.

## Daily reminders

Claude lets an artifact send notifications only from a desktop app, so reminders work on a computer, not on a phone.

1. Open your artifact in the Claude desktop app and choose **Install as app** from its menu.
2. Open the new Five Day Bible app, go to **Profile** and choose **Turn on reminders**.
3. Allow notifications and the menu bar icon, then set your time.

The app has to be running at that time. On a Mac, you can close its window and the menu bar icon keeps it running. After you update the app, turn reminders on again.

## Move or back up your progress

1. In **Profile**, choose **Copy backup** and save the text somewhere safe.
2. In the other copy of the app, add the same year's PDF first.
3. In **Profile**, choose **Restore** and paste the text. This replaces the progress in that copy.

The Claude and browser versions don't sync by themselves.

## Start a new year

Get the new schedule PDF, then in **Profile** choose **Replace it with a new PDF**. Each year's ticks are kept separately.

## Get a newer version of the app

Make a backup first, then download the new `five-day-bible.html`.

- **In a browser:** replace the old file with the new one, keeping the same name and place.
- **In Claude:** put the new file in your folder and send this message with your own link:

  ```text
  Update my existing Five Day Bible artifact with five-day-bible.html.
  Publish the file exactly as it is, and keep the same link and saved data.
  Give it these capabilities: {"db": {}, "user": {}, "desktop": {}, "ui": {"claims": "all"}}
  My artifact: PASTE YOUR LINK HERE
  ```

## If something goes wrong

| What you see | What to do |
|---|---|
| **Can't reach your saved progress** | Sign in to Claude and open your own copy, not someone else's link. |
| **That didn't save** | Check your connection. If someone shared their copy with you, make your own: shared copies can't save your ticks. |
| **Couldn't open that file** | Choose the schedule PDF, not a photo or web page. |
| **Couldn't read a week in this PDF** | Download a fresh PDF from the schedule's website. |
| **Claude gives you a file, not a link** | Update the Claude app and check that you're signed in on a paid plan. |

## Credits

The reading schedule is by [Five Day Bible Reading](https://www.fivedaybiblereading.com/). This is an independent app and isn't affiliated with them or with Anthropic. Open-source libraries are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
