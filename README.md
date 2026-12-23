# avif-vista-dll

[English](#english) | [日本語](#japanese)

---

<a id="english"></a>
## English

Lightweight, standalone AVIF image decoding DLLs (`avif_vista32.dll` / `avif_vista64.dll`) built for **Windows Vista (32-bit / x86 and 64-bit / x64)**.  
They decode in-memory AVIF binary data directly into **32-bit PARGB (Premultiplied Alpha BGRA)** pixel arrays ready for fast rendering in GDI+, WPF, and legacy Windows applications.

### Key Features
* **Windows Vista (32-bit / 64-bit) Compatible**: Built targeting `_WIN32_WINNT 0x0600`.
  * **32-bit (x86 / `avif_vista32.dll`)**: Compiled with `-march=pentium4` (SSE2+).
  * **64-bit (x64 / `avif_vista64.dll`)**: Compiled with `-mtune=generic` (x86_64).
  * Avoids Windows 7+ APIs (`GetThreadGroupAffinity`, etc.) and runs single-threaded (`maxThreads = 1`) for reliable operation on legacy systems.
* **Zero External Runtime Dependencies**: Statically links `libavif` (v1.2.1), `libaom` (v3.11.0), and MinGW runtimes into a single standalone DLL.
* **Direct Memory Input**: Accepts raw byte buffers instead of file paths, allowing decoding directly from memory or archives (ZIP/7z) without temporary files.
* **Optimized for Rendering (PARGB)**: Outputs 8-bit premultiplied BGRA without stride padding, ideal for `PixelFormat32bppPARGB` in GDI+ or `AlphaBlend`.
* **Safe Memory Management**: Enforces a maximum resolution limit (`16384 × 16384`), checks for integer overflow, skips Exif/XMP metadata, and provides `FreeImageBuffer` to prevent cross-CRT heap corruption.

### Exported Functions (`__stdcall`, undecorated)

```c
int __stdcall DecodeAvifToPARGB(
    const unsigned char* data,
    size_t size,
    unsigned char** outBgra,
    int* outWidth,
    int* outHeight
);

void __stdcall FreeImageBuffer(unsigned char* buf);
```

*(On 32-bit builds, names are exported undecorated via `--kill-at`. On 64-bit builds, names are undecorated by ABI convention.)*

* **`DecodeAvifToPARGB`**: Decodes `data` of `size` bytes. On success, sets `outBgra`, `outWidth`, `outHeight` and returns `1` (`0` on failure). Always release `outBgra` using `FreeImageBuffer`.
* **`FreeImageBuffer`**: Frees the pixel buffer allocated by `DecodeAvifToPARGB`.

### C# Usage Example (.NET Framework 3.5+)

```csharp
// For 32-bit process: use "avif_vista32.dll"
// For 64-bit process: use "avif_vista64.dll"
[DllImport("avif_vista32.dll", CallingConvention = CallingConvention.StdCall)]
private static extern int DecodeAvifToPARGB(
    byte[] data, UIntPtr size, out IntPtr outBgra, out int outWidth, out int outHeight);

[DllImport("avif_vista32.dll", CallingConvention = CallingConvention.StdCall)]
private static extern void FreeImageBuffer(IntPtr buf);
```

*(See the [Japanese section](#japanese) below for a complete `Bitmap` conversion example.)*

### Download
Prebuilt binaries (`avif_vista32.dll` for x86 and `avif_vista64.dll` for x64) are available on the Releases page.

### License & Disclaimer
* Wrapper code (`avif_vista.c`): [MIT License](LICENSE).
* Statically linked libraries: [libavif](https://github.com/AOMediaCodec/libavif) (BSD 2-Clause) and [libaom](https://aomedia.googlesource.com/aom) (BSD 2-Clause / AOM Patent License 1.0).
* **Disclaimer**: Provided "AS IS" without warranty of any kind.

---

<a id="japanese"></a>
## 日本語

**Windows Vista（32-bit / x86 および 64-bit / x64）** 環境で動作する、軽量・単体完結型の AVIF 画像デコード用 DLL（`avif_vista32.dll` / `avif_vista64.dll`）です。  
メモリ上の AVIF バイナリデータを、Windows の GDI+ / WPF 等でそのまま高速描画できる **32-bit PARGB（乗算済みアルファ BGRA）** 形式のピクセル配列へデコードします。

### 主な特徴
* **Windows Vista (32-bit / 64-bit) 完全互換**: `_WIN32_WINNT 0x0600` をターゲットにビルドされています。
  * **32-bit 版 (`avif_vista32.dll`)**: `-march=pentium4`（SSE2 世代以降）。
  * **64-bit 版 (`avif_vista64.dll`)**: `-mtune=generic`（x86_64）。
  * Windows 7 以降専用の API（`GetThreadGroupAffinity` 等）に依存せず、シングルスレッド（`maxThreads = 1`）固定で安定動作します。
* **外部ランタイム不要（完全静的リンク）**: `libavif`（v1.2.1）および AV1 デコーダ `libaom`（v3.11.0）、各種 MinGW ランタイムをすべて静的リンクしているため、DLL 単体で動作します。
* **メモリ直接入力**: ファイルパスではなくメモリ上のバイト配列を受け取るため、ZIP / 7z 書庫内の画像やネットワークから取得したデータを一時ファイルなしでデコード可能です。
* **描画最適化（PARGB出力）**: 8-bit 乗算済みアルファの BGRA フォーマットで出力するため、GDI+（`PixelFormat32bppPARGB`）や `AlphaBlend` 等での透過描画にそのまま利用できます。
* **高速・省メモリ設計**: Exif / XMP メタデータのパースをスキップし、最大解像度制限（`16384 × 16384`）および乗算オーバーフローチェックを備えています。
* **安全なメモリ解放**: DLL 内部で確保したバッファを専用の解放関数（`FreeImageBuffer`）で破棄する設計により、呼び出し元とランタイム（CRT）が異なっていてもヒープ破損を防ぎます。

### エクスポート関数（API 仕様）
呼び出し規約はすべて `__stdcall` です（32-bit 版は `--kill-at` により装飾なし、64-bit 版は ABI 仕様上もともと装飾なしの関数名でエクスポートされます）。

* **`DecodeAvifToPARGB`**: メモリ上の AVIF データ（`data`, `size`）をデコードし、`outBgra`・`outWidth`・`outHeight` を出力します。成功時は `1`、失敗時は `0` を返します。使用後は必ず `FreeImageBuffer` で解放してください。
* **`FreeImageBuffer`**: `DecodeAvifToPARGB` で確保されたピクセルバッファを解放します。

### 利用例（C# / .NET Framework 3.5+）

```csharp
using System;
using System.Drawing;
using System.Drawing.Imaging;
using System.Runtime.InteropServices;

public static class AvifDecoder
{
    // 32-bit プロセスでは "avif_vista32.dll"、64-bit プロセスでは "avif_vista64.dll" を指定
    [DllImport("avif_vista32.dll", CallingConvention = CallingConvention.StdCall)]
    private static extern int DecodeAvifToPARGB(
        byte[] data, UIntPtr size, out IntPtr outBgra, out int outWidth, out int outHeight);

    [DllImport("avif_vista32.dll", CallingConvention = CallingConvention.StdCall)]
    private static extern void FreeImageBuffer(IntPtr buf);

    public static Bitmap Decode(byte[] avifBytes)
    {
        if (avifBytes == null || avifBytes.Length == 0) return null;
        IntPtr ptr;
        int width, height;
        if (DecodeAvifToPARGB(avifBytes, (UIntPtr)avifBytes.Length, out ptr, out width, out height) == 0 || ptr == IntPtr.Zero)
            return null;

        try
        {
            var bmp = new Bitmap(width, height, PixelFormat.Format32bppPArgb);
            var rect = new Rectangle(0, 0, width, height);
            BitmapData bmpData = bmp.LockBits(rect, ImageLockMode.WriteOnly, PixelFormat.Format32bppPArgb);
            try
            {
                int totalBytes = width * height * 4;
                byte[] buffer = new byte[totalBytes];
                Marshal.Copy(ptr, buffer, 0, totalBytes);
                Marshal.Copy(buffer, 0, bmpData.Scan0, totalBytes);
            }
            finally { bmp.UnlockBits(bmpData); }
            return bmp;
        }
        finally { FreeImageBuffer(ptr); }
    }
}
```

### ダウンロード
ビルド済みのバイナリ（x86 用 `avif_vista32.dll` および x64 用 `avif_vista64.dll`）は Releases ページからダウンロードできます。

### ライセンスと免責事項
* ラッパーソースコード（`avif_vista.c`）は [MIT License](LICENSE) のもとで公開されています。
* ビルド済みバイナリには [libavif](https://github.com/AOMediaCodec/libavif)（BSD 2-Clause）および [libaom](https://aomedia.googlesource.com/aom)（BSD 2-Clause / AOM Patent License 1.0）が静的リンクされています。
* **免責事項**: 本ソフトウェアは現状有姿（As-Is）で無保証にて提供されます。使用によって生じたいかなる損害についても作者は責任を負いません。
