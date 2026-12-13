Автоматическая проверка (Dataview). Пустой раздел = всё в порядке.

## Возможные дубли
Названия, которые совпадают с точностью до регистра, «ё», латиницы/кириллицы (A/А) и знаков препинания.
```dataviewjs
const conf = {A:"А",B:"В",C:"С",E:"Е",H:"Н",K:"К",M:"М",O:"О",P:"Р",T:"Т",X:"Х",a:"а",c:"с",e:"е",o:"о",p:"р",x:"х",y:"у"};
const key = s => s.replace(/[ABCEHKMOPTXacepoxy]/g, ch => conf[ch]).toLowerCase().replace(/ё/g, "е").replace(/[^a-zа-я0-9]/g, "");
const groups = {};
for (const f of app.vault.getMarkdownFiles()) (groups[key(f.basename)] ??= []).push(f.path);
const dups = Object.values(groups).filter(g => g.length > 1);
dups.length ? dups.forEach(g => dv.paragraph(g.map(p => dv.fileLink(p)).join(" ⟷ "))) : dv.paragraph("✅ нет");
```

## Латиница и кириллица в одном слове
```dataviewjs
const bad = app.vault.getMarkdownFiles().filter(f => f.basename.split(/[\s,()\-]+/).some(w => /[a-z]/i.test(w) && /[а-яё]/i.test(w)));
bad.length ? dv.list(bad.map(f => dv.fileLink(f.path))) : dv.paragraph("✅ нет");
```

## Битые ссылки
Ссылки на заметки, которых нет (опечатка в названии или заметку переименовали снаружи Obsidian).
```dataviewjs
const un = app.metadataCache.unresolvedLinks;
const rows = [];
for (const [src, links] of Object.entries(un)) for (const l of Object.keys(links)) rows.push([dv.fileLink(src), l]);
rows.length ? dv.table(["где", "ссылка на"], rows) : dv.paragraph("✅ нет");
```

## Заметки, на которые никто не ссылается
Их можно найти только поиском. Добавь в тему или удали.
```dataviewjs
const skip = p => p.file.folder.startsWith("templates") || p.file.folder.startsWith("Excalidraw")
  || ["home", "проверка vault", "правила vault"].includes(p.file.name);
const orphans = dv.pages().where(p => !skip(p) && p.file.inlinks.length === 0).sort(p => p.file.name);
orphans.length ? dv.list(orphans.file.link) : dv.paragraph("✅ нет");
```

## Пустые и почти пустые
```dataviewjs
const small = dv.pages().where(p => !p.file.folder.startsWith("templates") && p.file.size < 100).sort(p => p.file.size);
small.length ? dv.table(["заметка", "байт"], small.map(p => [p.file.link, p.file.size])) : dv.paragraph("✅ нет");
```

## Черновики (#черновик)
```dataview
LIST FROM #черновик
```
