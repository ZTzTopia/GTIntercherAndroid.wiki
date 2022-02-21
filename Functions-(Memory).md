[Home](Home) ▸ [Lua Api](Lua-Api) ▸ [Functions](Functions) ▸ **Functions (Memory)**

#### <a name="memRead">
Read memory.
```lua
memRead(address, len);
```
Paramenters:
- address: a address to read
- len: length of data to read

Returns: a string with the data

---

#### <a name="memWrite">
Write memory.
```lua
memWrite(address, data, len);
```
Paramenters:
- address: a address to write
- data: data to write
- len: length of data to write

---

#### <a name="patternScan">
Scan all address signatures according to the pattern.
```lua
patternScan(pattern, offset);
```
Paramenters:
- pattern: a pattern to search
- offset: offset to add to the final address

---

#### <a name="getAddressFromSymbol">
Get address by symbol.
```lua
getAddressFromSymbol(address);
```
Paramenters:
- symbol: a symbol to search

---

#### <a name="compareData">
Compare a address with given pattern.
```lua
compareData(address, pattern);
```
Paramenters:
- address: a address to compare with pattern
- pattern: a pattern to compare