[Home](Home) ▸ [Lua Api](Lua-Api) ▸ [Functions](Functions) ▸ **Functions (Memory)**

Read memory.

```lua
memRead(address, len);
```

Paramenters:
- address: a address to read
- len: length of data to read

Returns: a string with the data

---

Write memory.

```lua
memWrite(address, data, len);
```

Paramenters:
- address: a address to write
- data: data to write
- len: length of data to write

---

Scan all address signatures according to the pattern.

```lua
patternScan(pattern, offset);
```

Paramenters:
- pattern: a pattern to search
- offset: offset to add to the final address

---

Get address by symbol.

```lua
getAddressFromSymbol(address);
```

Paramenters:
- symbol: a symbol to search

---

Compare a address with given pattern.

```lua
compareData(address, pattern);
```

Paramenters:
- address: a address to compare with pattern
- pattern: a pattern to compare