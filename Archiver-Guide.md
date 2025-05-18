# Archiver Guide 2: Electric Boogaloo

## Writing Feedback

Before we get into the changes in the new workflow, here are some notes on everyone’s recap styles so we can work more smoothly in Chapter 3—and ideally start updating daily and on time:

* **Length and Details**

  * If an event is covered in multiple POVs (like dungeons or parties), and it’s not directly relevant to your POV, don’t go into too much detail. A brief mention or general summary is enough.
  * Focus on details only when something is crucial or genuinely funny.
  * You don’t need to list every single interaction with other POVs—only include ones that carry actual significance.
  * That said, don’t make your recaps too "listy". It’s better to have a well-paced summary with fewer but more meaningful events than a list of many events where each is only a sentence long.
  * Remember: **this is a recap**, not a full transcript. You don’t need to cover absolutely everything.

* **Timestamps**

  * Some of you wrote the recap first and added timestamps much later—don’t do this. Add your timestamps immediately after finishing the recap, otherwise it’s easy to forget and annoying to go back and fix later.
  * Since your recap is based on your timestamps, it helps to keep a bullet-point list of timestamps on the side, placing them in right after you're done with your recap. You should already have this mentally mapped out when you draft your outline.

## Workflow
### GitHub
We've moved from HackMD to GitHub for better data syncing and version tracking. Things are more structured here, so please follow these guidelines when creating your recaps.

If you’re familiar with Git—cloning a repo and working locally—this should be straightforward, but you should still go through this guide.

All recap work should be done on the `recap` branch to keep it separate from the live site. Walt and I will handle merging it into the main site.

### How to Create a Recap

#### Creating and Storing a Recap

* Recaps are stored in `/recap-data`, organized by `chapter` and `day` folders.
![image](https://github.com/user-attachments/assets/a5994d08-eebc-46fc-9745-c984b8431c25)

* To create a recap, make a new `.md` file in the appropriate chapter/day folder.

  * Follow this naming format:

    * Node examples: `liz-c2d5`, `nerissa-c2d8`, `gigi-c2d4`
    * Edge examples: `liz-nerissa-c2d5`, `gigi-cecilia-c2d7`

**Important:** The names (`liz`, `nerissa`, etc.) **must** come from the list in [Notes](https://github.com/Hiroreco/enreco-archive/wiki/Notes)—don’t make up your own.

* Place node recaps in the `nodes` folder, and edge recaps in the `edges` folder.
![image](https://github.com/user-attachments/assets/e795de37-a4b3-4f70-9cf5-236c890d6c7a)


#### Writing the Recap

* The writing process is the same—use Markdown. To preview your recap, use the **“Preview”** tab.

  * Tip: You can write your recap in your preferred text editor (or HackMD) and then paste it in.
* Once you’re done, click “Commit changes” A window will pop up asking for a commit message—think of it like confirming a transaction.

  * Write a clear message like “added liz-c2d8” or “updated title for liz-nerissa-c2d3,” then click Commit.
* To edit or update a recap later, just click the file, hit **“Edit,”** and follow the same process.
![image](https://github.com/user-attachments/assets/c8eed894-7151-470c-b402-fca3ee456199)
![image](https://github.com/user-attachments/assets/99c43d61-5ab8-4417-8eb5-8170ba0ddb28)


#### Special Tags

Some tag rules have changed (no need to update Chapter 2—I’ve done that already):

* **Node Linkers:**
  `[Title](#node:name)`
  Example: `[Elizabeth](#node:liz)`

* **Edge Linkers:**
  `[Title](#edge:name1-name2)`
  Example: `[Elizabeth-Nerissa](#edge:liz-nerissa)`
  Note: Just write the title as `[Elizabeth-Nerissa]`; you no longer need to include the relationship name—the site autofills it.

> For both types above, always use the names from the provided list.

* **Big Timestamp:** `[Title](#embed:timestamp url)` — same as before
* **Small Timestamp:** `[Title](timestamp url)` — same as before
* **External Links:** `[Title](link)` — same as before

#### About Relationship Cards

For relationship cards, make sure to **include the title** (in comment form) at the very top of the file.
![image](https://github.com/user-attachments/assets/358f5281-d7c6-4f3f-8223-d3515daa527a)


---

That’s it! Have fun writing—let’s keep things organized and consistent.
