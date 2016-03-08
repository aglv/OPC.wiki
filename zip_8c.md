zip.c
opc/opc.h
opc/helper.h
libxml/xmlmemory.h
libxml/globals.h
string.h
stdio.h
internal.h
libxml/xmlwriter.h
opc/helper.h
assert.h
mce/helper.h
opc/properties.h
libxml/xmlstring.h
opc/xmlwriter.h
opc/zip.c
opc/zip.h
opc/inputstream.h
internal.h
libxml/xmlmemory.h
plib/plib.h
opc/relation.h
opc/container.h
opc/config.h
string.h
libxml/globals.h
opc/xmlreader.h
opc/file.h
mce/textwriter.h
opc/outputstream.h
libxml/xmlreader.h
opc/part.h
mce/config.h
zlib.h
opc/opc.h
stdio.h
mce/textreader.h
OPC\_ZIPLOADER\_IO\_HELPER\_STRUCT
OPC\_READ\_LITTLE\_ENDIAN
io
raw
type
val
opc\_uint8\_t
aux;\\ int ret;\\ int i=0;\\ if (NULL!=val) {\\ \*val=0;\\ }\\
while(i\<sizeof(type) && (1==(ret=opcZipRawReadU8(io, raw, &aux)))) {\\
if (NULL!=val) {\\ \*val|=((type)aux)\<\<(i\<\<3);\\ }\\ i++;\\ }\\
return (i==sizeof(type)?i:ret);\\
void \*
static void\* ensureItem
(void \*\*array\_, puint32\_t items, puint32\_t item\_size)
ensureItem
void \*\*
array\_
puint32\_t
items
puint32\_t
item\_size
opcZipSegment
\*
static opcZipSegment\* ensureSegment
(opcZip \*zip)
ensureSegment
opcZip
\*
zip
opc\_uint32\_t
static opc\_uint32\_t \_opcZipFileRead
(opcIO\_t \*io, opc\_uint8\_t \*buf, opc\_uint32\_t buf\_len)
\_opcZipFileRead
opcIO\_t
\*
io
opc\_uint8\_t
\*
buf
opc\_uint32\_t
buf\_len
opc\_uint32\_t
static opc\_uint32\_t \_opcZipFileWrite
(opcIO\_t \*io, const opc\_uint8\_t \*buf, opc\_uint32\_t buf\_len)
\_opcZipFileWrite
opcIO\_t
\*
io
const
opc\_uint8\_t
\*
buf
opc\_uint32\_t
buf\_len
opc\_error\_t
static opc\_error\_t \_opcZipFileClose
(opcIO\_t \*io)
\_opcZipFileClose
opcIO\_t
\*
io
opc\_ofs\_t
static opc\_ofs\_t \_opcZipFileSeek
(opcIO\_t \*io, opc\_ofs\_t ofs, opcFileSeekMode whence)
\_opcZipFileSeek
opcIO\_t
\*
io
opc\_ofs\_t
ofs
opcFileSeekMode
whence
opc\_error\_t
static opc\_error\_t \_opcZipFileGrow
(opcIO\_t \*io, opc\_uint32\_t abs)
\_opcZipFileGrow
opcIO\_t
\*
io
opc\_uint32\_t
abs
opc\_error\_t
opc\_error\_t \_opcZipFileMove
(opcIO\_t \*io, opc\_ofs\_t dest, opc\_ofs\_t src, opc\_ofs\_t len)
\_opcZipFileMove
opcIO\_t
\*
io
opc\_ofs\_t
dest
opc\_ofs\_t
src
opc\_ofs\_t
len
opc\_error\_t
opc\_error\_t \_opcZipFileTrim
(opcIO\_t \*io, opc\_ofs\_t new\_size)
\_opcZipFileTrim
opcIO\_t
\*
io
opc\_ofs\_t
new\_size
opc\_error\_t
opc\_error\_t \_opcZipFileFlush
(opcIO\_t \*io)
\_opcZipFileFlush
opcIO\_t
\*
io
opcZip
\*
opcZip\* opcZipCreate
(opcIO\_t \*io)
opcZipCreate
opcIO\_t
\*
io
Creates an empty ZIP archive with the given `io`.

void
void opcZipClose
(opcZip \*zip, opcZipSegmentReleaseCallback \*releaseCallback)
opcZipClose
opcZip
\*
zip
opcZipSegmentReleaseCallback
\*
releaseCallback
Closes the ZIP archive `zip` and will call `releaseCallback` for every
segment to give the implementer a chance to free user resources.

