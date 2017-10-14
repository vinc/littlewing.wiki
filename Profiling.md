    $ cargo bench --no-run
    $ perf record -g ./target/debug/littlewing
    $ perf script | stackcollapse-perf | rust-unmangle | flamegraph > flame.svg