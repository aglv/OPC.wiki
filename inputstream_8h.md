inputstream.h
opc/config.h
opc/opc.h
assert.h
libxml/xmlstring.h
opc/inputstream.h
plib/plib.h
opc/config.h
opc/inputstream.h
opc/internal.h
opc/xmlreader.h
opc/opc.h
mce/textreader.h
struct
OPC\_CONTAINER\_INPUTSTREAM\_STRUCT
typedef struct OPC\_CONTAINER\_INPUTSTREAM\_STRUCT
opcContainerInputStream
opcContainerInputStream
Internal type which represents a binary input stream.

opcContainerInputStream
\*
opcContainerInputStream\* opcContainerOpenInputStream
(opcContainer \*container, const xmlChar \*name)
opcContainerOpenInputStream
opcContainer
\*
container
const xmlChar \*
name
Opens the part `name` of the `container` for reading.

opc\_uint32\_t
opc\_uint32\_t opcContainerReadInputStream
(opcContainerInputStream \*stream, opc\_uint8\_t \*buffer,
opc\_uint32\_t buffer\_len)
opcContainerReadInputStream
opcContainerInputStream
\*
stream
opc\_uint8\_t
\*
buffer
opc\_uint32\_t
buffer\_len
Reads maximal `buffer_len` bytes from the input `stream` to `buffer`.
The number of byes read or "0" in case of an error or end-of-stream.

opc\_error\_t
opc\_error\_t opcContainerCloseInputStream
(opcContainerInputStream \*stream)
opcContainerCloseInputStream
opcContainerInputStream
\*
stream
Closes the input stream and releases all system resources.

opcCompressionOption\_t
opcCompressionOption\_t opcContainerGetInputStreamCompressionOption
(opcContainerInputStream \*stream)
opcContainerGetInputStreamCompressionOption
opcContainerInputStream
\*
stream
Returns the type of compression used for the stream.
