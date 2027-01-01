# Transfer Task-averaged Natural Gradient for Efficient Many-task Optimization (TNG-NES)

> [!TIP]
> **Pure Python** · Run [TNG-SNES](https://github.com/intLyc/pyemt/blob/main/docs/implementations.md#tng-nes) in [pyemt](https://github.com/intLyc/pyemt) without MATLAB.

**Email: <int_lyc@cug.edu.cn>**

## Reference

```
@Article{Li2024TNG-NES,
  title      = {Transfer Task-averaged Natural Gradient for Efficient Many-task Optimization},
  author     = {Li, Yanchi and Gong, Wenyin and Gu, Qiong},
  journal    = {IEEE Transactions on Evolutionary Computation},
  year       = {2025},
  number     = {5},
  pages      = {1952-1965},
  volume     = {29},
  doi        = {10.1109/TEVC.2024.3459862},
}
```

## MATLAB setup

For MATLAB, copy the supplied algorithm files into the [TNG-NES directory](https://github.com/intLyc/MTO-Platform/tree/master/MTO/Algorithms/Multi-task/Many-task/TNG-NES) in [MToP](https://github.com/intLyc/MTO-Platform) and run `mto_setup`. The three variants use the problem’s initialization and boundary settings, including those for unbounded policy search.

[LSMaTSO Benchmark Suite](https://github.com/intLyc/MTO-Platform/tree/master/MTO/Problems/Multi-task/LSMaTSO)
