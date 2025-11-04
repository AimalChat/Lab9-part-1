Project: online-shop
Authors: Michael Kölling and David J. Barnes

This project is part of the material for the book

   Objects First with Java - A Practical Introduction using BlueJ
   Seventh edition
   David J. Barnes and Michael Kölling

This project implements a small part of an online sales system (such as Amazon.com).
The current project is concerned only with customer comments for sales items. It contains
code to create, store, show and manipulate customer comments.

NOTE: There are several serious errors to be found in these classes.

1. Open the online-shop project and create a SalesItem object. Add several comments to the sales item 
while keeping an eye on the inspector for the comments list. Make sure the list behaves as expected (that
is, its size should increase). You may also like to inspect the elementData field of the ArrayList object. 

1b.

2. Check that the showInfo method correctly prints the item information, including the comments. Try 
this both for items with and without comments. 

2b.

3. Check that the getNumberOfComments method works as expected. 

3b.

4. Now check that duplicate authors are correctly handled—i.e., that further comments by the same author
 are rejected. When trying to add a comment with an author name for whom a comment already exists, 
the addComment method should return false. Check also that the comment was not added to the list. 

4b.

5. Perform boundary checking on the rating value. That is, create comments not only with medium ratings,
 but also with top and bottom ratings. Does this work correctly? 

5b.

6. Good boundary testing also involves testing values that lie just beyond the valid range of data. Test 0 
and 6 as rating values. In both cases, the comment should be rejected (addComment should return false, and
the comment should not be added to the comment list). 

6b.

7. Test the upvoteComment and downvoteComment methods. Make sure that the vote balance is 
correctly counted. 

7b.

8. Use the upvoteComment and downvoteComment methods to mark some comments as more or less 
helpful. Then test the findMostHelpfulComment method. This method should return the comment 
that was voted most helpful. You will notice that the method returns an object reference. You can use 
the Inspect function in the method result dialog to check whether the correct comment was returned. Of 
course, you will need to know which is the correct comment in order to check whether you get the right 
result. 

8b.

9. Do boundary testing of the findMostHelpfulComment method. That is, call this method when the 
comments list is empty (no comments have been added). Does this work as expected? 

9b.

10. The tests in the exercises above should have uncovered at least two bugs in our SalesItem code. Fix 
them. After fixing these errors, is it safe to assume that all previous tests will still work as before? 
Section 9.4 in the book discuss some of the testing issues that arise when software is corrected or 
enhanced. 

10b.

11. Which of the test cases mentioned in the previous exercises are positive tests and which are negative? 
Make a list of each category. Can you think of further positive tests? Can you think of further negative 
ones?

11b.
