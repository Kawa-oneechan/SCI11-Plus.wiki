The `Kawa` kernel call collects some random stuff I came up with that doesn't really fit under existing kernel calls.

### `DoAlert`
`(Kawa 0 {text})` displays the given text as if a system error has occurred. Nice and dramatic. ScummVM shows the text in a ScummVM message box.
### `ZaWarudo`
`(Kawa 1 from to)` - Takes the given range of color palette entries and inverts them.
### `SetTitleColors`
`(Kawa 2 back text)` - By default, SCI window title bars are white on black. This command, which is ignored in ScummVM, lets you pick your own.
### `Gestalt`
`(Kawa 3)` - returns a value with the 1 bit set if you're running a debug build, the 2 bit if menu support is included, and the 4 bit if UTF-8 support is included. That is, a debug build with UTF-8 support returns 5. Always returns 3 in ScummVM.
