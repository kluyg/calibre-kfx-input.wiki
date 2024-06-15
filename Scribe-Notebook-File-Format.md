Kindle Scribe notebook files are binary files. They are stored on the Kindle Scribe filesystem in a hidden `.notebooks` folder. Inside `.notebooks` folder each notebook is a subfolder with a 36-character UUID name, e.g. `1850ba62-93b2-8d4a-2b29-ce734b002402`. Inside the UUID folder there are two files:
* `nbk` - binary file that stores Kindle Scribe notebook
* `nbk-journal` - empty binary file

`nbk` file binary format is KFX - a proprietary format used by Amazon for Kindle ebooks. It's based on [Amazon ION](https://amazon-ion.github.io/ion-docs/index.html) data serialization format. KFX files have many specific formats, see https://wiki.mobileread.com/wiki/KFX. Kindle Scribe `nbk` files use KPF file format - KFX data is stored in a [SQLite](https://wiki.mobileread.com/wiki/SQLite) database.

<img width="1831" alt="Hex View of an example nbk file" src="https://github.com/kluyg/calibre-kfx-input/assets/1544721/f61e32cf-f4d6-48c7-9872-023219d02695">

<img width="1840" alt="Hex Compare between two example nbk files" src="https://github.com/kluyg/calibre-kfx-input/assets/1544721/31766aa0-0857-41a1-a658-54256a1fc881">


`nbk` file structure:
* first bytes are a signature specifying that the format: "SQLite format 3" followed by a `NULL` character (`\x00`)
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
