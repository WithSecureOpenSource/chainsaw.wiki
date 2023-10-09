# Overview

The information listed below is the result of a research project about the inner workings of SRUM, presented at the SANS DFIR Summit Europe 2023 on October 1, 2023. A [WithSecure Labs](https://labs.withsecure.com/publications) article will soon be published containing more information about it. The research was conducted by members of the incident response team at WithSecure: [Catarina de Faria Cristas](https://twitter.com/c_defaria), Lucas Echard and [Diego Fuschini](https://twitter.com/FuschiniDiego).

In recent versions of Windows, SRUM no longer uses the registry to store temporarily database records. Nowadays, SRUM relies on 2 types of storage:
- A **Tier1 store**, which is in memory and is updated every **Tier1Period (60 seconds by default)** with the data from the SRUM extensions.
- A **Tier2 store**, which is the SRUM database on disk and is updated every **Tier2Period (1 hour by default)** with the content of the Tier1 store.

The **retention period** in the SRUM database is **60 days by default**. It becomes **5 years** for **long term tables**, i.e., tables ending with **"\}LT"**. 

The SRUM parser will output a [table](#output-1) containing details about the database, including the DLL associated with each SRUM extension. 

Forensic insights about the DLLs investigated during the research can be found below:
 - **nduprov.dll: Network Data Usage Provider DLL**
    - Populates the Network Data Usage Provider table in the SRUM database. As a forensic artefact, the information in that table can be used to prove **data exfiltration**.
    - There is **continuous monitoring** of the network traffic because of the **Ndu.sys driver**, which relies on the **Windows Filtering Platform (WFP)**. No exceptions were found so if network traffic was generated on a host, it will appear in the Network Data Usage Provider table.
    - The **bytes in/out** available in the table include the **size of the frames** (from the layer 2 of the OSI model).
    - If the network traffic goes through a **VPN**, then all the **bytes in/out** will be **associated with the VPN process/service**.
- **eeprov.dll: Energy Estimator Provider DLL**
    - Populates the tables Tagged Energy Provider, Energy Estimation Provider and App Timeline Provider.
    - **App Timeline Provider**
        - As a forensic artefact, the information in the App Timeline Provider table can be used to prove **execution**.
        - The data in the table is the result of a query to the **Windows energy tracker**, using the syscall **NtPowerInformation(EnergyTrackerQuery, ...)**, every Tier1Period.
        - A process appears in the table if it is **running** when the **Tier1 store** is updated.
        - The retention period in the SRUM database for that provider is usually **7 days**.