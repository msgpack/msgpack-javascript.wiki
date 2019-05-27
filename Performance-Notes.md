# Why not do it?

### Table Dispatching in Decoding

Tried it, but slow:

<details><summary>patch</summary>

```patch
commit 6757dd529c56ca988ee139e328e434a17d3c9861
Author: FUJI Goro (gfx) <gfuji@cpan.org>
Date:   Fri May 3 16:05:01 2019 +0900

    WIP: table dispatch

diff --git a/src/Decoder.ts b/src/Decoder.ts
index 0aeacda..9ecf109 100644
--- a/src/Decoder.ts
+++ b/src/Decoder.ts
@@ -1,159 +1,292 @@
 import { prettyByte } from "./utils/prettyByte";
 import { ExtensionCodecType } from "./ExtensionCodec";
 import { decodeInt64 } from "./utils/int";
-import { ensureUint8Array } from "./utils/typedArrays";
+
+type DecoderMethodType = (this: Decoder, type: number) => unknown;
 
 export class Decoder {
+  static readonly decoderByType: ReadonlyArray<DecoderMethodType> = (function initializeDecoderByType() {
+    const map: Array<DecoderMethodType> = [];
+
+    for (let t = 0; t < 0x80; t++) {
+      map[t] = Decoder.prototype.decodePositiveFixint;
+    }
+    for (let t = 0x80; t < 0x90; t++) {
+      map[t] = Decoder.prototype.decodeFixmap;
+    }
+    for (let t = 0x90; t < 0xa0; t++) {
+      map[t] = Decoder.prototype.decodeFixarray;
+    }
+    for (let t = 0xa0; t < 0xc0; t++) {
+      map[t] = Decoder.prototype.decodeFixstr;
+    }
+    map[0xc0] = Decoder.prototype.decodeNil;
+    map[0xc1] = Decoder.prototype.decodeNeverUsed;
+    map[0xc2] = Decoder.prototype.decodeFalse;
+    map[0xc3] = Decoder.prototype.decodeTrue;
+    map[0xc4] = Decoder.prototype.decodeBin8;
+    map[0xc5] = Decoder.prototype.decodeBin16;
+    map[0xc6] = Decoder.prototype.decodeBin32;
+    map[0xc7] = Decoder.prototype.decodeExt8;
+    map[0xc8] = Decoder.prototype.decodeExt16;
+    map[0xc9] = Decoder.prototype.decodeExt32;
+    map[0xca] = Decoder.prototype.decodeFloat32;
+    map[0xcb] = Decoder.prototype.decodeFloat64;
+    map[0xcc] = Decoder.prototype.decodeUint8;
+    map[0xcd] = Decoder.prototype.decodeUint16;
+    map[0xce] = Decoder.prototype.decodeUint32;
+    map[0xcf] = Decoder.prototype.decodeUint64;
+    map[0xd0] = Decoder.prototype.decodeInt8;
+    map[0xd1] = Decoder.prototype.decodeInt16;
+    map[0xd2] = Decoder.prototype.decodeInt32;
+    map[0xd3] = Decoder.prototype.decodeInt64;
+    map[0xd4] = Decoder.prototype.decodeFixext1;
+    map[0xd5] = Decoder.prototype.decodeFixext2;
+    map[0xd6] = Decoder.prototype.decodeFixext4;
+    map[0xd7] = Decoder.prototype.decodeFixext8;
+    map[0xd8] = Decoder.prototype.decodeFixext16;
+    map[0xd9] = Decoder.prototype.decodeStr8;
+    map[0xda] = Decoder.prototype.decodeStr16;
+    map[0xdb] = Decoder.prototype.decodeStr32;
+    map[0xdc] = Decoder.prototype.decodeArray16;
+    map[0xdd] = Decoder.prototype.decodeArray32;
+    map[0xde] = Decoder.prototype.decodeMap16;
+    map[0xdf] = Decoder.prototype.decodeMap32;
+    for (let t = 0xe0; t < 0x100; t++) {
+      map[t] = Decoder.prototype.decodeNegativeFixint;
+    }
+
+    return map;
+  })();
+
   pos = 0;
   constructor(readonly view: DataView, readonly extensionCodec: ExtensionCodecType) {}
 
+
   decode() {
-    const type = this.nextU8();
-    if (type >= 0xe0) {
-      // negative fixint (111x xxxx) 0xe0 - 0xff
-      return type - 0x100;
-    } else if (type < 0xc0) {
-      if (type < 0x80) {
-        // positive fixint (0xxx xxxx) 0x00 - 0x7f
-        return type;
-      } else if (type < 0x90) {
-        // fixmap (1000 xxxx) 0x80 - 0x8f
-        const size = type - 0x80;
-        return this.decodeMap(size);
-      } else if (type < 0xa0) {
-        // fixarray (1001 xxxx) 0x90 - 0x9f
-        const size = type - 0x90;
-        return this.decodeArray(size);
-      } else {
-        // fixstr (101x xxxx) 0xa0 - 0xbf
-        const length = type - 0xa0;
-        return this.decodeUtf8String(length);
-      }
-    }
-    if (type === 0xc0) {
-      // nil
-      return null;
-    } else if (type === 0xc2) {
-      // false
-      return false;
-    } else if (type === 0xc3) {
-      // true
-      return true;
-    } else if (type === 0xc4) {
-      // bin 8
-      const size = this.nextU8();
-      return this.decodeBinary(size);
-    } else if (type === 0xc5) {
-      // bin 16
-      const size = this.nextU16();
-      return this.decodeBinary(size);
-    } else if (type === 0xc6) {
-      // bin 32
-      const size = this.nextU32();
-      return this.decodeBinary(size);
-    } else if (type === 0xc7) {
-      // ext 8
-      const size = this.nextU8();
-      return this.decodeExtension(size);
-    } else if (type === 0xc8) {
-      // ext 16
-      const size = this.nextU16();
-      return this.decodeExtension(size);
-    } else if (type === 0xc9) {
-      // ext 32
-      const size = this.nextU32();
-      return this.decodeExtension(size);
-    } else if (type === 0xca) {
-      // float 32
-      return this.nextFloat32();
-    } else if (type === 0xcb) {
-      // float 64
-      return this.nextFloat64();
-    } else if (type === 0xcc) {
-      // uint 8
-      return this.nextU8();
-    } else if (type === 0xcd) {
-      // uint 16
-      return this.nextU16();
-    } else if (type === 0xce) {
-      // uint 32
-      return this.nextU32();
-    } else if (type === 0xcf) {
-      // uint 64
-      return this.nextU64();
-    } else if (type === 0xd0) {
-      // int 8
-      return this.nextI8();
-    } else if (type === 0xd1) {
-      // int 16
-      return this.nextI16();
-    } else if (type === 0xd2) {
-      // int 32
-      return this.nextI32();
-    } else if (type === 0xd3) {
-      // int 64
-      return this.nextI64();
-    } else if (type === 0xd4) {
-      // fixext 1
-      return this.decodeExtension(1);
-    } else if (type === 0xd5) {
-      // fixext 2
-      return this.decodeExtension(2);
-    } else if (type === 0xd6) {
-      // fixext 4
-      return this.decodeExtension(4);
-    } else if (type === 0xd7) {
-      // fixext 8
-      return this.decodeExtension(8);
-    } else if (type === 0xd8) {
-      // fixext 16
-      return this.decodeExtension(16);
-    } else if (type === 0xd9) {
-      // str 8
-      const length = this.nextU8();
-      return this.decodeUtf8String(length);
-    } else if (type === 0xda) {
-      // str 16
-      const length = this.nextU16();
-      return this.decodeUtf8String(length);
-    } else if (type === 0xdb) {
-      // str 32
-      const length = this.nextU32();
-      return this.decodeUtf8String(length);
-    } else if (type === 0xdc) {
-      // array 16
-      const size = this.nextU16();
-      return this.decodeArray(size);
-    } else if (type === 0xdd) {
-      // array 32
-      const size = this.nextU32();
-      return this.decodeArray(size);
-    } else if (type === 0xde) {
-      // map 16
-      const size = this.nextU16();
-      return this.decodeMap(size);
-    } else if (type === 0xdf) {
-      // map 32
-      const size = this.nextU32();
-      return this.decodeMap(size);
-    } else if (type === 0xc7) {
-      // ext 8
-    } else {
-      throw new Error(`Unrecognized type byte: ${prettyByte(type)}`);
-    }
+    const type = this.readU8();
+    return Decoder.decoderByType[type].call(this, type);
+  }
+
+  // positive fixint (0xxx xxxx) 0x00-0x7f
+  decodePositiveFixint(type: number) {
+    return type;
+  }
+
+  // fixmap (1000 xxxx) 0x80-0x8f
+  decodeFixmap(type: number) {
+    const size = type - 0x80;
+    return this.readMap(size);
+  }
+
+  // fixarray (1001 xxxx) 0x90-0x9f
+  decodeFixarray(type: number) {
+    const size = type - 0x90;
+    return this.readArray(size);
+  }
+
+  // fixstr (101x xxxx) 0xa0-0xbf
+  decodeFixstr(type: number) {
+    const length = type - 0xa0;
+    return this.readUtf8String(length);
+  }
+
+  // nil (0xc0)
+  decodeNil() {
+    return null;
+  }
+
+  // never used (0xc1)
+  decodeNeverUsed(type: number) {
+    throw new Error(`Unrecognized type byte (${prettyByte(type)}) shown at ${this.pos}`);
+  }
+
+  // false (0xc2)
+  decodeFalse() {
+    return false;
+  }
+
+  // true (0xc3)
+  decodeTrue() {
+    return true;
+  }
+
+  // bin 8 (0xc4)
+  decodeBin8() {
+    const size = this.readU8();
+    return this.readBinary(size);
+  }
+
+  // bin 16 (0xc5)
+  decodeBin16() {
+    const size = this.readU16();
+    return this.readBinary(size);
+  }
+
+  // bin 32 (0xc6)
+  decodeBin32() {
+    const size = this.readU32();
+    return this.readBinary(size);
+  }
+
+  // ext 8 (0xc7)
+  decodeExt8() {
+    const size = this.readU8();
+    return this.readExtension(size);
+  }
+
+  // ext 16 (0xc8)
+  decodeExt16() {
+    const size = this.readU16();
+    return this.readExtension(size);
+  }
+  // ext 32 (0xc9)
+  decodeExt32() {
+    const size = this.readU32();
+    return this.readExtension(size);
+  }
+
+  // float 32 (0xca)
+  decodeFloat32() {
+    return this.readF32();
+  }
+
+  // float 64 (0xcb)
+  decodeFloat64() {
+    return this.readF64();
+  }
+
+  // uint 8 (0xcc)
+  decodeUint8() {
+    return this.readU8();
+  }
+
+  // uint 16 (0xcd)
+  decodeUint16() {
+    return this.readU16();
+  }
+
+  // uint 32 (0xce)
+  decodeUint32() {
+    return this.readU32();
+  }
+
+  // uint 64 (0xcf)
+  decodeUint64() {
+    return this.readU64();
+  }
+
+  // int 8 (0xd0)
+  decodeInt8() {
+    return this.readI8();
+  }
+
+  // int 16 (0xd1)
+  decodeInt16() {
+    return this.readI16();
+  }
+
+  // int 32 (0xd2)
+  decodeInt32() {
+    return this.readI32();
+  }
+
+  // int 64 (0xd3)
+  decodeInt64() {
+    const b1 = this.readU8();
+    const b2 = this.readU8();
+    const b3 = this.readU8();
+    const b4 = this.readU8();
+    const b5 = this.readU8();
+    const b6 = this.readU8();
+    const b7 = this.readU8();
+    const b8 = this.readU8();
+    return decodeInt64(b1, b2, b3, b4, b5, b6, b7, b8);
+  }
+
+  // fixext 1 (0xd4)
+  decodeFixext1() {
+    return this.readExtension(1);
+  }
+
+  // fixext 2 (0xd5)
+  decodeFixext2() {
+    return this.readExtension(2);
+  }
+
+  // fixext 4 (0xd6)
+  decodeFixext4() {
+    return this.readExtension(4);
+  }
+
+  // fixext 8 (0xd7)
+  decodeFixext8() {
+    return this.readExtension(8);
+  }
+
+  // fixext 16 (0xd8)
+  decodeFixext16() {
+    return this.readExtension(16);
+  }
+
+  // str 8 (0xd9)
+  decodeStr8() {
+    const byteLength = this.readU8();
+    return this.readUtf8String(byteLength);
+  }
+
+  // str 16 (0xda)
+  decodeStr16() {
+    const byteLength = this.readU16();
+    return this.readUtf8String(byteLength);
+  }
+
+  // str 32 (0xdb)
+  decodeStr32() {
+    const byteLength = this.readU32();
+    return this.readUtf8String(byteLength);
+  }
+
+  // array 16 (0xdc)
+  decodeArray16() {
+    const byteLength = this.readU16();
+    return this.readArray(byteLength);
+  }
+
+  // array 32 (0xdd)
+  decodeArray32() {
+    const byteLength = this.readU32();
+    return this.readArray(byteLength);
+  }
+
+  // map 16 (0xde)
+  decodeMap16() {
+    const byteLength = this.readU16();
+    return this.readMap(byteLength);
+  }
+
+  // map 32 (0xdf)
+  decodeMap32() {
+    const byteLength = this.readU32();
+    return this.readMap(byteLength);
+  }
+
+  // negative fixint (111x xxxx) 0xe0-0xff
+  decodeNegativeFixint(type: number) {
+    return type - 0x100;
   }
 
-  decodeBinary(size: number): Uint8Array {
-    const start = this.pos;
+  readBinary(size: number): Uint8Array {
+    const start = this.view.byteOffset + this.pos;
     this.pos += size;
-    return new Uint8Array(this.view.buffer, this.view.byteOffset, this.view.byteLength).subarray(start, start + size);
+    return new Uint8Array(this.view.buffer, start, size);
   }
 
-  decodeUtf8String(length: number): string {
+  readUtf8String(length: number): string {
     const out: Array<number> = [];
     const end = this.pos + length;
     while (this.pos < end) {
-      const byte1 = this.nextU8();
+      const byte1 = this.readU8();
       if (byte1 == null) {
         throw new Error(`Invalid null at ${this.pos} in decoding ${length} bytes of buffer`);
       }
@@ -162,18 +295,18 @@ export class Decoder {
         out.push(byte1);
       } else if ((byte1 & 0xe0) === 0xc0) {
         // 2 bytes
-        const byte2 = this.nextU8() & 0x3f;
+        const byte2 = this.readU8() & 0x3f;
         out.push(((byte1 & 0x1f) << 6) | byte2);
       } else if ((byte1 & 0xf0) === 0xe0) {
         // 3 bytes
-        const byte2 = this.nextU8() & 0x3f;
-        const byte3 = this.nextU8() & 0x3f;
+        const byte2 = this.readU8() & 0x3f;
+        const byte3 = this.readU8() & 0x3f;
         out.push(((byte1 & 0x1f) << 12) | (byte2 << 6) | byte3);
       } else if ((byte1 & 0xf8) === 0xf0) {
         // 4 bytes
-        const byte2 = this.nextU8() & 0x3f;
-        const byte3 = this.nextU8() & 0x3f;
-        const byte4 = this.nextU8() & 0x3f;
+        const byte2 = this.readU8() & 0x3f;
+        const byte3 = this.readU8() & 0x3f;
+        const byte4 = this.readU8() & 0x3f;
         let codepoint = ((byte1 & 0x07) << 0x12) | (byte2 << 0x0c) | (byte3 << 0x06) | byte4;
         if (codepoint > 0xffff) {
           codepoint -= 0x10000;
@@ -188,7 +321,7 @@ export class Decoder {
     return String.fromCharCode(...out);
   }
 
-  decodeMap(size: number): Record<string, any> {
+  readMap(size: number): Record<string, any> {
     const result: Record<string, any> = {};
     for (let i = 0; i < size; i++) {
       const key = this.decode();
@@ -201,7 +334,7 @@ export class Decoder {
     return result;
   }
 
-  decodeArray(size: number): Array<any> {
+  readArray(size: number): Array<any> {
     const result = new Array<any>(size);
     for (let i = 0; i < size; i++) {
       result[i] = this.decode();
@@ -209,72 +342,72 @@ export class Decoder {
     return result;
   }
 
-  decodeExtension(size: number) {
-    const extType = this.nextI8();
+  readExtension(size: number) {
+    const extType = this.readI8();
     const data = new Array<number>(size);
     for (let i = 0; i < size; i++) {
-      data[i] = this.nextU8();
+      data[i] = this.readU8();
     }
     return this.extensionCodec.decode(data, extType);
   }
 
-  nextU8(): number {
+  readU8(): number {
     return this.view.getUint8(this.pos++);
   }
 
-  nextI8(): number {
+  readI8(): number {
     return this.view.getInt8(this.pos++);
   }
 
-  nextU16(): number {
+  readU16(): number {
     const pos = this.pos;
     this.pos += 2;
     return this.view.getUint16(pos);
   }
 
-  nextI16(): number {
+  readI16(): number {
     const pos = this.pos;
     this.pos += 2;
     return this.view.getInt16(pos);
   }
 
-  nextU32(): number {
+  readU32(): number {
     const pos = this.pos;
     this.pos += 4;
     return this.view.getUint32(pos);
   }
 
-  nextI32(): number {
+  readI32(): number {
     const pos = this.pos;
     this.pos += 4;
     return this.view.getInt32(pos);
   }
 
-  nextU64(): number {
-    const high = this.nextU32();
-    const low = this.nextU32();
+  readU64(): number {
+    const high = this.readU32();
+    const low = this.readU32();
     return high * 0x100000000 + low;
   }
 
   nextI64(): number {
-    const b1 = this.nextU8();
-    const b2 = this.nextU8();
-    const b3 = this.nextU8();
-    const b4 = this.nextU8();
-    const b5 = this.nextU8();
-    const b6 = this.nextU8();
-    const b7 = this.nextU8();
-    const b8 = this.nextU8();
+    const b1 = this.readU8();
+    const b2 = this.readU8();
+    const b3 = this.readU8();
+    const b4 = this.readU8();
+    const b5 = this.readU8();
+    const b6 = this.readU8();
+    const b7 = this.readU8();
+    const b8 = this.readU8();
     return decodeInt64(b1, b2, b3, b4, b5, b6, b7, b8);
   }
 
-  nextFloat32() {
+  readF32() {
     const pos = this.pos;
     this.pos += 4;
     return this.view.getFloat32(pos);
   }
 
-  nextFloat64() {
+  readF64() {
     const pos = this.pos;
     this.pos += 8;
     return this.view.getFloat64(pos);
```
</details>

