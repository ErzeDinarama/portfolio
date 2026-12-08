# Portfolio website

Upload the contents of this folder to a NEW GitHub repository. Settings → Pages → Deploy from a branch → main → / (root) → Save. No build needed. To preview locally use `python -m http.server 8000` in this folder and open http://localhost:8000. Opening index.html directly will not load JSON files.

## Edit your projects

Each folder under `projects/` contains `project.json`. Upload a square cover named `cover.jpg` (or change the cover filename in JSON). Missing covers show abstract placeholders. Upload additional images and list them in `content`, in desired order. Example:

```json
"content": [
  {"type":"image","file":"01.jpg","caption":"Installation view"},
  {"type":"text","heading":"Research","text":"Your text here"},
  {"type":"image","file":"02.jpg"},
  {"type":"video","file":"video.mp4"},
  {"type":"gallery","files":["03.jpg","04.jpg"]}
]
```

Other supported blocks: heading, caption, spacer, divider, embed (url). For long text use `\n` for line breaks in JSON. No trailing commas. Credits are editable key/value pairs. Tags generate orbital rings automatically; projects.json controls project order. Add projects by duplicating a folder, editing its project.json and adding its folder name to projects.json.

## CV / news

Edit news.json for now. Later publish a Google Sheet tab as CSV and put the published CSV URL in site.json → newsCsvUrl. Use headers Date (YYYY-MM-DD or YYYY-MM), Title, Type, Link, Visible. Only publish public content; all published rows may be accessible even if Visible is false. To show a published sheet itself, set newsDisplay to sheet and newsEmbedUrl to its published embed URL.

## Profile

Edit site.json for name, intro, info, contact, Instagram URL, and keyword order.

All example descriptions, tags and news are provisional. Replace before sharing widely. No real project images included.