opc\_error\_t
static opc\_error\_t \_opcZipFileSeekRawState
(opcIO\_t \*io, opcFileRawState \*rawState, puint32\_t new\_ofs)
\_opcZipFileSeekRawState
opcIO\_t
\*
io
opcFileRawState
\*
rawState
puint32\_t
new\_ofs
opc\_uint32\_t
static opc\_uint32\_t opcZipRawWrite
(opcIO\_t \*io, opcFileRawState \*raw, const opc\_uint8\_t \*buffer,
opc\_uint32\_t len)
opcZipRawWrite
opcIO\_t
\*
io
opcFileRawState
\*
raw
const
opc\_uint8\_t
\*
buffer
opc\_uint32\_t
len
opc\_error\_t
static opc\_error\_t opcZipInitRawState
(opcIO\_t \*io, opcFileRawState \*rawState)
opcZipInitRawState
opcIO\_t
\*
io
opcFileRawState
\*
rawState
int
static int opcZipRawWriteU8
(opcIO\_t \*io, opcFileRawState \*raw, opc\_uint8\_t val)
opcZipRawWriteU8
opcIO\_t
\*
io
opcFileRawState
\*
raw
opc\_uint8\_t
val
int
static int opcZipRawWrite8
(opcIO\_t \*io, opcFileRawState \*raw, opc\_int8\_t val)
opcZipRawWrite8
opcIO\_t
\*
io
opcFileRawState
\*
raw
opc\_int8\_t
val
int
static int opcZipRawWriteZero
(opcIO\_t \*io, opcFileRawState \*raw, opc\_uint32\_t count)
opcZipRawWriteZero
opcIO\_t
\*
io
opcFileRawState
\*
raw
opc\_uint32\_t
count
int
static int opcZipRawWriteU16
(opcIO\_t \*io, opcFileRawState \*raw, opc\_uint16\_t val)
opcZipRawWriteU16
opcIO\_t
\*
io
opcFileRawState
\*
raw
opc\_uint16\_t
val
int
static int opcZipRawWriteU32
(opcIO\_t \*io, opcFileRawState \*raw, opc\_uint32\_t val)
opcZipRawWriteU32
opcIO\_t
\*
io
opcFileRawState
\*
raw
opc\_uint32\_t
val
opc\_error\_t
static opc\_error\_t opcZipInitRawBuffer
(opcIO\_t \*io, opcFileRawBuffer \*rawBuffer)
opcZipInitRawBuffer
opcIO\_t
\*
io
opcFileRawBuffer
\*
rawBuffer
opc\_uint16\_t
static opc\_uint16\_t opcZipCalculateHeaderSize
(const char \*name8, opc\_uint16\_t name8\_len, opc\_bool\_t extra,
opc\_uint16\_t \*name8\_max)
opcZipCalculateHeaderSize
const char \*
name8
opc\_uint16\_t
name8\_len
opc\_bool\_t
extra
opc\_uint16\_t
\*
name8\_max
opc\_uint32\_t
static opc\_uint32\_t opcZipRawWriteSegmentHeaderEx
(opcIO\_t \*io, opcFileRawState \*rawState, const char \*name8,
opc\_uint16\_t name8\_len, opc\_uint16\_t bit\_flag, opc\_uint32\_t
crc32, opc\_uint16\_t compression\_method, opc\_ofs\_t compressed\_size,
opc\_ofs\_t uncompressed\_size, opc\_uint16\_t header\_size,
opc\_uint16\_t growth\_hint)
opcZipRawWriteSegmentHeaderEx
opcIO\_t
\*
io
opcFileRawState
\*
rawState
const char \*
name8
opc\_uint16\_t
name8\_len
opc\_uint16\_t
bit\_flag
opc\_uint32\_t
crc32
opc\_uint16\_t
compression\_method
opc\_ofs\_t
compressed\_size
opc\_ofs\_t
uncompressed\_size
opc\_uint16\_t
header\_size
opc\_uint16\_t
growth\_hint
opc\_error\_t
static opc\_error\_t opcZipRawWriteCentralDirectoryEx
(opcIO\_t \*io, opcFileRawState \*rawState, const char \*name8,
opc\_uint16\_t name8\_len, opc\_uint16\_t bit\_flag, opc\_uint32\_t
crc32, opc\_uint16\_t compression\_method, opc\_ofs\_t compressed\_size,
opc\_ofs\_t uncompressed\_size, opc\_uint16\_t header\_size,
opc\_uint16\_t growth\_hint, opc\_ofs\_t stream\_ofs)
opcZipRawWriteCentralDirectoryEx
opcIO\_t
\*
io
opcFileRawState
\*
rawState
const char \*
name8
opc\_uint16\_t
name8\_len
opc\_uint16\_t
bit\_flag
opc\_uint32\_t
crc32
opc\_uint16\_t
compression\_method
opc\_ofs\_t
compressed\_size
opc\_ofs\_t
uncompressed\_size
opc\_uint16\_t
header\_size
opc\_uint16\_t
growth\_hint
opc\_ofs\_t
stream\_ofs
opc\_error\_t
static opc\_error\_t opcZipRawWriteEndOfCentralDirectoryEx
(opcIO\_t \*io, opcFileRawState \*rawState, opc\_ofs\_t
central\_dir\_start\_ofs, opc\_uint32\_t segments)
opcZipRawWriteEndOfCentralDirectoryEx
opcIO\_t
\*
io
opcFileRawState
\*
rawState
opc\_ofs\_t
central\_dir\_start\_ofs
opc\_uint32\_t
segments
int
static int opcZipRawReadBuffer
(opcIO\_t \*io, opcFileRawBuffer \*raw, opc\_uint8\_t \*buffer,
opc\_uint32\_t buf\_len)
opcZipRawReadBuffer
opcIO\_t
\*
io
opcFileRawBuffer
\*
raw
opc\_uint8\_t
\*
buffer
opc\_uint32\_t
buf\_len
opc\_uint32\_t
static opc\_uint32\_t opcZipRawPeekHeaderSignature
(opcIO\_t \*io, opcFileRawBuffer \*raw)
opcZipRawPeekHeaderSignature
opcIO\_t
\*
io
opcFileRawBuffer
\*
raw
opc\_error\_t
static opc\_error\_t opcZipRawFill
(opcIO\_t \*io, opcFileRawBuffer \*raw, opc\_uint32\_t max)
opcZipRawFill
opcIO\_t
\*
io
opcFileRawBuffer
\*
raw
opc\_uint32\_t
max
opc\_uint32\_t
static opc\_uint32\_t opcZipRawInflateBuffer
(opcIO\_t \*io, opcFileRawBuffer \*raw, opcZipInflateState \*state,
opc\_uint8\_t \*buffer, opc\_uint32\_t buf\_len)
opcZipRawInflateBuffer
opcIO\_t
\*
io
opcFileRawBuffer
\*
raw
opcZipInflateState
\*
state
opc\_uint8\_t
\*
buffer
opc\_uint32\_t
buf\_len
int
static int opcZipRawReadU8
(opcIO\_t \*io, opcFileRawBuffer \*raw, opc\_uint8\_t \*val)
opcZipRawReadU8
opcIO\_t
\*
io
opcFileRawBuffer
\*
raw
opc\_uint8\_t
\*
val
int
static int opcZipRawRead8
(opcIO\_t \*io, opcFileRawBuffer \*raw, opc\_int8\_t \*val)
opcZipRawRead8
opcIO\_t
\*
io
opcFileRawBuffer
\*
raw
opc\_int8\_t
\*
val
int
static int opcZipRawReadU16
(opcIO\_t \*io, opcFileRawBuffer \*raw, opc\_uint16\_t \*val)
opcZipRawReadU16
opcIO\_t
\*
io
opcFileRawBuffer
\*
raw
opc\_uint16\_t
\*
val
int
static int opcZipRawRead16
(opcIO\_t \*io, opcFileRawBuffer \*raw, opc\_int16\_t \*val)
opcZipRawRead16
opcIO\_t
\*
io
opcFileRawBuffer
\*
raw
opc\_int16\_t
\*
val
int
static int opcZipRawReadU32
(opcIO\_t \*io, opcFileRawBuffer \*raw, opc\_uint32\_t \*val)
opcZipRawReadU32
opcIO\_t
\*
io
opcFileRawBuffer
\*
raw
opc\_uint32\_t
\*
val
int
static int opcZipRawRead32
(opcIO\_t \*io, opcFileRawBuffer \*raw, opc\_int32\_t \*val)
opcZipRawRead32
opcIO\_t
\*
io
opcFileRawBuffer
\*
raw
opc\_int32\_t
\*
val
int
static int opcZipRawReadU64
(opcIO\_t \*io, opcFileRawBuffer \*raw, opc\_uint64\_t \*val)
opcZipRawReadU64
opcIO\_t
\*
io
opcFileRawBuffer
\*
raw
opc\_uint64\_t
\*
val
int
static int opcZipRawRead64
(opcIO\_t \*io, opcFileRawBuffer \*raw, opc\_int64\_t \*val)
opcZipRawRead64
opcIO\_t
\*
io
opcFileRawBuffer
\*
raw
opc\_int64\_t
\*
val
int
static int opcZipRawSkipBytes
(opcIO\_t \*io, opcFileRawBuffer \*raw, opc\_uint32\_t len)
opcZipRawSkipBytes
opcIO\_t
\*
io
opcFileRawBuffer
\*
raw
opc\_uint32\_t
len
int
static int opcZipRawReadString
(opcIO\_t \*io, opcFileRawBuffer \*raw, xmlChar \*str, opc\_uint32\_t
str\_len, opc\_uint32\_t str\_max)
opcZipRawReadString
opcIO\_t
\*
io
opcFileRawBuffer
\*
raw
xmlChar \*
str
opc\_uint32\_t
str\_len
opc\_uint32\_t
str\_max
opc\_bool\_t
static opc\_bool\_t opcZipRawReadLocalFileEx
(opcIO\_t \*io, opcFileRawBuffer \*raw, xmlChar \*name, opc\_uint32\_t
name\_size, opc\_uint32\_t \*name\_len, opc\_uint32\_t \*header\_size,
opc\_uint32\_t \*min\_header\_size, opc\_uint32\_t \*compressed\_size,
opc\_uint32\_t \*uncompressed\_size, opc\_uint16\_t \*bit\_flag,
opc\_uint32\_t \*crc32, opc\_uint16\_t \*compression\_method,
opc\_ofs\_t \*stream\_ofs, opc\_uint16\_t \*growth\_hint)
opcZipRawReadLocalFileEx
opcIO\_t
\*
io
opcFileRawBuffer
\*
raw
xmlChar \*
name
opc\_uint32\_t
name\_size
opc\_uint32\_t
\*
name\_len
opc\_uint32\_t
\*
header\_size
opc\_uint32\_t
\*
min\_header\_size
opc\_uint32\_t
\*
compressed\_size
opc\_uint32\_t
\*
uncompressed\_size
opc\_uint16\_t
\*
bit\_flag
opc\_uint32\_t
\*
crc32
opc\_uint16\_t
\*
compression\_method
opc\_ofs\_t
\*
stream\_ofs
opc\_uint16\_t
\*
growth\_hint
opc\_error\_t
static opc\_error\_t opcZipRawSkipFileData
(opcIO\_t \*io, opcFileRawBuffer \*raw, opc\_uint32\_t compressed\_size)
opcZipRawSkipFileData
opcIO\_t
\*
io
opcFileRawBuffer
\*
raw
opc\_uint32\_t
compressed\_size
opc\_error\_t
static opc\_error\_t opcZipRawReadDataDescriptor
(opcIO\_t \*io, opcFileRawBuffer \*raw, opc\_uint16\_t bit\_flag,
opc\_uint32\_t \*compressed\_size, opc\_uint32\_t \*uncompressed\_size,
opc\_uint32\_t \*crc32, opc\_uint32\_t \*trailing\_bytes)
opcZipRawReadDataDescriptor
opcIO\_t
\*
io
opcFileRawBuffer
\*
raw
opc\_uint16\_t
bit\_flag
opc\_uint32\_t
\*
compressed\_size
opc\_uint32\_t
\*
uncompressed\_size
opc\_uint32\_t
\*
crc32
opc\_uint32\_t
\*
trailing\_bytes
opc\_error\_t
static opc\_error\_t opcZipInitInflateState
(opcFileRawState \*rawState, opc\_uint32\_t compressed\_size,
opc\_uint32\_t uncompressed\_size, opc\_uint16\_t compression\_method,
opcZipInflateState \*state)
opcZipInitInflateState
opcFileRawState
\*
rawState
opc\_uint32\_t
compressed\_size
opc\_uint32\_t
uncompressed\_size
opc\_uint16\_t
compression\_method
opcZipInflateState
\*
state
opc\_error\_t
static opc\_error\_t opcZipCleanupInflateState
(opcFileRawState \*rawState, opc\_uint32\_t compressed\_size,
opc\_uint32\_t uncompressed\_size, opcZipInflateState \*state)
opcZipCleanupInflateState
opcFileRawState
\*
rawState
opc\_uint32\_t
compressed\_size
opc\_uint32\_t
uncompressed\_size
opcZipInflateState
\*
state
opc\_uint32\_t
static opc\_uint32\_t opcZipRawReadFileData
(opcIO\_t \*io, opcFileRawBuffer \*rawBuffer, opcZipInflateState
\*state, opc\_uint8\_t \*buffer, opc\_uint32\_t buf\_len)
opcZipRawReadFileData
opcIO\_t
\*
io
opcFileRawBuffer
\*
rawBuffer
opcZipInflateState
\*
state
opc\_uint8\_t
\*
buffer
opc\_uint32\_t
buf\_len
int
static int opcZipLoaderOpen
(void \*iocontext)
opcZipLoaderOpen
void \*
iocontext
int
static int opcZipLoaderRead
(void \*iocontext, char \*buffer, int len)
opcZipLoaderRead
void \*
iocontext
char \*
buffer
int
len
int
static int opcZipLoaderClose
(void \*iocontext)
opcZipLoaderClose
void \*
iocontext
int
static int opcZipLoaderSkip
(void \*iocontext)
opcZipLoaderSkip
void \*
iocontext
opc\_error\_t
opc\_error\_t opcZipLoader
(opcIO\_t \*io, void \*userctx, opcZipLoaderSegmentCallback\_t
\*segmentCallback)
opcZipLoader
opcIO\_t
\*
io
void \*
userctx
opcZipLoaderSegmentCallback\_t
\*
segmentCallback
Walks every segment in a ZIP archive and calls the `segmentCallback`
callback method. The implementer `segmentCallback` method must then
eiher use the passed `open`, `read` and `close` methods to read the
stream or the passed `skip` methods to skip the stream. This method can
be used to e.g. read ZIP file in stream mode.

