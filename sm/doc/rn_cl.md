Change List {#RN_CL}
===========

The tables below also indicate which patch version, if any, in the previous release (
imx_sm_2026q3) includes the change. Note some of these patches may not have been released yet and
the data could change.

SM 2026Q4 Change List {#RN_P0}
====================================

Below is a list of changes between the previous release (imx_sm_2026q3) and this release (imx_sm_2026q4).

New Feature {#RN_CL_NEW}
------------

| Key     | Summary                        | Patch | MX937<br> (A1) | MX94<br> (A1) | MX95<br> (B0) | MX95<br> (B1) | MX952<br> (A1) |
|------------|-------------------------------|-------|---|---|---|---|---|
| [SM-463](https://jira.sw.nxp.com/projects/SM/issues/SM-463) | Add uptime command [[detail]](@ref RN_DETAIL_SM_463) |   | Y | Y | Y | Y | Y |
| [SM-466](https://jira.sw.nxp.com/projects/SM/issues/SM-466) | Add an SDK NETC VSI example configuration file [[detail]](@ref RN_DETAIL_SM_466) |   | | Y | | | |

Improvement {#RN_CL_IMP}
------------

| Key     | Summary                        | Patch | MX937<br> (A1) | MX94<br> (A1) | MX95<br> (B0) | MX95<br> (B1) | MX952<br> (A1) |
|------------|-------------------------------|-------|---|---|---|---|---|
| [SM-436](https://jira.sw.nxp.com/projects/SM/issues/SM-436) | Support TRDC with only 32-bit access [[detail]](@ref RN_DETAIL_SM_436) |   | Y | Y | Y | Y | Y |
| [SM-450](https://jira.sw.nxp.com/projects/SM/issues/SM-450) | Fix SCMI macro name [[detail]](@ref RN_DETAIL_SM_450) |   | Y | Y | Y | Y | Y |
| [SM-458](https://jira.sw.nxp.com/projects/SM/issues/SM-458) | Misc. coding standards and static analysis fixes [[detail]](@ref RN_DETAIL_SM_458) |   | Y | Y | Y | Y | Y |
| [SM-459](https://jira.sw.nxp.com/projects/SM/issues/SM-459) | Support monitor clock.r start/end clock specification [[detail]](@ref RN_DETAIL_SM_459) |   | Y | Y | Y | Y | Y |
| [SM-460](https://jira.sw.nxp.com/projects/SM/issues/SM-460) | Monitor sensor.r should show sensor errors [[detail]](@ref RN_DETAIL_SM_460) |   | Y | Y | Y | Y | Y |
| [SM-465](https://jira.sw.nxp.com/projects/SM/issues/SM-465) | Remove unused clock references in i.MX937 cfg files [[detail]](@ref RN_DETAIL_SM_465) |   | Y | | | | |
| [SM-469](https://jira.sw.nxp.com/projects/SM/issues/SM-469) | Convert two TODO comments to informational comments [[detail]](@ref RN_DETAIL_SM_469) |   | Y | Y | Y | Y | Y |
| [SM-472](https://jira.sw.nxp.com/projects/SM/issues/SM-472) | Enable LM auto boot on BBM button for i.MX937 Android |   | Y | | | | |
| [SM-474](https://jira.sw.nxp.com/projects/SM/issues/SM-474) | Updated PN display for i.MX937 |   | Y | | | | |

Bug {#RN_CL_BUG}
------------

| Key     | Summary                        | Patch | MX937<br> (A1) | MX94<br> (A1) | MX95<br> (B0) | MX95<br> (B1) | MX952<br> (A1) |
|------------|-------------------------------|-------|---|---|---|---|---|
| [SM-462](https://jira.sw.nxp.com/projects/SM/issues/SM-462) | FCCU fault may be erroneously elevated to a system reset [[detail]](@ref RN_DETAIL_SM_462) |   | Y | Y | Y | Y | Y |
| [SM-471](https://jira.sw.nxp.com/projects/SM/issues/SM-471) | DEV_SM_FaultGet() does not return correct fault state [[detail]](@ref RN_DETAIL_SM_471) |   | Y | Y | Y | Y | Y |
| [SM-476](https://jira.sw.nxp.com/projects/SM/issues/SM-476) | Support unbounded ELE power-down handshakes [[detail]](@ref RN_DETAIL_SM_476) |   | Y | Y | Y | Y | Y |

Silicon Workaround {#RN_CL_REQ}
------------

These are a mix of silicon errata workarounds and recommended usage changes.

| Key     | Summary                        | Patch | MX937<br> (A1) | MX94<br> (A1) | MX95<br> (B0) | MX95<br> (B1) | MX952<br> (A1) |
|------------|-------------------------------|-------|---|---|---|---|---|
| [SM-478](https://jira.sw.nxp.com/projects/SM/issues/SM-478) | Align i.MX952 DDR rates to datasheet and OEI-DDR settings [[detail]](@ref RN_DETAIL_SM_478) |   | | | | | Y |

Documentation {#RN_CL_DOC}
------------

| Key     | Summary                        | Patch | MX937<br> (A1) | MX94<br> (A1) | MX95<br> (B0) | MX95<br> (B1) | MX952<br> (A1) |
|------------|-------------------------------|-------|---|---|---|---|---|
| [SM-449](https://jira.sw.nxp.com/projects/SM/issues/SM-449) | Add dox on behavior when an agent resets its SCMI context [[detail]](@ref RN_DETAIL_SM_449) |   | Y | Y | Y | Y | Y |
| [SM-467](https://jira.sw.nxp.com/projects/SM/issues/SM-467) | SM 2026Q4 documentation updates |   | Y | Y | Y | Y | Y |
| [SM-477](https://jira.sw.nxp.com/projects/SM/issues/SM-477) | Document port tuning required for ELE latency  [[detail]](@ref RN_DETAIL_SM_477) |   | Y | Y | Y | Y | Y |

Details {#CL_DETAIL}
=======

This section provides details for select changes.

SM-436: Support TRDC with only 32-bit access {#RN_DETAIL_SM_436}
----------

Implementation change to deal with SoCs that have the TRDC on a bus that can't handle sub-32-bit accesses. No observable change for users.

SM-449: Add dox on behavior when an agent resets its SCMI context {#RN_DETAIL_SM_449}
----------

Added the following to the documentation for SCMI_BaseResetAgentConfiguration():

Note an agent calling to reset itself will get an SCMI_ERR_PROTOCOL response. This is because the communication channel is reset during the middle of the message exchange. After such a reset, the caller must reinitialize the message sequence numbers to 0 using SCMI_SequenceRestore(). It must then reinitialize the communication hardware (e.g. MU) as that is also reset. It must then reinitialize all SCMI parameters such as clocking and power states. These must be done in this order and must be done before using any peripherals dependent on SCMI settings (e.g. UART).

SM-450: Fix SCMI macro name {#RN_DETAIL_SM_450}
----------

Fixed SCMI macro names (REMAING to REMAINING).

SM-458: Misc. coding standards and static analysis fixes {#RN_DETAIL_SM_458}
----------

Misc. fixes:
 * Spelling fixes in comments across all files
 * Rounding error in XOR CRC algorithm
 * Added notes about concurrency and ISR run to completion
 * Handled 0 len StrCpy
 * Handled protocol list overrun
 * Handled TOCTOU issue with SMT length parameter

SM-459: Support monitor clock.r start/end clock specification {#RN_DETAIL_SM_459}
----------

The debug monitor clock.r command now takes optional start and end parameters. For example, 'clock.r 5 20' will display clocks 5 through 20 inclusive.

SM-460: Monitor sensor.r should show sensor errors {#RN_DETAIL_SM_460}
----------

The debug monitor sensor.r command will now print the sensor line for a sensor with an error code if reading the sensor returned an error. Before it would just skip showing the line. This is common if the sensor has been enabled but the first data reading has not competed yet and the read operation returns busy.

SM-462: FCCU fault may be erroneously elevated to a system reset {#RN_DETAIL_SM_462}
----------

Reoccurrence of a fault between clearing it in the FCCU and checking if it was cleared will result in an error return from the eMcem (FCCU) driver. This error is then elevated by the SM to a system reset.

Resolution involved masking the clearing operation if not enabled and eliminating the check to see if it was cleared. The check creates a race condition as the fault could have been cleared at the source and validly reasserted.

Instead, failure to clear at the source (for which the check existed) will just result in reassertion of the fault, similar to a failure to clear an interrupt condition (considered a programming error).

Note a rapid continuously reoccurring fault can seriously bog down the SM (monitor, SCMI responses to other cores) especially if the fault reaction is to restart the offending faulting CPU/code. Customers may want to configure such faults to do a shutdown of an LM rather than a reset. Might also want to implement counting or timing mechanisms to prevent continuous fault handling.

SM-463: Add uptime command {#RN_DETAIL_SM_463}
----------

Added uptime command to the debug monitor. Prints the time in seconds/microseconds since boot. Note this time starts when the ROM enables the system counter so does not include PMIC power up time, voltage ramps, etc.

SM-465: Remove unused clock references in i.MX937 cfg files {#RN_DETAIL_SM_465}
----------

Removed references to CLK_CAMCM0. Customers should do the same and rebuild their config.

SM-466: Add an SDK NETC VSI example configuration file {#RN_DETAIL_SM_466}
----------

The new configuration file is created to support customers willing to run the MCU-SDK NETC VSI Switch example, where the NETC Switch is shared between two M-Cores.

How to properly run the example:
 * Build SM targeting mx94evkvsi.cfg 
 * Build the M33S netc-share application
 * Build the M70 netc-vsi driver application
 * Build a bootable image using flash_m33s_m70 as target.

 

SM-469: Convert two TODO comments to informational comments {#RN_DETAIL_SM_469}
----------

Both TODO comments replaced with informational comments.

SM-471: DEV_SM_FaultGet() does not return correct fault state {#RN_DETAIL_SM_471}
----------

Move the default fault state assignment to the top. Updated which function is called to get the current state of any errors/faults.

SM-476: Support unbounded ELE power-down handshakes {#RN_DETAIL_SM_476}
----------

During MIX power down operations, SM uses a 100 usec timeout waiting on the SRC power controller to complete the reset and power-down flow.  This timeout is required to ensure that MIX Q-Channel requests issued by the SRC to peripherals and the SSI cannot indefinitely block the power-down operation.  During specific ELE security operations, the 100 usec timeout may not be sufficient for the SRC-to-ELE handshake phase resulting in incomplete MIX power down operations.  This can subsequently cause an incomplete MIX power up operations resulting in MIX transaction faults.

SM now splits the MIX power down into 2 phases.  The first phase is unbounded to ensure the ELE acknowledges the MIX power down request.  The second phase includes the 100usec timeout to ensure the SRC reset and power-down phase completes.

SM-477: Document port tuning required for ELE latency  {#RN_DETAIL_SM_477}
----------

See the added "Tuning Performance Domain Latency" section in the Porting Guide chapter of the SM RM.

SM-478: Align i.MX952 DDR rates to datasheet and OEI-DDR settings {#RN_DETAIL_SM_478}
----------

DDR rates (MT/s) and the corresponding DDR PLL configuration for i.MX952 was aligned to the latest datasheet and values programmed by OEI-DDR.  The chip package and DDR type is now used to dynamically update the SCMI performance tables for DDR.

