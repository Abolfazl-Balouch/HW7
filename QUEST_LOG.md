# HW7 Quest Log
Due: Wed 9 Dec, 13:00

- [x] M1 The photon's missing polarization
- [x] M2 An electron in motion
- [x] M3 The current test
- [x] M4 Boss: why g = 2

XP: (copy your total from your companion's last log) | Level: (copy) | Badges: (only the ones your companion awarded)

## Final status
All four missions are finished in HW7.nb. The notebook runs from top to bottom after Quit Kernel and Evaluate Notebook, and the Scoreboard at the end lists every check.

## Mistakes found and fixed (kept on purpose)
- M1: the Ward condition p^mu M_mu = 0 was only printed, not tested. It is now tested as m -> 0.
- M2: the spinor code was written twice. It is now one function, uSpinor.
- M3: the explanation of which coupling is gauge invariant had no computation behind it. A symbolic gauge-transformation check was added.
- M4: the spin term was typed in by hand and g was computed from it (circular). It is now derived from the squared Dirac equation. The orbital term is now obtained by expanding (p - eA)^2.
- M4: the sign of the sigma F term (minus) is now confirmed symbolically.
- M4: A in (p - eA)^2 means the lower components A_i. This is stated in the notebook.

## Boss battle
Explanation of g = 2 is at the end of HW7.nb (5 sentences). Spin 1/2 enters through sigma^{mu nu}, whose spatial part is Sigma = 2S.

Open question: none
Next task: upload HW7.nb and QUEST_LOG.md to the HW7 repository on GitHub before 13:00
