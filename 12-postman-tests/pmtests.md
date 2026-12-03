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


