# TESTAR release notes

## ver 2.2.10 (7-Oct-2020)
* Small bug fixes to state model protocols

## ver 2.2.9 (2-July-2020)
* Improvements to WebDriver support, https://github.com/TESTARtool/TESTAR_dev/pull/231

## ver 2.2.8 (-June-2020)
* Log4j2 implementation

## ver 2.2.7 (2-June-2020)
* Fix issue: Update State after beginSequence SUT modifications
* Add new protocols with Action selection prioritization example

## ver 2.2.6 (24-Mar-2020)
* Internal code refactoring

## ver 2.2.5 (16-Mar-2020)
* An issue related with webdriver action coordinates and the Windows System Display Scale option, has different behavior in different environments.
* This release adds a setting option to override the default Display Scale value in case of environment specific requirements.

## ver 2.2.4 (19-Feb-2020)
* fixing some of the issues with wrong coordinates for actions and screenshots, the cause seems to be Windows display scaling settings
* providing functions in DefaultProtocol to help defining system specific pre-defined TESTAR behaviour, for example to provide valid input into a login screen: protected boolean waitAndLeftClickWidgetWithMatchingTag(Tag tag, String value, State state, SUT system, int maxNumberOfRetries, double waitBetween) and protected boolean waitLeftClickAndTypeIntoWidgetWithMatchingTag(Tag tag, String value, String textToType, State state, SUT system, int maxNumberOfRetries, double waitBetween)
* Solve duplicated actions bug (The same actions on widgets were being added twice)
* Disabled process listener feature in Spy Mode (Exploring the SUT with Spy mode it is not necessary to create new threads intended for listening the out/err buffers)
* Structure created to Match Suspicious String Values in the SUT. Until now only Tags.Title was checked in the Verdict, ValuePattern property is also checked now. More and customizable properties will be added in the future.