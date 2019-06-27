I have 2 questions 
**Question 1**
Regarding 5.D 3.2.2-on-input
https://training.section508testing.net/mod/book/view.php?id=1232&chapterid=2761

How should we consider 3.2.2-on-input for cases where upon successful completion of a field, the cursor moves to the subsequent form field?  This commonly occurs for only select fields in the form, such as for three separate, consecutive SSN number or telephone fields.

I think this is ok because it is not a major change in context, but…

Evaluation:
1.	Changing the value of a form element does not initiate an unexpected context change.
I would say the contextual change is not major and not too unexpected – but not absolute.

Case against:
1.	The user is notified that a change of context is about to occur.
No
2.	The control is clearly intended to initiate a change in context when activated
No indication

**Answer**: 
The behavior you describe would be intended and is not a change of context. Examples of unexpected changes of context include:
•	An unrelated web page displays after exiting an input field.
•	A new window is launched after a checkbox is selected.
•	The size of the screen changes after entering text in a detail box.
An unexpected change of context can cause significant confusion for users.
Review the definitions of change of content vs. change of context in the How to Test Section.
https://training.section508testing.net/mod/book/view.php?id=1232&chapterid=2764


**Question 2**
Could we discuss Topic 6 5.D Forms (Error Identification) where upon form submission and error textual error cues are presented after form fields?

I don’t think simple text after the form field is conformant because it will not be accessible to AT until after the user navigates past the form.  AT users should have the error information presented to them and not have to search past the form to find it.  

https://training.section508testing.net/mod/book/view.php?id=1232&chapterid=2780
Lesson 6: Forms (Error Identification)
5.F
How to test
Example:
•	A textual cue (such as an X mark or ! exclamation point) around the form field to identify that the form element content is wrong or empty AND text describing the error (i.e., You did not enter your password.):
Randall romo 