opcZipInputStream
\*
opcZipInputStream\* opcZipOpenInputStream
(opcZip \*zip, opc\_uint32\_t segment\_id)
opcZipOpenInputStream
opcZip
\*
zip
opc\_uint32\_t
segment\_id
Creates an input stream for the segment with `segment_id`.
opcZipLoadSegment opcZipCreateSegment

opc\_error\_t
opc\_error\_t opcZipCloseInputStream
(opcZip \*zip, opcZipInputStream \*stream)
opcZipCloseInputStream
opcZip
\*
zip
opcZipInputStream
\*
stream
Free all resources of the input stream.

opc\_uint32\_t
opc\_uint32\_t opcZipReadInputStream
(opcZip \*zip, opcZipInputStream \*stream, opc\_uint8\_t \*buf,
opc\_uint32\_t buf\_len)
opcZipReadInputStream
opcZip
\*
zip
opcZipInputStream
\*
stream
opc\_uint8\_t
\*
buf
opc\_uint32\_t
buf\_len
Read maximal `buf_len` bytes from the input stream into . Returns the
number of bytes read.

opc\_uint32\_t
static opc\_uint32\_t opcZipAppendSegmentEx
(opcZip \*zip, opc\_ofs\_t stream\_ofs, opc\_ofs\_t segment\_size,
opc\_uint16\_t padding, opc\_uint32\_t header\_size, opc\_uint16\_t
bit\_flag, opc\_uint32\_t crc32, opc\_uint16\_t compression\_method,
opc\_ofs\_t compressed\_size, opc\_ofs\_t uncompressed\_size,
opc\_uint32\_t growth\_hint, const xmlChar \*partName, opc\_bool\_t
relsSegment)
opcZipAppendSegmentEx
opcZip
\*
zip
opc\_ofs\_t
stream\_ofs
opc\_ofs\_t
segment\_size
opc\_uint16\_t
padding
opc\_uint32\_t
header\_size
opc\_uint16\_t
bit\_flag
opc\_uint32\_t
crc32
opc\_uint16\_t
compression\_method
opc\_ofs\_t
compressed\_size
opc\_ofs\_t
uncompressed\_size
opc\_uint32\_t
growth\_hint
const xmlChar \*
partName
opc\_bool\_t
relsSegment
opc\_uint32\_t
opc\_uint32\_t opcZipLoadSegment
(opcZip \*zip, const xmlChar \*partName, opc\_bool\_t rels\_segment,
opcZipSegmentInfo\_t \*info)
opcZipLoadSegment
opcZip
\*
zip
const xmlChar \*
partName
opc\_bool\_t
rels\_segment
opcZipSegmentInfo\_t
\*
info
Load segment information into `info`. If `rels_segment` is -1 then load
the info for part with name `partName`. Otherwise load the segment
information for the ".rels." segment of `partName`. Returns the
segment\_id.

