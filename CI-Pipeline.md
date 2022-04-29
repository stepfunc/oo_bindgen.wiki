The CI pipeline is executed on every commit on the `main` branch and on every PR. All the projects copy the CI pipeline from `oo_bindgen`, with some path changes and additional steps.

## Linting

The linting task checks if `rustfmt` was run and that no clippy warnings are present. It runs both on `stable` and `beta` (although currently we skip `beta` because of [this issue](https://github.com/rust-lang/rust-clippy/issues/8689)).

## Dependencies

This tasks use [`complicense`](https://github.com/stepfunc/complicense) to generate `dependencies.json` and `dependencies.txt`, listing all the dependencies license and checking that no unwanted licenses are introduced. The `dependencies.txt` is included in every package.

Note that `Cargo.lock` is now commited into each repositories.

## Test

All the Rust unit tests and integration tests are ran with both the `stable` and `beta` Rust, on Linux and Windows.

## Bindings

The next three tasks are used to generate the native binaries on every supported system. The goal of all of these tasks is to generate the DLL/.so files and upload them under the `ffi-modules` GitHub artifact that will be used by the packaging task to build the cross-platform packages.

### Linux

This task generates the Linux x64 (glibc based) native libraries. It also generates the doxygen-based documentation and uploads it to the `doc` artifact for C, C++ and .NET.

### Windows

This task generates the bindings for Windows x64 and x86. Note that no bindings tests are ran on x86, because the different solutions (e.g. the CMake and .csproj) do not handle the difference between 64-bit and 32-bit.

### MacOS

This task generates the bindings on MacOS x64 (Darwin). GitHub does not offer AArch64 (M1) machines yet, and cross-compiling didn't work out of the box, so we don't generate them.

### Linux AArch64

This task generates the AArch64 (ARMv8) Linux native binaries. It uses cross-compilation directly.

### Linux cross-compiling

This task generates the ARMv6 with and without hardware floating-point unit, and ARMv7 with hf. It uses the [cross](https://github.com/cross-rs/cross) tooling to properly run. Note that only C/C++ bindings are supported for these platforms.

## Guide

This generates the [docusaurus](https://docusaurus.io/) guide and uploads it in the `doc` artifact.

## Packaging

The packaging task waits for all the other tasks to create cross-platform packages for each languages. It downloads the previous artifacts in a directory and uses the `--package` flag of the `ci-script` to bundle everything together and upload the final result as artifacts.

## Release

This task is not present in `oo_bindgen`, but it is used by all the projects. It takes the generated artifacts and uploads them as a release.

- The documentation (guide + bindings documentation) is uploaded to the `stepfunc/docs` repository to be published by GitHub Pages. It uses a deploy key to upload it.
- The Java package is signed and uploaded to the [Sonatype OSS Index](https://ossindex.sonatype.org/). A PGP key and a password is used for this operation. Note that manual steps are also needed to publish the package to Maven Central. See the [Release Process](https://github.com/stepfunc/dnp3/wiki/Release-Process) for more details.
- The NuGet package is uploaded to the NuGet store. An API key is used for this. Note that it expires every year iirc.
- It creates a GitHub release draft with all the required artifacts. Note that writing the changelog and publishing that release is still a manual process.