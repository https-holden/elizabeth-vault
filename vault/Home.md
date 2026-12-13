---
aliases:
  - Hub
---
# The Park (Shared Wiki & Podcast)

Everything for the correspondences Wikipedia and the show lives on [[Wiki|the Wiki hub]] and [[Podcast|the Podcast hub]].

```dataviewjs
const b = dv.container.createEl("button", { text: "+ New wiki entry", cls: "hub-button" });
b.onclick = async () => {
  const templater = app.plugins.plugins["templater-obsidian"].templater;
  const template = app.vault.getAbstractFileByPath("Templates/Wiki Entry Template.md");
  await templater.create_new_note_from_template(template, app.vault.getAbstractFileByPath("Wiki/Entries"), "New entry", true);
};
```

```dataviewjs
const b = dv.container.createEl("button", { text: "+ New podcast episode", cls: "hub-button" });
b.onclick = async () => {
  const templater = app.plugins.plugins["templater-obsidian"].templater;
  const template = app.vault.getAbstractFileByPath("Templates/Episode Template.md");
  await templater.create_new_note_from_template(template, app.vault.getAbstractFileByPath("Podcast/Episodes"), "Episode NN", true);
};
```

![[Wiki.base#Recent]]

# Private Beds (Just for You)

Morning pages and dream journals stay strictly on your computer and never go into the public wiki.

## Morning pages

Three pages, raw and unfiltered. **Cmd+Shift+M** from anywhere, or click below.

```dataviewjs
const b = dv.container.createEl("button", { text: "+ New morning pages", cls: "hub-button" });
b.onclick = () => app.commands.executeCommandById("home-button:new-morning-pages");
```

![[Morning Pages.base#Recent]]

## Dream journal

```dataviewjs
const b = dv.container.createEl("button", { text: "+ New dream entry", cls: "hub-button" });
b.onclick = async () => {
  const templater = app.plugins.plugins["templater-obsidian"].templater;
  const template = app.vault.getAbstractFileByPath("Templates/Dream Template.md");
  const today = window.moment().format("YYYY-MM-DD");
  await templater.create_new_note_from_template(template, app.vault.getAbstractFileByPath("Dreams"), `${today} Dream`, true);
};
```

![[Dreams.base#Recent]]

# Help

[[Readme|How this vault works]] · Zen mode: **Cmd+Shift+P** · Find any note: **Cmd+O**
