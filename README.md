# imxrt-flexcan

A CAN driver for NXP's i.MX RT MCUs.

To build the driver, enable an `imxrt-ral` chip feature. For example,

```
cargo build --features=imxrt-ral/imxrt1062
```

If you're depending on this driver, enable similar features in your
dependency graph.

LICENSE: MIT OR Apache-2.0