opc\_uint32\_t
opc\_uint32\_t opcZipCreateSegment
(opcZip \*zip, const xmlChar \*partName, opc\_bool\_t relsSegment,
opc\_uint32\_t segment\_size, opc\_uint32\_t growth\_hint,
opc\_uint16\_t compression\_method, opc\_uint16\_t bit\_flag)
opcZipCreateSegment
opcZip
\*
zip
const xmlChar \*
partName
opc\_bool\_t
relsSegment
opc\_uint32\_t
segment\_size
opc\_uint32\_t
growth\_hint
opc\_uint16\_t
compression\_method
opc\_uint16\_t
bit\_flag
Create a segment with the given parameters. Returns the segment\_id.

opc\_error\_t
opc\_error\_t opcZipGC
(opcZip \*zip)
opcZipGC
opcZip
\*
zip
Garbage collection on the passed `zip` archive. This will e.g. make
deleted files available as free space.

void
static void opcZipSegmentCalcReal
(opcZip \*zip, opc\_uint32\_t segment\_id, opc\_ofs\_t \*real\_padding,
opc\_ofs\_t \*real\_ofs)
opcZipSegmentCalcReal
opcZip
\*
zip
opc\_uint32\_t
segment\_id
opc\_ofs\_t
\*
real\_padding
opc\_ofs\_t
\*
real\_ofs
opc\_bool\_t
static opc\_bool\_t opcZipValidate
(opcZip \*zip, opc\_ofs\_t \*append\_ofs)
opcZipValidate
opcZip
\*
zip
opc\_ofs\_t
\*
append\_ofs
void
static void opcZipTrim
(opcZip \*zip, opc\_ofs\_t \*append\_ofs)
opcZipTrim
opcZip
\*
zip
opc\_ofs\_t
\*
append\_ofs
void
static void opcZipUpdateLocalFileHeader
(opcZip \*zip)
opcZipUpdateLocalFileHeader
opcZip
\*
zip
void
static void opcZipAppendDirectory
(opcZip \*zip, opc\_ofs\_t append\_ofs)
opcZipAppendDirectory
opcZip
\*
zip
opc\_ofs\_t
append\_ofs
opc\_error\_t
opc\_error\_t opcZipCommit
(opcZip \*zip, opc\_bool\_t trim)
opcZipCommit
opcZip
\*
zip
opc\_bool\_t
trim
Commits all buffers and writes the ZIP archives local header
directories. if `trim` is true then padding bytes will be removed, i.e.
the ZIP file size fill be minimalized.

