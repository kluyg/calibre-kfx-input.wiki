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
				unknownName := fmt.Sprintf("LocalSID_%d", fieldName.LocalSID)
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
2024/06/27 01:18:54 unmarshal metadata: map[LocalSID_169:[map[LocalSID_170:[0x14000112f30 0x14000112f70 0x14000112fa0] LocalSID_178:{nil 351 nil}] map[LocalSID_170:[0x14000113030 0x14000113070] LocalSID_178:0x14000112ff0]]]
2024/06/27 01:18:54 unmarshal book_metadata: map[LocalSID_491:[map[LocalSID_258:[map[LocalSID_307:0x14000113620 LocalSID_492:0x140001135f0]] LocalSID_495:0x140001135b0]]]
2024/06/27 01:18:54 unmarshal document_data: map[LocalSID_169:[map[LocalSID_170:[0x14000113bd0 0x14000113c10 0x14000113c40] LocalSID_178:{nil 351 nil}] map[LocalSID_170:[0x14000113cd0 0x14000113d10] LocalSID_178:0x14000113c90]] nmdl.template_id:0x14000113b60]
```

One of the blobs seems to encode the pen strokes:
```
2024/06/27 01:29:46 unmarshal lxl0JYIquQ_yu1yd2nlYRTwC: map[
LocalSID_146:[
map[
	LocalSID_159:{nil 270 nil} LocalSID_598:0x14000320800 LocalSID_98:[0x14000276e68 0x14000276e70 0x14000276e78 0x14000276e90 0x14000276ea8 0x14000276ec0]
	nmdl.brush_type:7
	nmdl.color:0
	nmdl.random_seed:0
	nmdl.stroke_bounds:[1664 1021 2250 2162]
	nmdl.stroke_points:map[
		nmdl.density_adjust_factor:[1 1 154 0 0 0 20 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 100]
		nmdl.num_points:154
		nmdl.position_x:[1 1 154 0 0 0 20 69 213 213 77 77 68 69 213 213 77 84 68 68 68 77 109 213 212 68 213 221 84 212 93 214 213 69 69 93 84 213 69 70 68 84 77 94 69 78 212 212 68 213 86 101 116 100 85 68 85 100 109 101 84 212 221 237 237 223 233 239 254 237 253 157 238 245 213 85 102 70 117 101 101 86 81 76 4 4 4]
		nmdl.position_y:[1 1 154 0 0 0 41 254 102 84 70 84 101 85 100 85 69 87 97 119 81 102 117 21 101 77 69 77 212 244 223 237 254 238 233 159 253 237 217 153 157 228 237 222 222 238 222 222 79 229 86 17 113 118 103 117 117 118 86 87 87 86 117 117 116 21 85 212 212 212 94 221 238 223 238 244 237 237 237 221 77 212 228 12 1 11 4 4 4 4 4 4 4 4 5 4 4 4 4]
		nmdl.pressure:[1 1 154 0 0 0 17 145 17 17 17 17 25 153 153 153 153 97 22 21 25 68 245 233 145 158 217 126 111 23 81 149 95 25 94 225 17 17 121 153 150 233 25 217 20 225 158 217 145 153 25 109 17 225 153 153 209 145 153 21 153 23 209 145 21 25 85 241 214 68 103 97 254 105 29 217 25 65 153 153 153 153 145 45 15 4 8 15 18 20 29 21 28 21 6 8 9 14 9 24 30 32 41 34 11 9 18 7 5 6 4 4 6 6 4 8 4 9 4 6 7 17 34 62 43 25 60 35 21 12 7 9 6 6 7 9 4 11 9 5 4 8 13 12 5 7 7 6 6 7 12 12 5 5 7 11 4 5 8 11 16 6 4 15 6 4 5 4 4 10 9 6 4 11 12 29 46 68 92 120 230 116 15]
		nmdl.thickness_adjust_factor:[1 1 154 0 0 0 20 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 100]
		nmdl.tilt_x:[1 1 154 0 0 0 36 68 65 148 68 68 68 68 68 68 68 68 68 68 68 68 65 148 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 65 148 68 68 68 68 68 68 68 68 65 148 145 68 68 68 68 68 68 68 68 68 84 11 100 100 100 100 200 200 100 100 100 100]
		nmdl.tilt_y:[1 1 154 0 0 0 36 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 25 145 68 68 68 68 68 68 25 68 68 68 68 68 68 68 68 68 68 68 145 68 25 68 68 68 68 68 68 68 25 68 68 68 68 184 11 100 100 100 100 100 100 100 100 100 100 200 200]
	]
	nmdl.thickness:0x14000276e40
	nmdl.type:{"nmdl.stroke" 828 nil}
]
map[
	LocalSID_159:{nil 270 nil} LocalSID_598:0x140003209b0 LocalSID_98:[0x14000277018 0x14000277020 0x14000277028 0x14000277040 0x14000277058 0x14000277070]
	nmdl.brush_type:7
	nmdl.color:0
	nmdl.random_seed:0
	nmdl.stroke_bounds:[2041 1625 2512 2017]
	nmdl.stroke_points:map[
		nmdl.density_adjust_factor:[1 1 108 0 0 0 20 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 100]
		nmdl.num_points:108
		nmdl.position_x:[1 1 108 0 0 0 46 212 100 109 68 77 77 77 77 238 239 237 237 84 71 85 87 85 93 116 101 117 101 101 102 86 86 100 77 222 222 237 238 77 221 228 229 228 77 93 93 212 237 213 221 86 70 101 103 86 86 118 101 100 60 1]
		nmdl.position_y:[1 1 108 0 0 0 25 77 68 93 70 69 69 69 213 85 101 102 85 85 68 68 84 109 77 93 68 253 237 223 222 244 254 239 222 68 78 221 85 214 209 86 118 116 101 84 69 87 119 21 86 214 212 77 221 95 239 238 158 157 90 4 4 4 4 4]
		nmdl.pressure:[1 1 108 0 0 0 34 145 20 153 153 239 153 153 153 153 20 116 121 23 145 153 25 21 212 221 110 93 247 209 29 25 213 30 17 113 17 17 153 153 153 217 30 149 25 153 233 145 145 100 25 65 217 73 153 153 153 153 153 17 178 2 59 1 158 18 32 21 41 24 5 17 15 20 19 19 11 13 4 4 5 4 8 8 5 5 5 5 5 6 6 9 6 4 13 7 11 10 10 9 19 6 6 6 11 9 6 13 8 4 4 22 18 4 8 10 4 4 12 10 18 4 7 25 36 42 62 39 32 32 31 69 151 125 222 69]
		nmdl.thickness_adjust_factor:[1 1 108 0 0 0 20 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 100]
		nmdl.tilt_x:[1 1 108 0 0 0 36 68 68 68 68 68 68 68 68 68 68 68 65 148 68 68 68 68 68 68 68 68 68 68 68 68 65 148 68 68 145 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 68 184 11 100 100 200 200 200 200]
		nmdl.tilt_y:[1 1 108 0 0 0 41 20 68 68 68 68 68 68 68 65 148 68 68 68 68 68 73 20 68 68 68 68 68 68 68 68 68 73 20 68 68 25 68 68 68 68 68 68 68 68 25 68 68 68 68 68 68 68 68 68 68 73 20 68 228 12 200 200 200 200 200 200 100 100 100 100 200 200 200 200]
	]
	nmdl.thickness:0x14000276ff0
	nmdl.type:{"nmdl.stroke" 828 nil}
]
...
```