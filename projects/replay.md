# replay

replay runs the same recorded request against two versions of a service and compares what comes back.

<p align="center"><picture><source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/kabylesystem/kabylesystem/main/assets/demos/replay.gif"><img width="640" src="../assets/demos/replay.png" alt="a checkout total changing from $90 to $94 after a code change"></picture></p>

in this example, a 10% discount should apply to a $100 cart. the new code discounts only the first $60 item. both versions accept the order, but the customer pays $4 more.

[back to the gallery](https://github.com/kabylesystem)
