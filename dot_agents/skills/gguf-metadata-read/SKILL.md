---
name: gguf-metadata-read
description: "Read GGUF KV metadata (context_length, indexer/compress/quant keys) straight from a .gguf file, with no model load"
x-omp-provenance:
  generator: learn
  created: 2026-12-09T07:56:14.883Z
  updated: 2026-12-09T07:56:14.883Z
  sessions:
    - 01a2597f-199f-75ce-a70b-cb14c7be45a1
  projects:
    - /var/mnt/storage/ai
---

# Reading GGUF metadata without loading the model

Use when a claim about a model's context window, indexer budget, compress ratios, or quant has to be checked against the file itself, not a document.

## Layout
magic `GGUF`(4) | version u32 | n_tensors u64 | n_kv u64 | KV pairs. KV section starts at byte 24. Each pair: key (u64 length + UTF-8 bytes), type u32, value.

## Type table
0 i8, 1 u8, 2 i16, 3 u16, 4 i32, 5 u32, 6 f32, **7 BOOL = 1 byte**, 8 string (u64 length + bytes), 9 ARRAY (element type u32, count u64, then elements), **10/11/12 = UINT16/UINT32/FLOAT32 arrays** (count u64, then raw elements, no element-type field).

## Failure signatures
- A key name length above ~200 means you read `n_kv` as a length (n_tensors/n_kv swapped).
- Treating type 7 as u64 desyncs the stream: the next type reads as `327680`.
- Treating 10/11/12 as generic arrays raises `KeyError` on the element type.

## Minimal reader
```python
import struct
def gguf_kv(path, n_kv):
    f=open(path,'rb'); assert f.read(4)==b'GGUF'
    ver=struct.unpack('<I',f.read(4))[0]
    n_tensors=int.from_bytes(f.read(8),'little')
    f.seek(24)
    def ri(): return int.from_bytes(f.read(8),'little')
    def rd(t):
        if t in (0,1): return int.from_bytes(f.read(1),'little')
        if t in (2,3): return int.from_bytes(f.read(2),'little')
        if t in (4,5): return int.from_bytes(f.read(4),'little')
        if t==6: return struct.unpack('<f',f.read(4))[0]
        if t==7: return f.read(1)
        if t==8: return f.read(ri()).decode('utf-8','replace')
        if t==9:
            et=struct.unpack('<I',f.read(4))[0]; n=ri()
            return [rd(et) for _ in range(n)]
        if t in (10,11,12):
            n=ri(); sz={10:2,11:4,12:4}[t]; b=f.read(n*sz)
            fmt={10:'<H',11:'<I',12:'<f'}[t]
            return [struct.unpack(fmt,b[i*sz:i*sz+sz])[0] for i in range(n)]
        raise Exception(t)
    out={}
    for i in range(n_kv):
        n=ri()
        if n>200: break
        k=f.read(n).decode('utf-8','replace')
        out[k]=rd(struct.unpack('<I',f.read(4))[0])
    return out
```

`n_kv` is usually small (~70); read it from bytes 16-24.

## Split GGUFs
Shard 1 carries the metadata; later shards are tensor data. Read shard 1 only.

## Checks
Read a key you can verify against docs (`<arch>.context_length`, `general.architecture`) first; if the parse yields absurd integers for a small field, stop and re-check the header.
