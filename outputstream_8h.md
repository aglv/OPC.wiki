outputstream.h
opc/config.h
opc/opc.h
assert.h
libxml/xmlstring.h
plib/plib.h
opc/config.h
opc/outputstream.h
opc/internal.h
opc/xmlreader.h
opc/outputstream.h
opc/opc.h
mce/textreader.h
struct
OPC\_CONTAINER\_OUTPUTSTREAM\_STRUCT
typedef struct OPC\_CONTAINER\_OUTPUTSTREAM\_STRUCT
opcContainerOutputStream
opcContainerOutputStream
Internal type which represents a binary output stream.

opcContainerOutputStream
\*
opcContainerOutputStream\* opcContainerCreateOutputStream
(opcContainer \*container, const xmlChar \*name, opcCompressionOption\_t
compression\_option)
opcContainerCreateOutputStream
opcContainer
\*
container
const xmlChar \*
name
opcCompressionOption\_t
compression\_option
Open the part `name` or writing in `container` with compression
`compression_option`. Make sure the part exists! opcPartCreate.

opc\_uint32\_t
opc\_uint32\_t opcContainerWriteOutputStream
(opcContainerOutputStream \*stream, const opc\_uint8\_t \*buffer,
opc\_uint32\_t buffer\_len)
opcContainerWriteOutputStream
opcContainerOutputStream
\*
stream
const
opc\_uint8\_t
\*
buffer
opc\_uint32\_t
buffer\_len
Write `buffer_len` bytes from `buffer` to `stream`. Returns the number
of bytes written.

opc\_error\_t
opc\_error\_t opcContainerCloseOutputStream
(opcContainerOutputStream \*stream)
opcContainerCloseOutputStream
opcContainerOutputStream
\*
stream
Close the `stream` and free all associated resources.
