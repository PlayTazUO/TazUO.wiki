# Durability Gump
This is a separate gump you can have open to monitor the durability of equipped items  
![image](https://user-images.githubusercontent.com/3859393/230729242-236c68a3-fe80-4da4-a89e-2e0ee34e59c5.png)

You can access this via the menu on the new paperdoll or this button on the old paperdoll:  
![image](https://user-images.githubusercontent.com/3859393/230729275-4f3ee11a-7878-420b-a127-80ce88438170.png)  
![image](https://user-images.githubusercontent.com/3859393/230729290-44540c9a-2e67-4b6c-bce3-9d6e8dc26963.png)

## Watching other mobiles
The tracker is not limited to your own character. Open **any mobile's paperdoll** and the
client requests that mobile's equipment properties. Once durability data arrives, a small
durability-tracker icon appears on that paperdoll; click it to open the tracker. The window
title is prefixed with the mobile's name (for example `Gordon - Equipment Durability`) so
it is clear whose equipment you are looking at.

The icon stays hidden until at least one equipped item has readable durability data. For
other mobiles this depends on the server sending their item properties.

## Reading durability from tooltips
Durability is parsed from each item's property/tooltip text. The default pattern matches
text like `Durability 45 / 255`. If your server words it differently, adjust the
`durability_regex` key in your language file (for example `Data/language.EN.ini`):

```ini
durability_regex=(?<=Durability )(\d*) / (\d*)
```

The pattern must match the text that contains the values in `current / max` form — the
matched text is split on `/`, so `45 / 255` works. (The default uses two capture groups,
but the parsing only needs the matched span.) The change takes effect on the next launch,
like other `language.ini` edits. See
[Language Translations](https://tazuo.org/?q=language+translations).
