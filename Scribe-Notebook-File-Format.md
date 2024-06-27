Kindle Scribe notebook files are binary files. They are stored on the Kindle Scribe filesystem in a hidden `.notebooks` folder. Inside `.notebooks` folder each notebook is a subfolder with a 36-character UUID name, e.g. `1850ba62-93b2-8d4a-2b29-ce734b002402`. Inside the UUID folder there are two files:
* `nbk` - binary file that stores Kindle Scribe notebook
* `nbk-journal` - empty binary file

`nbk` file binary format is KFX - a proprietary format used by Amazon for Kindle ebooks. It's based on [Amazon ION](https://amazon-ion.github.io/ion-docs/index.html) data serialization format. KFX files have many specific formats, see https://wiki.mobileread.com/wiki/KFX. Kindle Scribe `nbk` files use KPF file format - KFX data is stored in a [SQLite](https://wiki.mobileread.com/wiki/SQLite) database.

<img width="1831" alt="Hex View of an example nbk file" src="https://github.com/kluyg/calibre-kfx-input/assets/1544721/f61e32cf-f4d6-48c7-9872-023219d02695">

<img width="1840" alt="Hex Compare between two example nbk files" src="https://github.com/kluyg/calibre-kfx-input/assets/1544721/31766aa0-0857-41a1-a658-54256a1fc881">


`nbk` file structure:
* first bytes are a signature specifying the format: "SQLite format 3" followed by a `NULL` character (`\x00`)
* at 1024 bytes offset starts a section that seems to always start with bytes `FA 50 0A 5F 01`, section size is 1024 bytes
* at 2048 bytes offset starts a section that is filled with zeroes, section size is 2048 bytes
* at 4096 bytes offset starts a section with SQLite DB

After removal of the `FA 50 0A 5F 01` section, the file can be opened by sqlite3:

```
{ dd bs=1024 count=1 ; dd bs=1024 skip=1 ; } </Users/strebkov/kindle_scribe/.notebooks/1850ba62-93b2-8d4a-2b29-ce734b002402/nbk >/Users/strebkov/kindle_scribe/converted_notebooks/1850ba62-93b2-8d4a-2b29-ce734b002402_nbk.sqlite3

sqlite3 /Users/strebkov/kindle_scribe/converted_notebooks/1850ba62-93b2-8d4a-2b29-ce734b002402_nbk.sqlite3

sqlite> .schema
CREATE TABLE capabilities(key char(20), version smallint, primary key (key, version)) without rowid;
CREATE TABLE fragments(id char(40), payload_type char(10), payload_value blob, primary key (id));
CREATE TABLE fragment_properties(id char(40), key char(40), value char(40), primary key (id, key, value)) without rowid;
CREATE TABLE local_delta_fragments(id char(40), payload_type char(10), payload_value blob, deleted smallint, primary key (id));
CREATE TABLE local_action_fragments(action_id char(40), payload_type char(10), payload_value blob, primary key (action_id));
```

Out of those 5 tables, only `local_delta_fragments` seems to have useful data:
```
sqlite> select * from capabilities ;
db.delta_update|1
db.schema|1
sqlite> select * from fragments ;
sqlite> select * from fragment_properties ;
sqlite> select * from local_action_fragments ;
sqlite> select * from local_delta_fragments  ;
$ion_symbol_table|blob|�|0
eidbucket_5|blob|�|0
eidbucket_23|blob|�|0
lxl0JYIquQ_yu1yd2nlYRTw9|blob|�|0
zxl0JYIquQ_yu1yd2nlYRTw5|blob|�|0
lxl0JYIquQ_yu1yd2nlYRTw3|blob|�|0
zxl0JYIquQ_yu1yd2nlYRTw6|blob|�|0
cxl0JYIquQ_yu1yd2nlYRTw1|blob|�|0
eidbucket_6|blob|�|0
eidbucket_55|blob|�|0
lxl0JYIquQ_yu1yd2nlYRTwC|blob|�|0
content_features|blob|�|0
lxl0JYIquQ_yu1yd2nlYRTw14|blob|�|0
lxl0JYIquQ_yu1yd2nlYRTw16|blob|�|0
eidbucket_7|blob|�|0
eidbucket_25|blob|�|0
lxl0JYIquQ_yu1yd2nlYRTw1J|blob|�|0
cxl0JYIquQ_yu1yd2nlYRTw1E|blob|�|0
lxl0JYIquQ_yu1yd2nlYRTw19|blob|�|0
lxl0JYIquQ_yu1yd2nlYRTw1G|blob|�|0
lxl0JYIquQ_yu1yd2nlYRTw1N|blob|�|0
cxl0JYIquQ_yu1yd2nlYRTw1-spm|blob|�|0
cxl0JYIquQ_yu1yd2nlYRTw12-spm|blob|�|0
cxl0JYIquQ_yu1yd2nlYRTw1E-spm|blob|�|0
zxl0JYIquQ_yu1yd2nlYRTw6-spm|blob|�|0
zxl0JYIquQ_yu1yd2nlYRTw2G-spm|blob|�|0
yj.section_pid_count_map|blob|�|0
eidbucket_31|blob|�|0
eidbucket_33|blob|�|0
eidbucket_34|blob|�|0
zxl0JYIquQ_yu1yd2nlYRTw2G|blob|�|0
zxl0JYIquQ_yu1yd2nlYRTw2F|blob|�|0
cxl0JYIquQ_yu1yd2nlYRTw12|blob|�|0
metadata|blob|�|0
book_metadata|blob|�|0
document_data|blob|�|0
book_navigation|blob|�|0
```

