# win32u

What `win32u` looks like in every Windows build since Windows 10: its classes,
functions, types and vtables, recovered by [Windissect](https://github.com/razecrs/windissect).

47 distinct binaries so far. Each is one commit, tagged `bin-<key>`.
`windows.json` lists every Windows build and the binary it shipped.

Commits follow build numbers, not release dates. Windows 10 kept getting updates after
Windows 11 began, so a 2025 Windows 10 binary can sit before a 2021 Windows 11 one, and
neighbouring commits can be different Windows versions: compare two specific binaries
rather than reading a big diff between neighbours as one update.

Unofficial: not affiliated with or endorsed by Microsoft. This is analysis output only;
no Microsoft binaries or PDBs are stored here.

## Read it

- `headers/`: recovered C++ class headers.
- `rust/`: generated Rust bindings.
- `structure/`: everything Windissect knows, without addresses, one record per line.
  This is the part to diff.
- `layout/`: the addresses, by record.

## Compare two binaries

```sh
git diff bin-<old key> bin-<new key> -- structure headers
```

The full IR of each binary, with the evidence behind every claim, is attached to the
release of the same name. Without it, rebuild everything but the evidence from the repo:

```sh
windissect rewindows join . --without-build --out ir.json
windissect diff old.json ir.json --markdown-out changes.md
```

Binaries and PDBs come from Microsoft's symbol server, found through
[Winbindex](https://winbindex.m417z.com) by m417z.

## Binaries

| binary | first shipped in | analysis |
| --- | --- | ---: |
| `1468636147-CE777C7E22FC4E43A47A1D6EF5E1AF03-1` | Windows 10.0.14393.0 | 3 |
| `1470126080-D746BAF2F0C04D5E9781C9CC9B12A2ED-1` | Windows 10.0.14393.51 | 3 |
| `1696037934-3B6375ACCE92478E991A0D030BE11A37-1` | Windows 10.0.14393.6351 | 3 |
| `1704332043-E27B9FBCFDD04A409B84DE35DE46154A-1` | Windows 10.0.14393.6614 | 3 |
| `1714796531-92C2DF48CDB149698EF1E6371F310FBF-1` | Windows 10.0.14393.6981 | 3 |
| `1717726324-2D3B06E76754484C921A6F202726B3E9-1` | Windows 10.0.14393.7070 | 3 |
| `1719286160-ECB0DAD567ED4F8BA6C22F0E2BD58626-1` | Windows 10.0.14393.7159 | 3 |
| `1722577490-23BEE15960D4489C9D976BF1BA834BD5-1` | Windows 10.0.14393.7259 | 3 |
| `1723520211-B433CD993C934D04A8E5CBF5DAD00D69-1` | Windows 10.0.14393.7336 | 3 |
| `1727398719-A646BC9227754FC6991FDCBC11B5A687-1` | Windows 10.0.14393.7428 | 3 |
| `1729906517-AE4656E0DBFD466DA12EB79F1AB03C77-1` | Windows 10.0.14393.7515 | 3 |
| `1732778962-DF430D9880C544A4A2B7C20DCB86EF36-1` | Windows 10.0.14393.7606 | 3 |
| `1734064431-6B919D363A7F44CBB0F6F488BAE70E1E-1` | Windows 10.0.14393.7699 | 3 |
| `1737442863-75955643AC8E41369D8296DD078FCEDB-1` | Windows 10.0.14393.7785 | 3 |
| `1739280062-666507DC53B0484D9FD76620870E3E92-1` | Windows 10.0.14393.7876 | 3 |
| `1743778412-ED02196E1CEF4139ADB5BE1D40E67610-1` | Windows 10.0.14393.7969 | 3 |
| `1744062739-FC85B1227B704CB58C5BB8FB756A1086-1` | Windows 10.0.14393.7973 | 3 |
| `1747709862-FE0BE543DF344F51B588638E04EFB009-1` | Windows 10.0.14393.8148 | 3 |
| `1751344310-9B556A4F29234578BBBEA06EC2CDD634-1` | Windows 10.0.14393.8246 | 3 |
| `1754105232-CCDE9DF4D4B94B82BD414B0C75207DB3-1` | Windows 10.0.14393.8330 | 3 |
| `1756877119-6800B2C550D0473AAEEEC3D002B0EE1D-1` | Windows 10.0.14393.8422 | 3 |
| `1759930001-B927EDA6B45F4379840E967203380B4D-1` | Windows 10.0.14393.8519 | 3 |
| `1761190763-7E24159C98434311B76459BCC15CD208-1` | Windows 10.0.14393.8594 | 3 |
| `1764819613-7073C8C174D44E26A08F40CEB7D4E9E8-1` | Windows 10.0.14393.8688 | 3 |
| `1767837205-CF20C5BC28334367949B176252022644-1` | Windows 10.0.14393.8783 | 3 |
| `1768883380-AE3879F767694783AD010F2B06647912-1` | Windows 10.0.14393.8868 | 3 |
| `1772275531-F1D714830D1B4A22B4333A27C10662AD-1` | Windows 10.0.14393.8957 | 3 |
| `1776015810-C10B501920CD4133A205744F1F8764D3-1` | Windows 10.0.14393.9060 | 3 |
| `1778080134-EAC7853315584F27A678136ED54912A4-1` | Windows 10.0.14393.9140 | 3 |
| `1780721984-ECA6B972088B495DBDFDF557086CEBA5-1` | Windows 10.0.14393.9234 | 3 |
| `1783743603-25B04BE7A1AD48BCAA402C3F719A3DBC-1` | Windows 10.0.14393.9339 | 3 |
| `1786206077-1B75D1A9070C4ACA8D126FC8362B99BF-1` | Windows 10.0.14393.9418 | 3 |
| `1788320175-F539C50F322B4A14B3CBD130BA62B757-1` | Windows 10.0.14393.9514 | 3 |
| `1791547922-1FF607531F5B427883111DD09D4452E7-1` | Windows 10.0.14393.9612 | 3 |
| `1793866566-6B85ED21F336449DB8BBC6536E48AA30-1` | Windows 10.0.14393.9688 | 3 |
| `3646499351-7578ECCE8F6A9CBF91BDD458681BCACD-1` | Windows 10.0.15063.0 | 3 |
| `419486921-B3E4BE89CA7FB42A2AC1E1C475284CA1-1` | Windows 10.0.16299.0 | 3 |
| `806428405-5FFD1273B41452EFF302E75F881884D8-1` | Windows 10.0.16299.19 | 3 |
| `3102412338-E7B63B3D79E4637F1D13D11EDAFB4C15-1` | Windows 10.0.17134.0 | 3 |
| `4279508411-B9CFFB2BDB97694A723B75722326117A-1` | Windows 10.0.17763.0 | 3 |
| `2056458380-46D0AE194A8E141FD1904D94D8AD40DD-1` | Windows 10.0.17763.7136 | 3 |
| `1396962555-BC2E49ABE46D2E93B278B4DECFCA62A8-1` | Windows 10.0.18362.0 | 3 |
| `3727994460-D484D5A70B8AAAA1FF287C46CC19135B-1` | Windows 10.0.19041.0 | 3 |
| `231539219-771C2E28AD611FA7EDEE8227DA66C935-1` | Windows 10.0.19041.546 | 3 |
| `3336608826-81FA8AA54C62B940172A87110CE2238A-1` | Windows 10.0.19044.4046 | 3 |
| `3760910660-48A53A638B50ADFA4C1794AE2056430F-1` | Windows 10.0.19044.5737 | 3 |
| `782987793-045A07FC5CC3A90DFCCC8B4C1918F742-1` | Windows 10.0.22000.0 | 3 |
