# xmr-stak-helper wiki!
This is the help you understand which Currency to select in the Helper and also to let you know of the selections xmr-stak itself has for which coins/algos that are available for use.
     Supported values:

## Main algorithms which depends on certain block versions:
     aeon7 (use this for Aeon's new PoW)
     bbscoin (automatic switch with block version 3 to cryptonight_v7)
     bittube (uses cryptonight_bittube2 algorithm)
     graft
     haven (automatic switch with block version 3 to cryptonight_haven)
     intense
     masari
     monero (use this to support Monero's Oct 2018 fork)
     qrl - Quantum Resistant Ledger
     ryo
     turtlecoin
 
## Native algorithms which not depends on any block versions:
 
     # 1MiB scratchpad memory
     cryptonight_lite
     cryptonight_lite_v7
     cryptonight_lite_v7_xor (algorithm used by ipbc)
     # 2MiB scratchpad memory
     cryptonight
     cryptonight_v7
     cryptonight_v8
     # 4MiB scratchpad memory
     cryptonight_bittube2
     cryptonight_haven
     cryptonight_heavy

this should help you get past any problems you may have coming to any decisions about what/which coin/algo you should use in `Currency`in the Helper.