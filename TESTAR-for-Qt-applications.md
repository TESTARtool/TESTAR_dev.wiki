## Previous issue with Qt elements

TESTAR internally uses the Windows UIAutomation function [WindowInteractionState](https://learn.microsoft.com/en-us/windows/win32/api/uiautomationcore/ne-uiautomationcore-windowinteractionstate) to detect which widgets are ready for interaction (to perform an action) and which widgets are blocked (in a back window/panel and not ready to interact).  

However, for Qt applications, this _WindowInteractionState_ function is [Not supported] by the Windows UIAutomation. This provokes TESTAR to wrongly detect existing widgets as blocked and not derive actions on them. Moreover, this issue provoked to derive actions from back windows instead of the active ones in the foreground.

![image](https://github.com/TESTARtool/TESTAR_dev/assets/32359126/7e796c08-7e7b-48ce-8c06-b59db5de462b)
![image](https://github.com/TESTARtool/TESTAR_dev/assets/32359126/c795cfc6-c591-4468-bb1e-ec0da163f104)

## New internal default detection of Qt elements

By checking if the System Under Test is a 'Qt' application, we can internally manage the enable/disable of the _WindowInteractionState_ function. This avoids detecting Qt elements as blocked and allows deriving actions.  

However, another issue arose, deriving actions outside the System Under Test bounds.

![obs_actions](https://github.com/TESTARtool/TESTAR_dev/assets/32359126/498744d3-fa3a-4dbf-b2e3-cba2ded13cdc)

## Programmatic workaround

We decided to add an extra programmatic checking for 'Qt' applications (not at the Windows UIAutomation level) to detect which are the bounds of the main or modal window panel and block the derivation of actions in those widgets outside the System Under Test bounds.

![image](https://github.com/TESTARtool/TESTAR_dev/assets/32359126/6c7e750f-5528-4944-b42f-1fb3021464a6)

If you are a user experiencing a similar problem with Qt or another application, please open a new issue in our repository describing the erroneous detection 😁