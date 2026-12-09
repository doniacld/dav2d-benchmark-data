# dav2d benchmark data

Four short 1080p AV2 clips for benchmarking the [dav2d](https://code.videolan.org/videolan/dav2d) decoder with [CodSpeed](https://codspeed.io). I made them for my CodSpeed Xmas Challenge tutorial so readers can run its benchmarks on the same inputs.

These clips are not the official [`dav2d-test-data`](https://code.videolan.org/videolan/dav2d-test-data) conformance suite, and they are not the challenge's private test videos. Use them to find hotspots and check that your output is unchanged, not to predict a challenge score.

## Contents

| File | Source | Frames | Type |
|---|---|---:|---|
| `sintel-8bit.obu` | *Sintel* trailer, frames 600–632 | 33 | 8-bit, inter |
| `sintel-10bit.obu` | *Sintel* trailer, frames 600–632 | 33 | 10-bit, inter |
| `ed-intra.obu` | *Elephants Dream*, frames 1000–1007 | 8 | 8-bit, intra only |
| `ed-fg.obu` | *Elephants Dream*, frames 12000–12016 | 17 | 8-bit, film grain |

All clips are 1920×1080, 4:2:0, raw OBU streams, about 700 KB in total. Frame numbers are 0-based offsets into the source files.

- `SHA256SUMS`: checksums of the four clips.
- `md5.tsv`: the MD5 of each clip's decoded output, with film grain applied.
- `codspeed.yml`: the two benchmarks from the tutorial (`ed-fg.obu` and `sintel-8bit.obu`). Add entries for the other clips if you need them.

## Usage

Clone the repository into a dav2d checkout as `bench-data/`, check the clips and build dav2d:

```bash
git clone https://code.videolan.org/videolan/dav2d.git
cd dav2d
git checkout e0d6911        # the Xmas Challenge baseline
git clone https://github.com/doniacld/dav2d-benchmark-data.git bench-data
(cd bench-data && shasum -a 256 -c SHA256SUMS)   # on Linux: sha256sum -c SHA256SUMS

meson setup build --buildtype release -Denable_tests=false -Ddebug=true
ninja -C build tools/dav2d
```

Run the benchmarks with the [CodSpeed CLI](https://codspeed.io/docs/cli):

```bash
cp bench-data/codspeed.yml .
codspeed run -m walltime
```

To check that a modified decoder still produces identical output, compare its MD5 with `md5.tsv`. Pass `--filmgrain 1`, because the md5 muxer disables film grain by default:

```bash
./build/tools/dav2d -q --filmgrain 1 -i bench-data/ed-fg.obu -o /tmp/ed-fg.md5 && cat /tmp/ed-fg.md5
# 4800413ea0fbaa4a7bac1b02237bd53e
```

If you're entering the Xmas Challenge, keep `bench-data/` and `codspeed.yml` out of your submission.

## How the clips were made

- **Sources:** 1080p24 Y4M files from [Xiph.org test media](https://media.xiph.org/video/derf/): `sintel_trailer_2k_1080p24.y4m` and `elephants_dream_1080p24.y4m`. The 10-bit source was converted from the 8-bit Sintel frames with `ffmpeg -pix_fmt yuv420p10le`.
- **Encoder:** AVM reference encoder at [`14f43e4c`](https://github.com/AOMediaCodec/avm/commit/14f43e4cd8e1dcfcbb709bcf6e08001a5f188845).

```bash
COMMON="--obu --end-usage=q --threads=6 --row-mt=1 --cpu-used=6 --qp=170"

avmenc $COMMON --lag-in-frames=35 --auto-alt-ref=1 --kf-max-dist=999 --limit=33 \
  -o sintel-8bit.obu sintel_600-632.y4m
avmenc $COMMON --lag-in-frames=35 --auto-alt-ref=1 --kf-max-dist=999 --limit=33 \
  --bit-depth=10 --input-bit-depth=10 -o sintel-10bit.obu sintel_600-632_10bit.y4m
avmenc $COMMON --kf-max-dist=0 --lag-in-frames=0 --limit=8 \
  -o ed-intra.obu ed_1000-1007.y4m
avmenc $COMMON --lag-in-frames=35 --auto-alt-ref=1 --kf-max-dist=999 --film-grain-test=1 --limit=17 \
  -o ed-fg.obu ed_12000-12016.y4m
```

The film grain comes from AVM's built-in test vector 1 (`--film-grain-test=1`); it isn't estimated from the source. The decoded MD5s match AVM's reference decoder, `avmdec`. I haven't checked whether re-encoding produces byte-identical files, and the slowest clip took about 15 hours to encode, so use the files and checksums here rather than re-encoding.

## Attribution and licence

The clips are short excerpts of two Blender Foundation open movies, re-encoded to AV2. They are distributed under the original licences:

- ***Sintel*** (trailer): © copyright Blender Foundation | [durian.blender.org](https://durian.blender.org). [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
- ***Elephants Dream***: (c) copyright 2006, Blender Foundation / Netherlands Media Art Institute / [www.elephantsdream.org](https://www.elephantsdream.org). [CC BY 2.5](https://creativecommons.org/licenses/by/2.5/).

This repository is not endorsed by the Blender Foundation or the dav2d project.
