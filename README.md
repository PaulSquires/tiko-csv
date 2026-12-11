# csv

A tiko package: CSV tables with a header row. Cells are read by column name, the separator is
sniffed (`,` `;` tab `|`), and a table is written back. The splitting is std's
`strings.SplitCsv`, which follows RFC 4180: separators inside quotes, doubled quotes, newlines
inside quotes, CRLF or LF.

```
tiko add paulsquires/csv
```

```
#import "csv/tables"

dim as tables.Table t
if tables.Parse( "name;qty" & !"\n" & "apple;3" & !"\n", t ) then
    print t.Field( 0, "qty" )            ' 3
    print tables.ToText( t, ",", true )   ' name,qty / apple,3
end if
```

## API

Module `csv/tables`:

- `tables.Table` is the table type: `dim as tables.Table t`, filled by `Parse`. Its fields are
  private in practice; read it through the methods below.
- `Parse( text, t [, sep] ) as boolean` reads a text into a table. The first record is the
  header. Leave `sep` out to sniff the separator. Returns false for an unclosed quote or an
  empty text.
- `Sniff( text ) as ustring` gives the separator of `,` `;` tab `|` that splits the first
  records evenly.
- `ToText( t [, sep [, lf]] ) as ustring` writes the table as CSV. Records end in CRLF unless
  `lf` is true.
- The `Table` methods are:
  - `RowCount`, `ColumnCount`;
  - `Column( name )`, which is -1 when no column has that name;
  - `Name( col )`, `Cell( row, col )`, `Field( row, name )`;
  - `Ragged( )`, the number of rows that were not the header's width; short rows are padded
    with "" and long ones cut;
  - `Separator( )`.

MIT licence.
