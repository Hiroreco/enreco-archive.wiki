## Glossary Guide

The **Glossary** page displays information and images about various in-game elements such as dungeons, weapons, lore, buildings, and anything else you find interesting or worth documenting. Think of it as a lightweight wiki.

This guide will walk you through the process of adding your own entry.

> ⚠️ Since this is a major update, you will only be adding your entries on the `dev-glossary-page` branch instead of `recap` in order to not affect other workflows. This is only temporary, once the feature is live we'll switch back to editing on the recap branch

---

### 📄 Creating an Entry

1. Navigate to:
   `recap-data/glossary`

2. Choose the appropriate category for your entry.

3. Create a new `.md` file using a **kebab-case** format for the filename.
   For example:
   `dungeon-of-atlantis.md`

> ⚠️ The filename serves as the unique ID for the entry, so keep it consistent and lowercase, with words separated by hyphens.

---

### ✍️ Writing Content

Writing an entry is just like writing any other cards (with the exception #edge and #node tags are **not allowed**).

Each entry must have **at least two sections**:

* `Overview`
* `Details`

Refer to the example cards if you're unsure of the structure.

At the top of the file, include the **`properties` comment block**, which defines essential metadata displayed on the site.

You can use the template provided here: [Notes](https://github.com/Hiroreco/enreco-archive/wiki/Notes)

---

### 🖼️ Adding Images

1. Go to:
   `shared-resources/images/glossary`

2. Choose the category of your entry.

3. Create a folder with the **exact same name** as your entry's ID.
   For example:
   `dungeon-of-atlantis/`

4. Place all related images inside that folder, keep in mind about their names (see below).

---

#### 🖼️ Main Display Image

The image that shares the **exact same name** as your entry ID (e.g., `dungeon-of-atlantis.png`) will be used as the **main thumbnail/display image**.

---

#### 🖼️ Gallery Images

Any images with a numerical suffix after the entry name will be treated as **gallery images**.

Example:

* `dungeon-of-atlantis-0.png`
* `dungeon-of-atlantis-1.png`
* `dungeon-of-atlantis-2.png`

Their titles will be pulled from the content you've written in the card's content, in the order they appear.

---

That’s it! Have fun archiving.
