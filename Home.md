# Building

You should follow the [upstream build instructions for lldb](https://lldb.llvm.org/build.html).  However, I have only built the Rust-enabled version of lldb using specific versions of LLVM and clang.  Note that the LLVM version in use is the one from rust-llvm's "rust-llvm-release-8-0-0-v2" branch.

```
$ git rev-parse HEAD
b5a1af6e46b81490a7bc9de6901028a6f9c8ab44
$ cd tools/clang/
$ git rev-parse HEAD
032312dd0140a7074c9b89d305fe44eb0e44e407
```

Be sure to use the `rust-release-80-v2` branch.  That is where all development is done.

# Pull Requests

Pull requests are gratefully accepted.  Be sure to use the `rust` branch.  Please include a test case if possible.

# Features

On the whole the new plugin doesn't offer a lot beyond the status quo ante.  Instead, its main benefit is that it unblocks future improvements to Rust debuginfo.

However, the Rust plugin does have a better understanding of Rust debuginfo than the previous approach of using the C++ plugin.  In particular, Rust `enum` types are directly understood, and `print` will show the active variant.

Also, the expression parser now uses Rust syntax.

# Upstreaming

See [this message](http://lists.llvm.org/pipermail/lldb-dev/2018-January/013213.html) for some information on how LLDB expects upstreaming to occur.  At some point I hope to push this work upstream, but given this message I don't expect it to be any time soon.
