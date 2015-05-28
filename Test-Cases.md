### Test Case 1

*Test:*
Order one paid course, one free course, and a membership.

*Expected Result:*
The entry for the free course should be created once the order is added. The paid course and the membership should be processed once the order status changes to either "processing" or "completed".

### Test Case 2

*Test:*
Change the status of the order from the test case 1 to "cancelled" or "refunded".

*Expected Result:*
The paid course and the membership should be cancelled while the free course should remain active.

### Test Case 3

*Test:*
Add 2 memberships to the cart.

*Expected Result:*
Any additional membership should replace the previous one.