opcZipOutputStream
\*
opcZipOutputStream\* opcZipOpenOutputStream
(opcZip \*zip, opc\_uint32\_t \*segment\_id)
opcZipOpenOutputStream
opcZip
\*
zip
opc\_uint32\_t
\*
segment\_id
Opens an existing ouput stream for reading. The `*segment_id` will be
set to -1 and reset on opcZipCloseOutputStream. opcZipCloseOutputStream

opcZipOutputStream
\*
opcZipOutputStream\* opcZipCreateOutputStream
(opcZip \*zip, opc\_uint32\_t \*segment\_id, const xmlChar \*partName,
opc\_bool\_t relsSegment, opc\_uint32\_t segment\_size, opc\_uint32\_t
growth\_hint, opc\_uint16\_t compression\_method, opc\_uint16\_t
bit\_flag)
opcZipCreateOutputStream
opcZip
\*
zip
opc\_uint32\_t
\*
segment\_id
const xmlChar \*
partName
opc\_bool\_t
relsSegment
opc\_uint32\_t
segment\_size
opc\_uint32\_t
growth\_hint
opc\_uint16\_t
compression\_method
opc\_uint16\_t
bit\_flag
Creates an output stream for the segment with `segment_id`. If
`*segment_id` is -1 then a new segment will be created. Otherwise the
segment with `*segment_id` will be overwritten.

