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
| Log in | POST/https://restful-booker.herokuapp.com/auth | 200 | Passed |
| Making booking | POST/https://restful-booker.herokuapp.com/booking | 200 | Passed |
| Get booking | GET/https://restful-booker.herokuapp.com/booking/{{bookingid}} | 200 | Passed |
| Change booking | PUT/https://restful-booker.herokuapp.com/booking/{{bookingid}} | 200 | Passed |
| Cancel booking | DELETE/https://restful-booker.herokuapp.com/booking/{{bookingid}} | 201 | Passed |
| Get after cancel | GET/https://restful-booker.herokuapp.com/booking/{{bookingid}} | 404 | Passed |

<img width="2868" height="1629" alt="Screenshot 2026-12-03 175007" src="https://github.com/user-attachments/assets/6af702f7-247d-434c-a881-e9422f4faca1" />
<img width="2845" height="1592" alt="Screenshot 2026-12-03 175307" src="https://github.com/user-attachments/assets/0235c31d-3127-4aba-a0d7-8c3b195cc045" />
<img width="2861" height="1631" alt="Screenshot 2026-12-03 175759" src="https://github.com/user-attachments/assets/cf767fd6-0f93-4772-a8e8-10290b7a3f23" />
<img width="2850" height="1632" alt="Screenshot 2026-12-03 180334" src="https://github.com/user-attachments/assets/39cefbcc-ca1c-402a-9d26-a22137509a65" />
<img width="2861" height="1660" alt="Screenshot 2026-12-03 180538" src="https://github.com/user-attachments/assets/cf26515e-2a18-47e9-a918-884d2d3d901f" />
<img width="2866" height="1641" alt="Screenshot 2026-12-03 180621" src="https://github.com/user-attachments/assets/257602d4-0ced-435b-9a4f-b071de261435" />
<img width="2835" height="1646" alt="Screenshot 2026-12-03 180858" src="https://github.com/user-attachments/assets/19500fdb-721a-4636-a393-cbc4954284a6" />









