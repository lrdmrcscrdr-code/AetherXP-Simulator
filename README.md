# AetherXP Balancing Simulator

A standalone, offline dashboard for Minecraft SMP staff to experiment with seasonal XP, leveling curves, and rank rewards.

## Open locally

1. Download or copy [index.html](index.html) and the original AetherMC logo, [asmplogo.png](asmplogo.png), into the same folder.
2. Double-click `index.html` or drag it into a current browser. No server, installation, or internet connection is required.
3. Choose a player preset or adjust the activity sliders. Use **Advanced XP settings**, **Leveling formula**, and **Ranks & kits** to change the proposal.

**Save locally** stores a draft in the current browser. **Reset to defaults** resets the working draft. Select **Save locally** afterward if you want to replace the saved draft. **Export JSON** and **Import JSON** move drafts between browsers or staff members. Browser storage for local files depends on the browser. The clipboard controls offer selectable text if direct clipboard access is unavailable.

## Publish with GitHub Pages

1. Add `index.html`, `asmplogo.png`, and this README to the root of the branch you want to publish.
2. In the GitHub repository, open **Settings**, then **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Choose your branch and **/(root)**, then **Save**.
5. Once the Pages deployment completes, open the website URL shown in **Settings → Pages**. [GitHub Pages publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

**Copy share URL** includes the draft in the URL fragment. Opening that URL loads the draft for that visit without replacing any saved draft. Share URLs work across devices once the site has a common web address. Use JSON when opening the simulator from disk or sharing a draft with a large kit catalog.

## How projections work

- Every day repeats the entered activity. The active and AFK hours share a 24-hour limit. Editing one can reduce the other. Minecraft active and AFK XP share a daily cap. The contribution chart divides capped Minecraft XP between them in proportion to their uncapped amounts. Discord has a separate cap.
- The initial Discord reward range is 15–25 XP per eligible message. Projections use the editable average of 20 XP. Enter the number of messages that already satisfy the configured cooldown. Changing the cooldown leaves that count as entered.
- Players start at level 0 with 0 XP. The proposed default is level 100 at 50,000 XP with a progressive curve at difficulty 4. The simulator normalizes every curve to the chosen XP total. Linear uses equal level costs. Progressive and exponential raise later costs, and difficulty changes their shape. Calculations use fractional thresholds and the level table rounds them for display. XP projections include earnings beyond maximum level.
- Seasonal rank thresholds and kit contents are editable proposals. New drafts and resets start with empty item lists. Open a rank and select **Add item** to propose a reward. Saved and imported drafts keep their kit contents. If the seasonal maximum falls below a rank requirement, that rank is unavailable until the requirement or maximum changes. Transcendent is permanent recognition for naturally reaching the seasonal maximum.
- Kit projections assume XP accumulates evenly, the first claim is available immediately, and a claim exactly at season close counts. Older kits remain claimable on independent cooldowns, and each available claim is collected. Unlock day is the calendar day containing the unlock, starting at day 1. The cooldown model uses the exact elapsed time behind that day label.

## Default preset check

| Player preset | Daily XP | 21-day XP | 28-day XP |
| --- | ---: | ---: | ---: |
| Casual | 200 | 4,200 | 5,600 |
| Regular | 450 | 9,450 | 12,600 |
| Dedicated | 900 | 18,900 | 25,200 |
| Hardcore | 1,500 | 31,500 | 42,000 |
| Maximum XP farmer | 2,000 | 42,000 | 56,000 |
