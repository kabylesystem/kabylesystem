# replay

replay runs the same recorded request against two versions of a service and compares what comes back.

<p align="center"><picture><source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/kabylesystem/kabylesystem/main/assets/runs/samecall.webp"><img width="640" src="../assets/runs/samecall.png" alt="the checkout demo showing the regression and its fix"></picture></p>

in this example, a 10% discount should apply to a $100 cart. the new code discounts only the first $60 item. both versions accept the order, but the customer pays $4 more.

[try the checkout demo](https://samecall.vercel.app/#demo) · [back to the gallery](https://github.com/kabylesystem)
