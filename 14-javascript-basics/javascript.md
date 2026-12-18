## PART 1

<img width="2327" height="1613" alt="Screenshot 2026-12-18 145327" src="https://github.com/user-attachments/assets/c22ceba0-38ec-4e77-bde1-26559ba5e4a0" />

| Line | Expected Output | Actual Output | Result |
|---|---|---|---|
| console.log(200 + 100); | Should show 300 | 300 displayed | Pass |
| console.log("200 + "100") | Should show 300 | 200100 | Fail |
| console.log(900 - 150) | Should show 750 | 750 displayed | Pass |
| console.log(150 * 3); | Should show 450 | 450 displayed | Pass |

- The first two lines use the same digits. Why is the Output different? The first one was written as a number, so the system added the numbers together. The second one was written as text, so the system treated the numbers in quotation marks as text and combined them.
- A hotel website shows a total of 200100 for two items. What do you think went wrong? There’s a bug. The number was read as text because quotation marks were added to it.

## PART 2

| Line | Expected Output | Actual Output | Result |
|---|---|---|---|
| const room = "Suite"; console.log(room); | Should show Suite | Suite displayed | Pass |
| const pricePernight = 300 * 3; console.log(pricePernight); | Should show 900 | 900 displayed | Pass |
| const room = "Suite"; console.log("Room: " + room); | Should show Room: Suite | Displayed Room: Suite | Pass |
| const price = 300; const nights = 3; const room = "Suite"; console.log(nights>5); console.log(room==="Suite"); console.log(room==="suite"); | Should show False, True, False | Displayed false, true, false | Pass |

- How many equals signs do you use to put a value in a box? One How many to ask whether two things
are the same? Two
- Change nights to 5 and run again. Which lines of Output changed? None of the output changed. In how many places did you
have to change your code? In the box containing the number of nights.


## PART 3

| Check | Values used | Expected Output | Actual Output |
|---|---|---|---|
| const price = -100; if (price < 0) { console.log("FAIL: price is " + price);} else { console.log("PASS"); } | -100 | Should show FAIL: price is -100 | Displayed FAIL: price is -100 |
| const price = 150; if (price < 0) { console.log("FAIL: price is " + price);} else { console.log("PASS"); } | 200 | Should show PASS | Displayed PASS | 
| const expected = 404; const actual = 404; if (expected === actual) { console.log("PASS"); } else { console.log("FAIL"); } | 404 | Should show PASS | Displayed PASS |
| const expected = 200; const actual = 200; if (expected === actual) { console.log("PASS"); } else { console.log("FAIL"); } | 200 | Should show PASS | Displayed PASS |

- In Check B, which box did you type first, expected or actual? Why does a tester always do it in
that order? Expected. A tester always says what should happen before saying whether the test is right or wrong.
- Your code printed FAIL in some runs. Is that a bug in the hotel system, a bug in your code, or
neither? It's a bug in the code, because it is not written the way it is supposed to be.

## PART 4
<img width="2313" height="1610" alt="Screenshot 2026-12-18 180850" src="https://github.com/user-attachments/assets/e6ad4876-8fef-47d2-83d8-e2ff9d49569d" />
<img width="2297" height="1620" alt="Screenshot 2026-12-18 182548" src="https://github.com/user-attachments/assets/152d13d0-336e-4bf1-9d17-a428e4c65ae9" />
<img width="2318" height="1625" alt="Screenshot 2026-12-18 183929" src="https://github.com/user-attachments/assets/74ce1cb7-8199-40ca-8ae5-a8b54cc8a88d" />

| Check | Values used | Expected Output | Actual Output |
|---|---|---|---|
| | | | |
| function checkStatus(actual, expected) { if (actual === expected) { return "PASS";} return "FAIL: expected " + expected + " but got " + actual;} console.log(checkStatus(200, 200)) | 200 and 200 | Should show PASS | Displayed PASS |
| function checkStatus(actual, expected) { if (actual === expected) { return "PASS";} return "FAIL: expected " + expected + " but got " + actual;} console.log(checkStatus(200, 400)) | 200 and 400 | Should show FAIL: expected 400 but got 200 | Displayed FAIL: expected 400 but got 200 |
| function checkStatus(actual, expected) { if (actual === expected) { return "PASS";} return "FAIL: expected " + expected + " but got " + actual;} console.log(checkStatus(400, 400)) | 400 and 400 | Should show PASS | Displayed PASS | 

## One error on purpose
<img width="2322" height="1629" alt="Screenshot 2026-12-18 192607" src="https://github.com/user-attachments/assets/f7249abf-9be1-4b07-b646-9d50fbe1ea84" />
<img width="2299" height="1634" alt="Screenshot 2026-12-18 192627" src="https://github.com/user-attachments/assets/b684cdf9-b903-4d59-ad26-f1ba42f8ade9" />

- What came out for booking.lastname, and what does that word mean? Nothing because no text was added to the lastname
- <img width="2282" height="1592" alt="Screenshot 2026-12-18 193551" src="https://github.com/user-attachments/assets/96b370c0-3f7a-4b93-9b42-3c5d5a34de0e" />
- What does the word return do in the recipe? it can tell if its a pass or fail
- In your own words: why is a tester learning JavaScript? A tester learns JavaScript so they can write code that checks software automatically. The code compares what should happen (expected) with what really happens (actual) and prints PASS or FAIL. This saves time and helps find bugs faster.