The actual blobs can be decoded using e.g. http://github.com/amazon-ion/ion-go/ion library.

The `$ion_symbol_table` blob contains [SymbolTable](https://pkg.go.dev/github.com/amzn/ion-go/ion#SymbolTable):
>	// Imports returns the symbol tables this table imports.\
>	Imports() [][SharedSymbolTable](https://pkg.go.dev/github.com/amzn/ion-go/ion#SharedSymbolTable)\
>	// Symbols returns the symbols this symbol table defines.\
>	Symbols() [][string](https://pkg.go.dev/builtin#string)\
>	// MaxID returns the maximum ID this symbol table defines.\
>	MaxID() [uint64](https://pkg.go.dev/builtin#uint64)


`$ion_symbol_table` imports a single shared symbol table `{name: "YJ_symbols", version: 10, maxID: 816}`. Unfortunately we don't have access to that shared symbol table, but knowing `maxID: 816` we can "fake" it - more on that later.

`$ion_symbol_table` defines 27 symbols:
* nmdl.type
* nmdl.free_form
* nmdl.stroke
* nmdl.stroke_group
* nmdl.color
* nmdl.brush_type
* nmdl.max_resolution_x
* nmdl.max_resolution_y
* nmdl.thickness
* nmdl.canvas_width
* nmdl.canvas_height
* nmdl.normalized_ppi
* nmdl.position_x
* nmdl.position_y
* nmdl.pressure
* nmdl.tilt_x
* nmdl.tilt_y
* nmdl.num_points
* nmdl.stroke_points
* nmdl.stroke_bounds
* nmdl.chunked
* nmdl.chunk_threshold
* nmdl.template_id
* nmdl.template_type
* nmdl.thickness_adjust_factor
* nmdl.density_adjust_factor
* nmdl.random_seed

Using `$ion_symbol_table` we can decode the rest of the blobs, I had to modify the `ion-go/ion/unmarshal.go` slightly because by default it ignores the "unknown" fields, but since we don't have "YJ_symbols" shared symbol table, many fields will be "unknown" and will be ignored. We don't want that:

https://github.com/amazon-ion/ion-go/blob/v1.5.0/ion/unmarshal.go#L234
```
		if fieldName != nil && fieldName.Text != nil {
			name := fieldName.Text
```
I modified to
```
		if fieldName != nil {
			var name *string
			if fieldName.Text != nil {
				name = fieldName.Text
			} else {
				unknownName := fmt.Sprintf("LocalSID %d", fieldName.LocalSID)
				name = &unknownName
			}
```
I also had to modify `readBVM` method in `ion-go/ion/binaryreader.go`, the method doc comment says:
> // ReadBVM reads a BVM, validates it, and resets the local symbol table.
The `and resets the local symbol table` part was giving me trouble, so I got rid of that:

https://github.com/amazon-ion/ion-go/blob/v1.5.0/ion/binaryreader.go#L285
```
	switch major {
	case 1:
		switch minor {
		case 0:
			r.lst = V1SystemSymbolTable
			return nil
		}
	}
```
I modified to
```
	switch major {
	case 1:
		switch minor {
		case 0:
			if r.lst == nil {
				r.lst = V1SystemSymbolTable
			}
			return nil
		}
	}
```

With that I was able to read the other blobs like this:
```
	ionBytes = append(fragmentsMap["$ion_symbol_table"].PayloadValue, fragmentsMap[id].PayloadValue...)
	r := ion.NewReader(bytes.NewReader(ionBytes))
	var v interface{}
	for {
		err = ion.UnmarshalFrom(r, &v)
		if err == ion.ErrNoInput {
			break
		}
		log.Printf("unmarshal %s: %v", id, v)
	}

```

For example:
```
2024/06/27 01:15:47 unmarshal metadata: map[LocalSID 169:[map[LocalSID 170:[0x14000012f60 0x14000012fa0 0x14000012fd0] LocalSID 178:{nil 351 nil}] map[LocalSID 170:[0x14000013060 0x140000130a0] LocalSID 178:0x14000013020]]]
2024/06/27 01:15:47 unmarshal book_metadata: map[LocalSID 491:[map[LocalSID 258:[map[LocalSID 307:0x14000013650 LocalSID 492:0x14000013620]] LocalSID 495:0x140000135e0]]]
2024/06/27 01:15:47 unmarshal document_data: map[LocalSID 169:[map[LocalSID 170:[0x14000013c00 0x14000013c40 0x14000013c70] LocalSID 178:{nil 351 nil}] map[LocalSID 170:[0x14000013d00 0x14000013d40] LocalSID 178:0x14000013cc0]] nmdl.template_id:0x14000013b90]
```