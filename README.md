# Five Day Bible for iPhone

A simple checklist for the [Five Day Bible Reading Schedule](https://www.fivedaybiblereading.com/five-day-bible-reading-schedule/). Add the schedule PDF and it becomes a daily list you can tick off on your iPhone, with catch-up readings, search and streaks.

It runs in your own Claude account as a private page, called an artifact. It isn't an App Store app.

<p>
  <img src="images/add-plan.jpg" width="32%" alt="Adding the schedule PDF, with the 2027 plan found">
  <img src="images/today.jpg" width="32%" alt="A day's readings with two of three ticked off">
  <img src="images/progress.jpg" width="32%" alt="Year and week progress with reading streaks">
</p>

## What you need

- **An iPhone** with the [Claude app](https://claude.com/download), signed in.
- **A paid Claude plan:** Pro, Max, Ultra, Team or Enterprise.
- **A Mac or PC, once,** for about 5 minutes of setup. After that you only need your iPhone.
- **The schedule PDF,** free from [fivedaybiblereading.com](https://www.fivedaybiblereading.com/five-day-bible-reading-schedule/). Standard and large print both work. Other reading plans don't. The readings aren't included here.

## 1. Set it up on your computer

This makes your own private copy. Nobody else can see it unless you share it.

1. Open [five-day-bible.html](five-day-bible.html) and click **Download raw file** (the down arrow). GitHub says the file is too big to show; that's normal.
2. Put the file in a new, empty folder.
3. Install the [Claude desktop app](https://claude.com/download) and sign in with the **same account as your iPhone**.
4. Open the **Code** tab, start a new session and choose that folder.
5. Paste this message and send it:

   ```text
   Publish five-day-bible.html as a new private artifact called "Five Day Bible".
   Publish the file exactly as it is. Don't rewrite it.
   Give it these capabilities: {"db": {}, "user": {}, "ui": {"claims": "all"}}
   Then give me the link.
   ```

6. If Claude asks for permission to publish, allow it.
7. Send the link to your iPhone, for example in Messages or Notes.

Claude is only needed for this setup. The app doesn't use AI when you read or tick things off.

## 2. Put it on your iPhone

1. Open the link in **Safari** and sign in to Claude if it asks.
2. Tap the **Share** button, then **Add to Home Screen**, then **Add**.

You can also find it in the Claude app, in the **Artifacts** tab.

## 3. Add your reading plan

1. In Safari, open the schedule PDF, tap **Share** and choose **Save to Files**.
2. In Five Day Bible, tap **Choose your schedule PDF** and pick the file. It's read on your iPhone; the file isn't uploaded.
3. Check the first day, then tap **Use this plan**.
4. Enter your name, pick a color and choose where you are in the plan.

**Check that it saves:** tick a passage, close the page and open it again. The tick should still be there.

## Everyday use

- **Today:** tap the box on each passage as you read it. Swipe left or right anywhere to change days.
- **Catch-up:** passages you miss are listed until you tick them.
- **Search:** tap the magnifying glass to find a passage, such as `1 Cor 13`, and go to its day.
- **Progress:** see your year, your week and your streaks.
- **Profile:** switch between light and dark, change your starting week, replace the PDF, or make a backup.

Every book of the Bible has its own icon and color: teal for Law, History and Poetry, coral for the Prophets, and blue for the New Testament.

## Back up your progress

In **Profile**, tap **Copy backup** and paste the text into Notes. To bring it back, add the same year's PDF, then tap **Restore** and paste the text. This replaces the progress in the app.

## Start a new year

Save the new schedule PDF to Files, then in **Profile** tap **Replace it with a new PDF**. Each year's ticks are kept separately.

## Get a newer version of the app

1. Make a backup.
2. On your computer, download the new `five-day-bible.html` into your folder.
3. In the Claude desktop app's **Code** tab, send this message with your own link:

   ```text
   Update my existing Five Day Bible artifact with five-day-bible.html.
   Publish the file exactly as it is, and keep the same link and saved data.
   Give it these capabilities: {"db": {}, "user": {}, "ui": {"claims": "all"}}
   My artifact: PASTE YOUR LINK HERE
   ```

Your iPhone uses the new version the next time you open it.

## If something goes wrong

| What you see | What to do |
|---|---|
| **Can't reach your saved progress** | Sign in to Claude with the account you used for setup, and open your own copy, not someone else's link. |
| **That didn't save** | Check your connection. If you're in the Claude app, try the link in Safari. If the page is someone else's, make your own copy. |
| **Couldn't open that file** | Choose the schedule PDF, not a photo or web page. |
| **Claude gives you a file, not a link** | Update the Claude desktop app and check that you're signed in on a paid plan. |

## Without a Claude account

You can open `five-day-bible.html` in a browser on a Mac or PC. Progress then stays in that browser and won't appear on your iPhone.

## Credits

The reading schedule is by [Five Day Bible Reading](https://www.fivedaybiblereading.com/). This is an independent app and isn't affiliated with them, Apple or Anthropic. Open-source libraries are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
