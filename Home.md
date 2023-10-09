<div align="center">
 <p>
  <h1>
   Welcome to the Chainsaw Wiki!
  </h1>
 </p>
<img style="padding:0;vertical-align:bottom;" height="76" width="300" src="https://github.com/WithSecureLabs/chainsaw/blob/master/images/chainsaw.png"/>
</div>

---
Chainsaw provides a powerful ‘first-response’ capability to quickly identify threats within Windows forensic artefacts such as Event Logs and the MFT file. Chainsaw offers a generic and fast method of searching through event logs for keywords, and by identifying threats using built-in support for Sigma detection rules, and via custom Chainsaw detection rules.

## Features

 - :dart: Hunt for threats using [Sigma](https://github.com/SigmaHQ/sigma) detection rules and custom Chainsaw detection rules
 - :mag: Search and extract forensic artefacts by string matching, and regex patterns
 - :date: Create execution timelines by analysing Shimcache artefacts and enriching them with Amcache data
 - :bulb: Analyse the SRUM database and provide insights about it
 - :arrow_down: Dump the raw content of forensic artefacts (MFT, registry hives, ESE databases)
 - :zap: Lightning fast, written in rust, wrapping the [EVTX parser](https://github.com/omerbenamram/evtx) library by [@OBenamram](https://twitter.com/obenamram?lang=en)
 - :feather: Clean and lightweight execution and output formats without unnecessary bloat
 - :fire: Document tagging (detection logic matching) provided by the [TAU Engine](https://github.com/WithSecureLabs/tau-engine) Library
 - :bookmark_tabs: Output results in a variety of formats, such as ASCII table format, CSV format, and JSON format
 - :computer: Can be run on MacOS, Linux and Windows
---