Notice: 
Please follow these steps before use any tutorials because all of unused data is used for unmodified correction.

1.Search and remove all of `usused` files and delete `.INCLUDE "unused"` line in ASM files.

Example:

Remove `unused_1bfe2.asm`.

The first step search `unused_1bfe2.asm` files then remove it.

The second step delete `.INCLUDE .../unused_1bfe2.asm` line in ASM files.

Remove [unused/unused_1bfe2.asm](https://github.com/lsmmega/mm1/blob/master/unused/unused_1bfe2.asm):
```diff
-	.BYTE $77, $E6, $02, $74, $77, $E7, $02, $7C
-	.BYTE $77, $E8, $02, $84, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00
```

Edit [miscellaneous.asm](https://github.com/lsmmega/mm1/blob/master/miscellaneous.asm):
```diff
-.INCLUDE "unused/unused_1bfe2.asm"
```

2.Edit [mm1.cfg](https://github.com/lsmmega/mm1/blob/master/mm1.cfg) `MEMORY`.

Search and remove `unused` files, run `make` and build, the ROM size and address won't be corrected. Because ld65 isn't fill data automatically in general. So this step fix it and fill data automatically.

Example:

Remove [unused/unused_1bfe2.asm](https://github.com/lsmmega/mm1/blob/master/unused/unused_1bfe2.asm) and fill data automatically.

[miscellaneous.asm](https://github.com/lsmmega/mm1/blob/master/miscellaneous.asm):
```diff
.SEGMENT "BANK06"
...
-.INCLUDE "unused/unused_1bfe2.asm"
...
```

Well [unused/unused_1bfe2.asm](https://github.com/lsmmega/mm1/blob/master/unused/unused_1bfe2.asm) has been removed, this file in `.SEGMENT "BANK06"`, so go to [mm1.cfg](https://github.com/lsmmega/mm1/blob/master/mm1.cfg) find and edit it to `fill = yes`:

```diff
MEMORY {
	ROMH:  start = $0,    size = $10,   fill = yes;
	ROM00: start = $8000, size = $4000, bank = $00;
	ROM01: start = $8000, size = $4000, bank = $01;
	ROM02: start = $8000, size = $4000, bank = $02;
	ROM03: start = $8000, size = $4000, bank = $03;
	ROM04: start = $8000, size = $4000, bank = $04, fill = yes, fillval = $FF;
	ROM05: start = $8000, size = $4000, bank = $05, fill = yes;
-	ROM06: start = $8000, size = $4000, bank = $06, fill = yes;
+	ROM06: start = $8000, size = $4000, bank = $06, fill = yes;
	ROM07: start = $C000, size = $4000, bank = $07;
}
```
Then the left `unused` file removed be same.
