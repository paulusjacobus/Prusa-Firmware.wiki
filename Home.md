Welcome to the Prusa-Firmware wiki!MK3 Issue #602 Inconsistent Extrusion
Rich Rauenzahn edited this page 8 minutes ago · 4 revisions
 Pages 2
Home
MK3 Issue #602 Inconsistent Extrusion
 Add a custom sidebar
Clone this wiki locally

	
Problem:

This appears to be an extrusion issue. Bulges appear on both sides of a single wall print when they happen.
It is most visible when light is shining down from above the print. https://github.com/prusa3d/Prusa-Firmware/issues/602#issuecomment-379117854
Components	Test
1	Belt or Bearing	This appears to be an extrusion issue. Bulges appear on both sides of a single wall print when they happen. We have many indications that this is the case and that it is not belt or bearing related that we can tell.
2	Printers	This is happening on MK2, MK2S, MK2.5, and MK3. It is particularly bad on MK2.5 and MK3. https://github.com/prusa3d/Prusa-Firmware/issues/602#issuecomment-380480337 https://github.com/prusa3d/Prusa-Firmware/issues/602#issuecomment-387572449
3	Mesh bed leveling	We've tried this without performing G80 mesh bed leveling with zero effect on results. Still curious on this one, as mesh bed leveling can't be effectively undefined in the firmware. https://github.com/prusa3d/Prusa-Firmware/issues/602#issuecomment-380804444
4	Spool holder	Reverse bowden, while potentially helping prevent the random tug upward artifacts from spool binding, has no effect. Neither does completely loose filament. https://github.com/prusa3d/Prusa-Firmware/issues/602#issuecomment-381292126
5	Temperature	This doesn't appear to be caused by temperature fluctuations. Multiple users have attempted PID tuning and prints with bed off to rule out lack of current to the extruder. https://github.com/prusa3d/Prusa-Firmware/issues/602#issuecomment-381295862
6	Heatbreak	The MK3 uses a customized heatbreak, but users have swapped this out on multiple posts to no effect. https://github.com/prusa3d/Prusa-Firmware/issues/602#issuecomment-381413623
7	Printer	This effect is present on a "scratch built" MK3, sharing only the Einsy, Heatbed, and Fans with a stock MK3. (What about firmware? -- rrauenza)
8	Stepper	This effect is on both TMC2130 stepper drivers and whatever drivers are present in MK2.5.
9	Board	The effect is present on both Einsy and older Rambo. This is not TMC specific.
10	Temperature	Temperature being low might cause some small pre-clog artifacts, but overall don't seem to be related to this issue. Just a common side effect of printing too cold?
11	Firmware	This happens on both Prusa firmware and official Marlin firmware.
12	Slicer	Small layer time extrusion issues were confusing the issue due to a Slic3r bug that has since been fixed.
13	Gear	Bondtech has been replaced with a normal hobbed gear with pressure against a bearing, no change. https://github.com/prusa3d/Prusa-Firmware/issues/602#issuecomment-382079177
14	Firmware	To attempt to find if this was a firmware bug that was introduced since the MK2 firmware (before the problem was confirmed there, too), we tried extremely old/alpha MK3 firmware with zero effect. https://github.com/prusa3d/Prusa-Firmware/issues/602#issuecomment-382202968
15	PSU	Power frequency seems to make no difference. https://github.com/prusa3d/Prusa-Firmware/issues/602#issuecomment-382391941
16	Stepper	Stepper currents have been adjusted high and low with minimal effect other than causing some people to miss steps.
17	Fan	The fan on the heatbreak was changed to a higher volume setup without change, and Prusa confirms the volume of the Noctua should be sufficient to cool the heatbreak.
18	Gear	A user had a wobbling bondtech gear. Several of us tested this after and found no indication that we had wobble yet we still have inconsistent extrusion. This appears to have been a one off issue someone was having and not across all MK3s.
19	E-steps	E-steps at 280 with 95% flow (the stock setting) appears to be the same as 266 e-steps. M502 was done to ensure old values weren't loaded from memory.
20	Filament	MANY MANY MANY brands of filament have been tried. Yes, filament inconsistencies happen, but this is a very uniform bad extrusion quality. We've yet to find a MK3 that doesn't have this problem.
21	Filament	In case you don't want to accept the above, the same filaments were used in other printers and did not exhibit this effect across multiple test prints.
22	Spool holder	This effect seems to be lessened by a bowden setup, likely acting as a filter, but it's still there.
23	Stepper	It seems geared steppers (or similar setups) mask this effect a bit, but we have very few samples to go off of.
24	Gear	The effect happens even when bondtech gears are properly aligned with filament path.
25	Firmware	Porting MK2 firmware to Einsy had no effect. https://github.com/prusa3d/Prusa-Firmware/issues/602#issuecomment-387505791
26	Z fade	Implementing Z fade out of mesh bed leveling has no effect. https://github.com/prusa3d/Prusa-Firmware/issues/602#issuecomment-387505791
27	E microstepping	Increasing E microstepping (and I have tested decreasing it) has no effect. https://github.com/prusa3d/Prusa-Firmware/issues/602#issuecomment-387505791
28	Custom head	Prusa made a custom MK2.5 with an MK2 head, no change. https://github.com/prusa3d/Prusa-Firmware/issues/602#issuecomment-387505791
29	PSU	PSU doesn't seem to be the issue. https://github.com/prusa3d/Prusa-Firmware/issues/602#issuecomment-389232783
 Add a custom footer