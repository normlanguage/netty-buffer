# netty.buffer Skill

Use this skill to work with Norm module `netty.buffer` version 4. Use only declarations listed below.

## `netty.buffer.buffer`

Source: `buffer/ByteBuf.norm`

### `ByteBuf`

```norm
class ByteBuf implements ReferenceCounted, Comparable<ByteBuf>, ByteBufConvertible
```

#### `ByteBuf`

```norm
ByteBuf(__JarBindingToken token)
```

Parameters:

- `token`: `__JarBindingToken`

## `netty.buffer.buffer`

Source: `buffer/ByteBufConvertible.norm`

### `ByteBufConvertible`

```norm
interface ByteBufConvertible
```

## `netty.buffer.util`

Source: `util/ReferenceCounted.norm`

### `ReferenceCounted`

```norm
interface ReferenceCounted
```

## netty.buffer.buffer

Source: buffer/ByteBufUtil.norm

### byteBufUtilGetBytes

JavaByteArray? byteBufUtilGetBytes(ByteBuf? arg0)

Copies the readable bytes. The buffer's reader index stays unchanged, and the returned array can outlive the source buffer.

## netty.buffer

Source: JavaArrays.norm

### JavaByteArray

This Java primitive byte array binding exposes size(), get(index), and set(index, value). javaByteArrayNew(size) allocates a new array.
