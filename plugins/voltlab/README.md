# VoltLab by India Energy Atlas

Use the [VoltLab](https://www.energymap.in/voltlab) plugin for converter transients, two to six point sweeps, three-grid comparisons, PMSM operating points and loss estimates. The optional India workflow covers CTUIL case selection and recovery screening.

In a current version of Claude Code, run the following commands. Skip the first if this marketplace is already installed.

```text
/plugin marketplace add India-Energy-Atlas/claude-plugin
/plugin install voltlab@india-energy-atlas
```

Use a dedicated Growth or paid Enterprise key from [Atlas settings](https://www.energymap.in/settings#api-keys). Enter it in the masked plugin configuration field only. Never paste it in chat, a command or a project file. Revoke it in Atlas settings to stop access.

Try “Check a 48 V to 12 V rack supply. Show startup peak, then refine the output voltage on three grids. Explain any limits.” For a drive study, ask “At 3,000 rpm, what voltage margin does my PMSM have?” Supply the motor data or ask Claude to label its illustrative inputs.

The [eight VoltLab tools](https://www.energymap.in/voltlab.md) send requested arguments and the configured credential over HTTPS to the Atlas service at www.energymap.in. The service checks plan and quota with api.energymap.in. Use only circuits and traces you can share. These tools cannot save, delete or open your private projects. Native grid studies require licensed software. Results need independent engineering review.

## Engineering examples

- “Simulate the 400 V to 48 V EV auxiliary converter. Compare the mean voltage to its startup peak. Tell me how reducing the time step changes the answer.”
- “Show switching and conduction loss separately for a 20 kHz device with 50 µJ per cycle and 4 W of conduction loss. Use a 2 K/W, 2 J/K model starting at 25 °C and check four seconds.”
- “List the PSCAD workbook ranks for CTUIL. Explain which model files I need before I run the native test.”

Check [privacy](https://www.energymap.in/privacy) and [terms](https://www.energymap.in/terms). Contact [India Energy Atlas](mailto:hello@energymap.in) for support.
