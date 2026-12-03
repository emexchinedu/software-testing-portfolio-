## Part 1:  Add Checks To Five Requests
| Request | Checks | Passed | Went red when I broke it? |
|---|---|---|---|
| https://restful-booker.herokuapp.com/booking | Status is 200 | Passed | Yes |
| https://restful-booker.herokuapp.com/booking/999999 | Status is 404 | Passed | Yes |
| https://restful-booker.herokuapp.com/booking | Status is 200. First name is Ada, Reply is fast | Passed | Yes |
| https://restful-booker.herokuapp.com/booking/113 | Status is 200. First name is Ada | Failed | Yes |
| https://restful-booker.herokuapp.com/booking/113 | Status is 403 | Passed | Yes |
<img width="2857" height="1641" alt="3 checks failed" src="https://github.com/user-attachments/assets/824cf956-98f1-4f12-b8fd-cab2869f7ccd" />
<img width="2861" height="1653" alt="3 checks passed" src="https://github.com/user-attachments/assets/f220d902-71e0-469a-ae37-35d2bb89e774" />

## Part 2: Two checks that catch a bug
| Request | My Check | Result | Bug, or check wrong? |
|---|---|---|---|
| https://restful-booker.herokuapp.com/booking | "A booking with no first name crashes" expects 400 | Failed: got 500 | Check wrong |
| https://restful-booker.herokuapp.com/booking | "An empty first name is accepted" expects 400| Failed: got 200 | Bug: An empty firstname should be refused |
<img width="2857" height="1652" alt="bug 1 firstname" src="https://github.com/user-attachments/assets/cdd8d151-3548-49bc-8198-1939b32dbb34" />
<img width="2840" height="1582" alt="firstname removed" src="https://github.com/user-attachments/assets/d9323014-4455-4b64-894e-00932f26b0ed" />


## Part 3: Sticky notes for the booking number and the key

<img width="2868" height="1643" alt="put" src="https://github.com/user-attachments/assets/11ffb5f3-802d-4bdb-ae35-319f2a79c14b" />

 

 - I learned how to save a booking with a name, so I don't have to search for the booking ID every time.
 - I also learned how to save my token automatically, so I don't need to copy and paste it whenever I want to make changes to a booking.

## Part 4: Run your whole collection
| Name | Request | Status Check | Result |
|---|---|---|---|
| Log in | 


