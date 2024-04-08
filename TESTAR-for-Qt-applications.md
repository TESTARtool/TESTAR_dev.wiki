TESTAR internally uses the Windows UIAutomation function [WindowInteractionState](https://learn.microsoft.com/en-us/windows/win32/api/uiautomationcore/ne-uiautomationcore-windowinteractionstate) to detect which widgets are ready for interaction (to perform an action) and which widgets are blocked (in a back window/panel and not ready to interact).  

However, for Qt applications, this WindowInteractionState function is [Not supported] by the Windows UIAutomation. This provokes TESTAR to wrongly detect existing widgets as blocked and not derive actions on them. And it derives actions from back windows instead of the active ones in the foreground.

![image](https://github.com/TESTARtool/TESTAR_dev/assets/32359126/7e796c08-7e7b-48ce-8c06-b59db5de462b)
![image](https://github.com/TESTARtool/TESTAR_dev/assets/32359126/c795cfc6-c591-4468-bb1e-ec0da163f104)
