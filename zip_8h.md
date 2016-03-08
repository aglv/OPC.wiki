zip.h
opc/config.h
opc/file.h
opc/container.h
opc/opc.h
opc/internal.h
assert.h
libxml/xmlstring.h
opc/zip.h
plib/plib.h
opc/container.h
opc/config.h
opc/file.h
opc/zip.h
opc/internal.h
opc/xmlreader.h
opc/opc.h
mce/textreader.h
OPC\_ZIP\_SEGMENT\_INFO\_STRUCT
OPC\_DEFAULT\_GROWTH\_HINT
512
Default growth hint of an OPC stream.

struct
OPC\_ZIP\_STRUCT
typedef struct OPC\_ZIP\_STRUCT opcZip
opcZip
Handle to a ZIP archive. internal.h

struct
OPC\_ZIPINPUTSTREAM\_STRUCT
typedef struct OPC\_ZIPINPUTSTREAM\_STRUCT opcZipInputStream
opcZipInputStream
Handle to a raw ZIP input stream. internal.h

struct
OPC\_ZIPOUTPUTSTREAM\_STRUCT
typedef struct OPC\_ZIPOUTPUTSTREAM\_STRUCT opcZipOutputStream
opcZipOutputStream
Handle to a raw ZIP output stream. internal.h

struct
OPC\_ZIP\_SEGMENT\_INFO\_STRUCT
typedef struct OPC\_ZIP\_SEGMENT\_INFO\_STRUCT opcZipSegmentInfo\_t
opcZipSegmentInfo\_t
Holds all information of a ZIP segment.

int
typedef int opcZipLoaderOpenCallback(void \*iocontext)
(void \*iocontext)
opcZipLoaderOpenCallback
opcZipLoader

int
typedef int opcZipLoaderSkipCallback(void \*iocontext)
(void \*iocontext)
opcZipLoaderSkipCallback
opcZipLoader

int
typedef int opcZipLoaderReadCallback(void \*iocontext, char \*buffer,
int len)
(void \*iocontext, char \*buffer, int len)
opcZipLoaderReadCallback
opcZipLoader

int
typedef int opcZipLoaderCloseCallback(void \*iocontext)
(void \*iocontext)
opcZipLoaderCloseCallback
opcZipLoader

opc\_error\_t
(
typedef opc\_error\_t( opcZipLoaderSegmentCallback\_t) (void
\*iocontext, void \*userctx, opcZipSegmentInfo\_t \*info,
opcZipLoaderOpenCallback \*open, opcZipLoaderReadCallback \*read,
opcZipLoaderCloseCallback \*close, opcZipLoaderSkipCallback \*skip)
)(void \*iocontext, void \*userctx, opcZipSegmentInfo\_t \*info,
opcZipLoaderOpenCallback \*open, opcZipLoaderReadCallback \*read,
opcZipLoaderCloseCallback \*close, opcZipLoaderSkipCallback \*skip)
opcZipLoaderSegmentCallback\_t
opcZipLoader

opc\_error\_t
(
typedef opc\_error\_t( opcZipSegmentReleaseCallback) (opcZip \*zip,
opc\_uint32\_t segment\_id)
)(opcZip \*zip, opc\_uint32\_t segment\_id)
opcZipSegmentReleaseCallback
opcZipClose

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

opcZip
\*
opcZip\* opcZipCreate
(opcIO\_t \*io)
opcZipCreate
opcIO\_t
\*
io
Creates an empty ZIP archive with the given `io`.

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

opc\_error\_t
opc\_error\_t opcZipGC
(opcZip \*zip)
opcZipGC
opcZip
\*
zip
Garbage collection on the passed `zip` archive. This will e.g. make
deleted files available as free space.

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

The ZIP file backend of an OPC container.
