# FPSmith In-Depth Analysis Implementation

## Hardware Analysis Engine (Windows 11)

The analysis engine uses Windows Management Instrumentation (WMI) and PowerShell to probe hardware telemetry.

### Logic (PowerShell / WMI)

```powershell
# Get CPU Info
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, MaxClockSpeed

# Get GPU Info
Get-PnpDevice | Where-Object { $_.Class -eq "Display" } | Select-Object FriendlyName

# Get RAM Info
Get-CimInstance Win32_PhysicalMemory | Select-Object Capacity, Speed, Manufacturer

# Check Windows Version
(Get-CimInstance Win32_OperatingSystem).Version
```

### Analysis Workflow
1. **OS Check:** Verify Windows 11.
2. **Telemetry Collection:** Query CPU/GPU/RAM metrics.
3. **Bottleneck Mapping:** Compare component performance ratios.
4. **Recommendation Engine:** Matches hardware profile to optimal gaming configs.

## Disclaimer & Liability (CRITICAL)

**BIOS-Änderungen und Overclocking können Hardware dauerhaft schädigen.**

1. **Hardware-Grenzen:** Jede CPU/GPU hat individuelle Grenzen. Das Überschreiten dieser durch manuelle Spannungsanpassungen oder extrem hohes Overclocking erfolgt **ausschließlich auf Risiko des Nutzers**.
2. **Haftungsausschluss:** Der Agent "FPSmith" sowie der Entwickler des Plugins haften **nicht** für Schäden, Datenverlust, instabile Systeme oder Hardwaredefekte, die durch Anwendung der vorgeschlagenen Optimierungen (insbesondere manuelle BIOS-Eingriffe) entstehen.
3. **Eigenverantwortung:** Der Nutzer muss sich vor Durchführung der "AI User Instructions" eigenständig über die spezifischen Limitierungen seiner Hardware informieren.
