Update: Deprecated, now uses automatic piece size calculation.

2^19 = 524 288 = 512 KiB for filesizes between 512 MiB - 1024 MiB

2^20 = 1 048 576 = 1024 KiB for filesizes between 1 GiB - 2 GiB

2^21 = 2 097 152 = 2048 KiB for filesizes between 2 GiB - 4 GiB

2^22 = 4 194 304 = 4096 KiB for filesizes between 4 GiB - 8 GiB

2^23 = 8 388 608 = 8192 KiB for filesizes between 8 GiB - 16 GiB

2^24 = 16 777 216 = 16384 KiB for filesizes between 16 GiB - 512 GiB This is the max you should ever have to use.

2^25 = 33 554 432 = 32768 KiB (note that utorrent versions before 3.x CANNOT load torrents with this or higher piece-size)

Source: [Seedboxes.cc](https://seedboxes.helpjuice.com/How-to/128173-how-to-create-a-torrent-via-the-command-line)