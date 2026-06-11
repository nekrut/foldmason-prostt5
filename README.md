# foldmason-prostt5

An x86_64 (linux/amd64) **CPU** build of [FoldMason](https://github.com/steineggerlab/foldmason)
with **ProstT5 enabled**, so it can take plain **FASTA** input (sequences are converted
to 3Di on-the-fly by ProstT5) instead of requiring 3D structures.

The stock biocontainer `quay.io/biocontainers/foldmason:4.dd3c235` exposes
`--prostt5-model` but fails at runtime with:

```
Foldseek was compiled without ProstT5 support
```

because the upstream FoldMason `Dockerfile` does not pass `-DENABLE_PROSTT5=1`.
This image fixes that.

## Image

```
quay.io/nekrut/foldmason-prostt5:4.dd3c235-cpu
```

- Base commit: FoldMason `dd3c23500ce0893bc1b5f9b4a3e17c63796a5d0b` (`git describe` = `4-dd3c235`)
- Platform: `linux/amd64`
- Accelerator: CPU only (no CUDA / no GPU required)

> **Note on CPU dispatch.** The container ships two binaries and an entrypoint
> wrapper (`util/foldmason_wrapper.sh`) that picks one at runtime from
> `/proc/cpuinfo`:
> - `foldmason_avx2` — selected when the host CPU has **AVX2**. **This is the binary that has ProstT5.**
> - `foldmason_sse2` — fallback for non-AVX2 CPUs. ProstT5 is *not* available here:
>   foldseek's CMake force-disables ProstT5 for SSE2 builds
>   (`ProstT5 support requires at least SSE4.1, disabling ProstT5`).
>
> In practice every modern x86_64 compute node (including Galaxy workers) has
> AVX2, so ProstT5 is available. If you run on a CPU without AVX2, FASTA/ProstT5
> input will not work.

## The change

Only the two x86_64 CMake invocations in the upstream `Dockerfile` are modified
to add `-DENABLE_PROSTT5=1`. See [`patches/enable-prostt5.patch`](patches/enable-prostt5.patch):

```diff
-      cmake -DHAVE_SSE2=1 -DHAVE_MPI=0 -DHAVE_TESTS=0 -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=. ..; \
+      cmake -DHAVE_SSE2=1 -DENABLE_PROSTT5=1 -DHAVE_MPI=0 -DHAVE_TESTS=0 -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=. ..; \
...
-      cmake -DHAVE_AVX2=1 -DHAVE_MPI=0 -DHAVE_TESTS=0 -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=. ..; \
+      cmake -DHAVE_AVX2=1 -DENABLE_PROSTT5=1 -DHAVE_MPI=0 -DHAVE_TESTS=0 -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=. ..; \
```

(The `-DENABLE_PROSTT5=1` on the SSE2 line is kept for symmetry but is a no-op:
foldseek's CMake disables ProstT5 whenever `HAVE_SSE2` is set.)

## Build

```bash
git clone https://github.com/steineggerlab/foldmason.git
cd foldmason
git checkout dd3c235

# apply patches/enable-prostt5.patch from this repo, then:
docker build --platform linux/amd64 \
  --build-arg APP=foldmason \
  -t quay.io/nekrut/foldmason-prostt5:4.dd3c235-cpu .

docker push quay.io/nekrut/foldmason-prostt5:4.dd3c235-cpu
```

## Usage (FASTA + ProstT5)

ProstT5 weights are ~2.2 GB. Download them once with the bundled `databases`
workflow (writes `prostt5_weights/prostt5-f16.gguf`):

```bash
foldmason databases ProstT5 prostt5_weights tmp
```

Then run an MSA directly from FASTA:

```bash
foldmason easy-msa reps.fasta out tmp \
  --prostt5-model prostt5_weights \
  --threads 32 \
  --report-mode 0
```

Outputs: `out_aa.fa`, `out_3di.fa`, `out.nw`.

## Galaxy

Target UDT name: `anton-32-foldmason_align`.
