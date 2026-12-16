# Check when a forecast existed

Git commit times are self-settable, so they prove nothing alone. The proof is
an OpenTimestamps file for a commit. Every commit contains the ID of the one
before it, so a proof of one commit also covers everything committed earlier.

1. Find the commit that added a forecast file:
   `git log --diff-filter=A --format="%H %cI" -- reports/forecast/<date>/<HH>_h24.parquet`
2. Look for `proofs/mirror/<commit>.sha.ots`. If that commit has none, use the
   next later commit that has one.
3. Install the open-source client: `pip install opentimestamps-client`
4. Run `ots info proofs/mirror/<commit>.sha.ots`. It names a Bitcoin block.
5. Look that block up on any public explorer, such as mempool.space. The
   commit, and everything before it, existed no later than that block.

`proofs/mirror/<commit>.sha` is a text file holding the commit ID, and it is
what was stamped. If the output names no block yet, the proof is still pending;
this normally takes a few hours. `ots upgrade` fetches the confirmation. With
your own Bitcoin node, `ots verify` does the whole check.

Compare the block's time with the target hour: the forecast was made in advance
only if the block is earlier.
