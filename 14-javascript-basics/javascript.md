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