opc\_uint32\_t
static opc\_uint32\_t opcZipOutputStreamFill
(opcZip \*zip, opcZipOutputStream \*stream, const opc\_uint8\_t \*data,
opc\_uint32\_t data\_len)
opcZipOutputStreamFill
opcZip
\*
zip
opcZipOutputStream
\*
stream
const
opc\_uint8\_t
\*
data
opc\_uint32\_t
data\_len
opc\_bool\_t
static opc\_bool\_t opcZipOutputStreamFinishCompression
(opcZip \*zip, opcZipOutputStream \*stream)
opcZipOutputStreamFinishCompression
opcZip
\*
zip
opcZipOutputStream
\*
stream
void
static void opcZipMarkSegmentDeleted
(opcZip \*zip, opc\_uint32\_t segment\_id, opcZipSegmentReleaseCallback
\*releaseCallback)
opcZipMarkSegmentDeleted
opcZip
\*
zip
opc\_uint32\_t
segment\_id
opcZipSegmentReleaseCallback
\*
releaseCallback
void
static void opcZipOutputStreamFlushAndGrow
(opcZip \*zip, opcZipOutputStream \*stream)
opcZipOutputStreamFlushAndGrow
opcZip
\*
zip
opcZipOutputStream
\*
stream
void
static void opcZipOutputStreamFinishSegment
(opcZip \*zip, opcZipOutputStream \*stream)
opcZipOutputStreamFinishSegment
opcZip
\*
zip
opcZipOutputStream
\*
stream
opc\_error\_t
opc\_error\_t opcZipCloseOutputStream
(opcZip \*zip, opcZipOutputStream \*stream, opc\_uint32\_t
\*segment\_id)
opcZipCloseOutputStream
opcZip
\*
zip
opcZipOutputStream
\*
stream
opc\_uint32\_t
\*
segment\_id
Will close the stream and free all resources. Additionally the new
segment id will be stored in `*segment_id`. opcZipOpenOutputStream

