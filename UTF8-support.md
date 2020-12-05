American releases of Sierra SCI games used font resources with only 128 glyphs, matching the ASCII-7 standard layout *except* for the special graphics in the first couple spots. European releases (French, German, Italian...) used fonts with usually 226 glyphs, matching the CP-437 character set but removing all the line and box drawing characters, stopping at `ß`. SCI Companion is an ANSI application matching the locale of the system, so on a western system it interprets text strings according to the Windows-1252 character set. This is especially *fun* when looking at translated Sierra games.

But the font resources don't know and don't care.

Since SCI font resources can contain up to 65536 glyphs, memory permitting, it's tempting to add a way to actually *use* thousands of them in strings. With some custom tooling to bypass SCI Companion's ANSI nature, you could have a game show text in French, Japanese (even if it's only *kana*), and Russian, without having to mix encoding systems.

Obviously the best system to use here is UTF-8. If only because it includes ASCII-7.

When SCI11+ prepares to draw or measure a text string, it looks at the current port's font property. If that font has less than 256 characters in it, the string is processed byte by byte like it always had been. If the font contains more than 256, the string is processed as UTF-8, which may well give the exact same result if the string is effectively ASCII-7.

**TODO** Describe the "folded" blocks.

**TODO** Describe the new kernel functions.