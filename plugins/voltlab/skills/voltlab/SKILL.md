---
name: voltlab
description: Design and simulate power converters, evaluate EV motor operating points, size rack rails, compare switching grids and review CTUIL evidence with VoltLab on India Energy Atlas.
---

# VoltLab

Use the user's authorized Energy Atlas VoltLab connection for simulation. Discovery and the tour are public. Engineering tools require Analyst or above. Free accounts can view the public tour only. If the client does not list voltlab_examples, connect https://www.energymap.in/api/voltlab/mcp over Streamable HTTP. See https://www.energymap.in/voltlab.md for OAuth and API key setup. Never request credentials or session cookies in a prompt.

1. Identify topology, units, operating range and the quantity to check. Declare any illustrative defaults. Start with voltlab_examples and voltlab_drawing. Preserve paired switch timing, sensors, device orientation and feedback. Reject impossible duty ratios.
2. Call voltlab_simulate with exactly one preset or drawing. Request a channel and offset for a waveform window. Separate startup peak, mean, RMS, final value and ripple. Quote window, step, warnings and balance. Do not infer steady state from the last point.
3. Use voltlab_study with a refine experiment on the critical signal, then sweep load, component values or PI gains. Flag incomplete runs, repeated grids, undersampling and unsettled cycles. Never extrapolate past an unresolved event. Report sampled sensitivity separately from accuracy against independent evidence.
4. For data centres start with dc-48-12. For EV auxiliaries try ev-400-48. Use voltlab_motor with peak dq values for a PMSM voltage and torque screen. Cross-check electrical watts against shaft plus copper watts. For resonant conversion try llc-100k. For AC use inverter-400V-R10 and line voltage Vab. voltlab_thermal needs device-specific switching energy, cycles per second and thermal data.
5. With permission, use voltlab_mtb_cases and voltlab_mtb_recovery for Indian interconnection screening. Never upload a confidential plant model or trace without permission. Keep results distinct from an official CON-4 finding, PV inverter BIS evidence, statutory approvals and device safety.

## Compare a design

Use voltlab_study on a voltage probe with a preset or drawing. Keep time window and units fixed. For dc-48-12, use component R1, field value, signal Vout. Choose kind compare and value 4 to get the 4 Ω revision, sampled traces and full-probe differences. Choose corners with tolerancePercent 5 and optionally a second component, field and tolerancePercent. These are endpoints only. Choose optimize with values [1,2,4], targetMean 12 and maxAbsPeak 21 for the closest feasible full-window mean. Never promote a failed, infeasible or unresolved case. Refine any selected design. Keep circuit links private.

## Browser route

Open https://www.energymap.in/voltlab?preset=dc-48-12. If the landing page appears, let the user sign in with an eligible Atlas account. Use Circuit library, Circuit, Run, Scope and Solver. Under Studies, select Step convergence, Parameter sweep, Losses & heat or PMSM drive. Click Run study and wait for the results table. Under Projects, Save project saves a circuit. Save as → Experiment reruns and freezes a study. Only save, update, delete, export or share when requested. The signed-in home page lists recent work. CTUIL MTB opens the licensed-workstation workflow. New AI designs require review before Apply and run.

When returning results include a link to the relevant preset and a reproducible SI parameter list. Explain model assumptions in the user's language. Never claim universal PLECS parity, endorsement or a safety rating.