## Ordering / optimizing type checking in Decoding

Tried it, but resulted in the same performance.

<details><summary>patch</summary>

```patch
diff --git a/src/Decoder.ts b/src/Decoder.ts
index 84c4caa..5da9a08 100644
--- a/src/Decoder.ts
+++ b/src/Decoder.ts
@@ -186,36 +186,41 @@ export class Decoder {
       } else if (headByte === 0xc3) {
         // true
         object = true;
-      } else if (headByte === 0xca) {
-        // float 32
-        object = this.readF32();
-      } else if (headByte === 0xcb) {
-        // float 64
-        object = this.readF64();
-      } else if (headByte === 0xcc) {
-        // uint 8
-        object = this.readU8();
-      } else if (headByte === 0xcd) {
-        // uint 16
-        object = this.readU16();
-      } else if (headByte === 0xce) {
-        // uint 32
-        object = this.readU32();
-      } else if (headByte === 0xcf) {
-        // uint 64
-        object = this.readU64();
-      } else if (headByte === 0xd0) {
-        // int 8
-        object = this.readI8();
-      } else if (headByte === 0xd1) {
-        // int 16
-        object = this.readI16();
-      } else if (headByte === 0xd2) {
-        // int 32
-        object = this.readI32();
-      } else if (headByte === 0xd3) {
-        // int 64
-        object = this.readI64();
+      } else if (headByte >= 0xca && headByte <= 0xd3) {
+        // float 32 8 (0xca) - int 64 (0xd3) are sequenctial
+        if (headByte === 0xca) {
+          // float 32
+          object = this.readF32();
+        } else if (headByte === 0xcb) {
+          // float 64
+          object = this.readF64();
+        } else if (headByte === 0xcc) {
+          // uint 8
+          object = this.readU8();
+        } else if (headByte === 0xcd) {
+          // uint 16
+          object = this.readU16();
+        } else if (headByte === 0xce) {
+          // uint 32
+          object = this.readU32();
+        } else if (headByte === 0xcf) {
+          // uint 64
+          object = this.readU64();
+        } else if (headByte === 0xd0) {
+          // int 8
+          object = this.readI8();
+        } else if (headByte === 0xd1) {
+          // int 16
+          object = this.readI16();
+        } else if (headByte === 0xd2) {
+          // int 32
+          object = this.readI32();
+        } else if (headByte === 0xd3) {
+          // int 64
+          object = this.readI64();
+        } else {
+          throw new Error("never reached");
+        }
       } else if (headByte === 0xd9) {
         // str 8
         const byteLength = this.lookU8();
```
</details>