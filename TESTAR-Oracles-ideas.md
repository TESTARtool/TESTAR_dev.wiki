# Oracle and action extension ideas implementation status overview

ID | Oracle or action idea | Labels | Implemented for | Coud be implemented for
-- | -- | -- | -- | --
0 | Suspicious message oracle | ErrorsInOutput, Text | Desktop, Web | Desktop, Web
1 | Check that after   choosing an item in dropdownlist, the item should have the chosen value | SmallPattern |   | Desktop, Web
2 | Detect growing   database tables | Data, DB, Grow,   Performance |   | Desktop, Web
3 | Save and close button   should toggle enable when changes are made in a form | SmallPattern | Web | Desktop, Web
4 | Use accent (')   character in text fields | Security,   SpecialCharacter, Parsing | Web | Desktop, Web
5 | Type invalid XML in   inputfield, such as ‘<memo> bla bla bla’. | Security,   SpecialCharacter, Parsing | Web | Desktop, Web
6 | Detect Unicode   Replacement Character for special characters such as é € ý ì | SpecialCharacters,   Conversion, Parsing | Web | Desktop, Web
7 | Select different   configuration schemes | Environment | Web | Desktop, Web
8 | Widget clash   detection | Visual | Web | Desktop, Web
9 | Search on an unreal   value (such as a random Guid value) should not show results in a search form | Data, SmallPattern |   | Desktop, Web
10 | Save and close should   always close form or give a validation error | Data, SmallPattern |   | Desktop, Web
11 | Grammar or   spellchecker integration | Text | Desktop, Web | Desktop, Web
12 | Dropdown lists with   only one item can be suspicious | Data, OneItem, List | Web | Desktop, Web
13 | Dropdown list under   scrollbar | Visual |   | Desktop, Web
14 | Detect actions that   are (very) slow | Performance |   | Desktop, Web
15 | Repeat actions,   especially actions which add new data | SmallPattern |   | Desktop, Web
16 | Detect that webpage   is continuous refreshing | UnexpectedBehavior |   | Web
17 | Detect browser   differences | Difference, Compare |   | Web
18 | Detect that items in   a dropdownlist are not sorted alphabetically | Data, Sorting, List | Desktop, Web | Desktop, Web
19 | Detect that form size   changes while entering values in a form | SmallPattern |   | Desktop, Web
20 | Detect dummy button | SmallPattern, Empty,   Difference, Compare, Button | Desktop, Web | Desktop, Web
21 | Check that focus is   set on first field in a form | SmallPattern, UX |   | Desktop, Web
22 | Detect records in   export or grid that contains inactive records or records which should not be   export or shown because a user does not have permissions to see these   records. | Data, Security | Web | Desktop, Web
23 | Upload of document   (file) is required to test a lot of document management related paths. | SmallPattern, File |   | Web
24 | Long text as input to   test the application for overflow exceptions | Data, LongText | Web | Desktop, Web
25 | Detect that form has   no title | Tekst, Dialog | Desktop | Desktop, Web
26 | Detect that actions   are not allowed by the logged in user | Security |   | Desktop, Web
27 | When a form is   cancelled, then program should go to previous state | SmallPattern |   | Desktop, Web
28 | Detect that images in   an application (or report / document) are not in their native resolution. | Visual, UX | Web | Desktop, Web
29 | An agent (deamon   service) logs errors in the background. These errors are logged with Log4Net   (port of Log4J) into a log file, Windows event log, Network listener, or   other way Log4Net provides. | ErrorsInOutput, File |   | Desktop, Web
30 | Detect visual errors | Visual, UX | Desktop, Web | Desktop, Web
31 | Run TESTAR   simultaneously on the same database to mimic a multi-user environment and   therefore try to find errors that has to do with concurrency, deadlock,   optimistic and pessimistic locking, performance, caching, etc. | Environment,   MultiUser |   | Desktop, Web
32 | Detect differences   between current and previous version (known good) of SUT | Difference, Compare |   | Desktop, Web
33 | Popup is not   completely in viewport of browser | Visual, UX |   | Web
34 | Detect html tags in   certain fields/output | Data, Text,   SpecialCharacters, Parsing | Web | Desktop, Web
35 | Modify host system of   SUT by TESTAR, such as disconnect network connection, restart, hibernate,   shutdown SQL server, and so on. | Environment |   | Desktop, Web
36 | Detect required   fields, leave them empty, complete form. Form should not close but give   validation errors. | SmallPattern |   | Desktop, Web
37 | Splitter location   and/or open/closed panels should be saved and restored | SmallPattern,   Remember, UX |   | Desktop, Web
38 | Detect memory usage   and CPU usage over time | Performance |   | Desktop, Web
39 | Duplicate menu items   / unnumbered lists | Data, Duplicates,   Menu, List | Web | Desktop, Web
40 | Detect repeating text   in text values | Data, Duplicates,   Repeating, Tekst | Web | Desktop, Web
41 | State should be the   same after a refresh of the browser | SmallPattern,   Remember, UX |   | Web
42 | Detect that a   specific icon / image is used somewhere in the application | Visual, Duplicates |   | Desktop, Web
43 | Detect controls   without accompanying label text | Accessability, UX | Desktop, Web | Desktop, Web
44 | Detect that a   dropdownlist has a lot of items | Data, Performance,   UX, List, TooMany | Web | Desktop, Web
45 | Detect that text   wrapping is not correct | Text, UX, Visual |   | Desktop, Web
46 | Detect that a   confirmation dialog has no question mark in the text | Text, Dialog |   | Desktop, Web
47 | Detect performance   differences between previous versions of SUT | Difference, Compare,   Performance |   | Desktop, Web
48 | Detect numbers with   more than 2 decimals | Text, UX, Visual | Web | Desktop, Web
49 | Detect that changes   are not logged into change log after hitting (specific) Save buttons | Data, SmallPattern,   InSync |   | Desktop, Web
50 | Detect that no text   can be typed due the maxlength property of input field is set to zero | Data, Text,   Limitation | Web | Web
51 | Detect that   dropdownlist has no items, thus is empty | Data, Empty, List | Web | Desktop, Web
52 | Detect a radiobutton   group with only one available option | Data, OneItem, List | Web | Desktop, Web
53 | Detect duplicate   records in database | Data, Duplicates,   List, DB |   | Desktop, Web
54 | Detect that text in   widget is horizontally cut off | Text, Visual |   | Desktop, Web
55 | Detect that settings   are not stored (saved) | SmallPattern,   Remember |   | Desktop, Web
56 | Detect that sorting   function in a grid doesn’t work | Data, Sorting, List |   | Desktop, Web
57 | Detect suspicious   alert messages, such as a login or error message | SmallPattern,   AlertMessage, Dialog | Web | Web
58 | Detect that exact   same popup or message or form is shown after each other | UX, Duplicates |   | Desktop, Web
59 | Detect a panel or   group without visible widgets | Visual, Empty | Desktop, Web | Desktop, Web
60 | Detect that text has   the same color as the background color and therefore invisible for a user   (invisible text detection) | Visual, UX,   Accessability |   | Desktop, Web
61 | Detect database   queries that are exactly the same and are repeated more than x time in a   sequence of actions | Data, Duplicates,   Log, DB, File |   | Desktop, Web
62 | When <ENTER>   key is pressed in a multiline text widget, then the focus should stay in the   multiline widget | SmallPattern, UX |   | Desktop, Web
63 | Detect that multiple   (i.e. more than 10) equal processes are started | Environment,   Duplicates |   | Desktop
64 | Detect queries that   return a large recordset and/or are slow | Data, Performance,   List, TooMany, Log, DB |   | Desktop, Web
65 | Detect that an empty   (0 bytes) file is downloaded or saved | Data, Empty, File | Web | Web
66 | Detect that a   non-required fields appear to be required | Data, SmallPattern,   Validation |   | Desktop, Web
67 | Detects that log   files contain repeated messages. This could lead to inefficient behavior of   the SUT or that the program is hanging (looping). | Data, Duplicates,   List, Log, File |   | Desktop, Web
68 | Detect that text is   not copy and pastable in other text field | Data, Text, UX,   Clipboard |   | Desktop, Web
69 | Detect that menuitem   remains after click on or next to a menuitem | SmallPattern, UX,   Menu |   | Desktop, Web
70 | Detect that duplicate   rows in a grid are shown | Data, Duplicates,   List, Grid | Web | Desktop, Web
71 | Detect that it is not   possible to select multiple values in a MultiQuickLookup | Data, SmallPattern,   Multiselect |   | Desktop, Web
72 | When an export file   is downloaded (such as Excel, XML, CSV), then look for duplicated rows in the   file. The expectation is that there shouldn't be any duplicated rows in such   a file. | Data, Duplicates,   List, File | Web | Web
73 | Detect the lack of   action queries in the database when data should be expected to saved | Data, SmallPattern,   Log, DB |   | Desktop, Web
74 | Detect that Save (and   Close) button still works while it should not be when there are validation   messages. Check that there are no action SQL queries (see idea 73). | Data, SmallPattern,   Validation, Log, DB |   | Desktop, Web
75 | Detect that sensitive   data is visible in UI, log, database, export, or configuration files | Data, Security, Log,   File, UX | Web | Desktop, Web
76 | ‘Delete row’ button   should not be visible when a grid has no rows | UX, InSync |   | Desktop, Web
77 | Detect that last   search term is not restored when a user opens the search form the next time | SmallPattern,   Remember, UX |   | Desktop, Web
78 | Detect that following   record is not selected after deletion of current record | Data, SmallPattern,   UX |   | Desktop, Web
79 | Detect that texts   values are not in sync | Text, InSync | Web | Desktop, Web
80 | Detect that actions   which should be the same react differently | Menu, InSync,   Compare, Difference |   | Desktop, Web
81 | Detect files without   file extension on filesystem or e-mail attachments | File, Text | Web | Web
82 | Detect calculation   errors in calculated fields. | Text, InSync, Compare |   | Desktop, Web
83 | Detect that menus   that should have the same menuitems are not equal | Menu, InSync,   Compare, Difference |   | Desktop, Web
84 | Detect if a grid has   multiple rows and columns containing non-empty text which are all the same | Data, Duplicates,   List, Grid | Web | Desktop, Web
85 | Detect common   confirmation questions from browser | Text, Dialog,   AlertMessage, Text |   | Web
86 | Detect a modal dialog   and expect that certain buttons should be available | Dialog, Button, Text |   | Desktop, Web
87 | Detect that screen   size and positions are not remembered | SmallPattern,   Remember, UX, Dialog |   | Desktop
88 | Check that focus   stays in widget after selecting a value in the widget | SmallPattern, UX |   | Desktop, Web
89 | Detect duplicate   items in dropdownlist | Data, Duplicates,   List | Web | Desktop, Web
90 | Detect common   suspicious text, characters or words | Text, Common | Web | Desktop, Web
91 | Detect datetime   picker widget and test it for common implementation of such widget | SmallPattern, UX,   Common |   | Desktop, Web
92 | Detect that combobox   cannot be cleared with delete and or backspace | SmallPattern, UX |   | Desktop, Web
93 | Listen to 0 or more   e-mailboxes and check for incoming e-mails. Can be used to detect spell   checking errors, error messages, empty e-mails. Or only check that an e-mail   message should come in. | ErrorsInOutput,   Tekst, File, Email |   | Desktop, Deamon
94 | Detect number with or   without decimals (and currencies) that should not be shown when value is zero | Text, UX, Visual | Web | Desktop, Web
95 | Detect issues with   Chrome Lighthouse report functionality | ErrorsInOutput, Log,   Text, Visual, Accesability, Performance |   | Web
96 | Closing a form with   unsaved changes should ask user to save or decline changes | Data, SmallPattern,   Validation, Dialog |   | Desktop, Web
97 | Detect error,   warning, information, verbose message of console of browser | ErrorsInOutput, Log,   Text, Visual | Web | Web
98 | Detect untranslated   text | Text | Web | Desktop, Web
99 | XSS injection attack | Security,   SpecialCharacter, Parsing | Web | Web


# Oracle verdict implementation example

### 3: Save and close button should toggle enable when changes are made in a form

...

### 39: Duplicate menu items

[public static Verdict DuplicateULItems(State state)](https://github.com/TESTARtool/TESTAR_dev/blob/6b022a26042ea0652e55672a84b59763fe4dd304/testar/src/org/testar/verdicts/WebVerdict.java#L490-L529)

<details> <summary> Open Java code details </summary>

```java
	// Detect duplicated items in an unnumbered lists (UL)
	// GOOD: One
	//       Two
	// BAD:  One
	//       One
	// It makes no sense to present a user with multiple (menu)items in a list that have precisely the same display value.
	// The user cannot distinguish one item from another.
	// The underlying bug could be a technical issue (i.e. all or some items have an 'undefined' value) or
	// is functional, such as the items should have a more distinguishable display value
	public static Verdict DuplicateULItems(State state) {

		// If it is enabled, then execute the verdict implementation
		Verdict duplicateItemsVerdict = Verdict.OK;
		for(Widget w : state) {
			// Check for elements with role UL and at least two childs
			if(w.get(Tags.Role, Roles.Widget).equals(WdRoles.WdUL) && w.childCount() > 1) {

			    ArrayList<String> selectOptionsTextsList = new ArrayList<>();
                
                // Gather texts of options
                for(int i=0; i < w.childCount(); i++) {
                   String itemText = w.child(i).get(WdTags.WebInnerText);
                   if (w.child(i).get(Tags.Role, Roles.Widget).equals(WdRoles.WdLI) && !itemText.isEmpty()) {    
                     selectOptionsTextsList.add(itemText);
                   }
                }
                Set<String> duplicatesTexts = findDuplicates(selectOptionsTextsList);
                  
                  // Now that we have collected all the duplicates in a list verify that there are no duplicates
				if(duplicatesTexts.size() > 0)
				{
					String verdictMsg = String.format("Detected a Unnumbered List (UL) web element with duplicate option elements! Role: %s , Path: %s , WebId: %s , Duplicate item(s): %s", 
							w.get(Tags.Role), w.get(Tags.Path), w.get(WdTags.WebId, ""), String.join(",", duplicatesTexts));

					duplicateItemsVerdict = duplicateItemsVerdict.join(new Verdict(Verdict.SEVERITY_WARNING_DATA_FILTERING_FAULT, verdictMsg, Arrays.asList((Rect)w.get(Tags.Shape))));
				}
		     }
        }
        return duplicateItemsVerdict;
    }
```
</details></details>

