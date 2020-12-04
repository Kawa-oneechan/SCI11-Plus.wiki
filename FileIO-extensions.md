SCI32 added several more subfunctions to `FileIO`. Some of these were *interesting* and have been added to SCI11+'s `FileIO`:
* `(FileIO 13 fd)`: reads and returns a single byte from the given stream.
* `(FileIO 14 fd byte)`: writes a single byte to the given stream.
* `(FileIO 15 fd)`: reads and returns a single 16-bit word from the given stream.
* `(FileIO 16 fd word)`: writes a single 16-bit word to the given stream.

Why? Because these four are much neater to use. That's all there is to it.