opc\_uint32\_t
opc\_uint32\_t opcZipWriteOutputStream
(opcZip \*zip, opcZipOutputStream \*stream, const opc\_uint8\_t \*buf,
opc\_uint32\_t buf\_len)
opcZipWriteOutputStream
opcZip
\*
zip
opcZipOutputStream
\*
stream
const
opc\_uint8\_t
\*
buf
opc\_uint32\_t
buf\_len
Write `buf_len` bytes to `buf`. Returns the number of bytes written.

opc\_uint32\_t
opc\_uint32\_t opcZipGetFirstSegmentId
(opcZip \*zip)
opcZipGetFirstSegmentId
opcZip
\*
zip
Returns the first segment id or -1. Use the following code to iterarte
through all segments.




opcZipGetNextSegmentId

opc\_uint32\_t
opc\_uint32\_t opcZipGetNextSegmentId
(opcZip \*zip, opc\_uint32\_t segment\_id)
opcZipGetNextSegmentId
opcZip
\*
zip
opc\_uint32\_t
segment\_id
Returns the next segment id or -1. opcZipGetFirstSegmentId

opc\_error\_t
opc\_error\_t opcZipGetSegmentInfo
(opcZip \*zip, opc\_uint32\_t segment\_id, const xmlChar \*\*name,
opc\_bool\_t \*rels\_segment, opc\_uint32\_t \*crc)
opcZipGetSegmentInfo
opcZip
\*
zip
opc\_uint32\_t
segment\_id
const xmlChar \*\*
name
opc\_bool\_t
\*
rels\_segment
opc\_uint32\_t
\*
crc
Returns info about the given segment id.

opc\_bool\_t
opc\_bool\_t opcZipSegmentDelete
(opcZip \*zip, opc\_uint32\_t \*first\_segment, opc\_uint32\_t
\*last\_segment, opcZipSegmentReleaseCallback \*releaseCallback)
opcZipSegmentDelete
opcZip
\*
zip
opc\_uint32\_t
\*
first\_segment
opc\_uint32\_t
\*
last\_segment
opcZipSegmentReleaseCallback
\*
releaseCallback
Marks a given segments as deleted. opcZipGC
