The `Display` kernel command can take various command parameters to set things like the pen color, starting position, font, and maximum width. Normally to draw text with a shadow, you would call `Display` twice. To draw the outlined text in *Space Quest 4*, that game uses two separate fonts, one regular and one a matching outline, and then calls `Display` twice. Each separate `Display` call involves setting a few things up, parsing the whole argument list, and so on. So in a bid to optimize this and allow outlined text with only one font and no extra space between characters like in SQ4, I added a *stroke* command.

The command takes one argument, specifying which of the eight positions around the text should be stroked. This is given as a bitfield where 1 is to the right, 2 is the bottom right, 4 is the bottom, and so on up to 128 in the top right. A simple shadow can thus be drawn with `dsSTROKE 2`, a more solid shadow with `dsSTROKE 7` (1 + 2 + 4 or right, bottom right, bottom), a simple outline with `dsSTROKE 85`, and a fully-enclosing outline with `dsSTROKE 255`.

```clojure
(Display "This is an example" dsCOORD 35 190 dsALIGN alCENTER dsFONT 3 dsCOLOR 66 dsSTROKE 85)
```

![](https://raw.githubusercontent.com/Kawa-oneechan/SCI11-Plus/master/.assets/dsstroke.png)