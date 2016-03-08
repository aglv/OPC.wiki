helper.c
mce/helper.h
libxml/xmlmemory.h
assert.h
mce/helper.c
mce/helper.h
libxml/xmlstring.h
libxml/xmlmemory.h
plib/plib.h
mce/config.h
stdio.h
pbool\_t
static pbool\_t mceQNameLevelLookupEx
(mceQNameLevelSet\_t \*qname\_level\_set, const xmlChar \*ns, const
xmlChar \*ln, puint32\_t \*pos, pbool\_t ignore\_ln)
mceQNameLevelLookupEx
mceQNameLevelSet\_t
\*
qname\_level\_set
const xmlChar \*
ns
const xmlChar \*
ln
puint32\_t \*
pos
pbool\_t
ignore\_ln
mceQNameLevel\_t
\*
mceQNameLevel\_t\* mceQNameLevelLookup
(mceQNameLevelSet\_t \*qname\_level\_set, const xmlChar \*ns, const
xmlChar \*ln, pbool\_t ignore\_ln)
mceQNameLevelLookup
mceQNameLevelSet\_t
\*
qname\_level\_set
const xmlChar \*
ns
const xmlChar \*
ln
pbool\_t
ignore\_ln
Lookup a tiple (ns, ln, level) via `ns` and `ln`. If `ignore_ln` is
PTRUE then the first tiple matching `ns` will be returned.

pbool\_t
pbool\_t mceQNameLevelAdd
(mceQNameLevelSet\_t \*qname\_level\_set, const xmlChar \*ns, const
xmlChar \*ln, puint32\_t level)
mceQNameLevelAdd
mceQNameLevelSet\_t
\*
qname\_level\_set
const xmlChar \*
ns
const xmlChar \*
ln
puint32\_t
level
Add a new tiple (ns, ln, level) to the triple set `qname_level_set`. The
`ns_sub` string is optional and will not be touched.

pbool\_t
pbool\_t mceQNameLevelCleanup
(mceQNameLevelSet\_t \*qname\_level\_set, puint32\_t level)
mceQNameLevelCleanup
mceQNameLevelSet\_t
\*
qname\_level\_set
puint32\_t
level
Remove all triples (ns, ln, level) where the level greater or equal to
`level`.

pbool\_t
pbool\_t mceSkipStackPush
(mceSkipStack\_t \*skip\_stack, puint32\_t level\_start, puint32\_t
level\_end, mceSkipState\_t state)
mceSkipStackPush
mceSkipStack\_t
\*
skip\_stack
puint32\_t
level\_start
puint32\_t
level\_end
mceSkipState\_t
state
Push a new skip intervall (level\_start, level\_end, state) on the stack
`skip_stack`.

void
void mceSkipStackPop
(mceSkipStack\_t \*skip\_stack)
mceSkipStackPop
mceSkipStack\_t
\*
skip\_stack
Pop the intervall (ns, ln, level) from the stack `qname_level_array`.

mceSkipItem\_t
\*
mceSkipItem\_t\* mceSkipStackTop
(mceSkipStack\_t \*skip\_stack)
mceSkipStackTop
mceSkipStack\_t
\*
skip\_stack
Returns top item or NULL.

pbool\_t
pbool\_t mceSkipStackSkip
(mceSkipStack\_t \*skip\_stack, puint32\_t level)
mceSkipStackSkip
mceSkipStack\_t
\*
skip\_stack
puint32\_t
level
Returns TRUE, if the `level` is in the top skip intervall.

pbool\_t
pbool\_t mceCtxInit
(mceCtx\_t \*ctx)
mceCtxInit
mceCtx\_t
\*
ctx
Initialize the mceCtx\_t `ctx`.

pbool\_t
pbool\_t mceCtxCleanup
(mceCtx\_t \*ctx)
mceCtxCleanup
mceCtx\_t
\*
ctx
Cleanup, i.e. release all resourced from the mceCtx\_t `ctx`.

pbool\_t
pbool\_t mceCtxUnderstandsNamespace
(mceCtx\_t \*ctx, const xmlChar \*ns)
mceCtxUnderstandsNamespace
mceCtx\_t
\*
ctx
const xmlChar \*
ns
Register the namespace in `ctx`.

pbool\_t
pbool\_t mceCtxSuspendProcessing
(mceCtx\_t \*ctx, const xmlChar \*ns, const xmlChar \*ln)
mceCtxSuspendProcessing
mceCtx\_t
\*
ctx
const xmlChar \*
ns
const xmlChar \*
ln
Register the namespace in `ctx`.
