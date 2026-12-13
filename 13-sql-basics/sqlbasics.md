## PART 1
| Query | Rows | Columns |
|---|---|---|
| SELECT * FROM bookings | 12 | 9 |
| SELECT firstname, lastname, room FROM bookings | 12 | 3 |
| SELECT firstname, checkin, checkout FROM bookings | 12 | 3 |

<img width="2870" height="1611" alt="Screenshot 2026-12-13 144048" src="https://github.com/user-attachments/assets/480fc47f-20d4-4107-be4a-e41777ccec4f" />
<img width="2845" height="1625" alt="Screenshot 2026-12-13 144932" src="https://github.com/user-attachments/assets/55291c45-44db-47b3-8434-15766b009098" />
<img width="2854" height="1634" alt="Screenshot 2026-12-13 144957" src="https://github.com/user-attachments/assets/96e1b9a3-5a1f-4bc0-bcba-82d830f4b69c" />

- The nine columns names are; Id, firstname, lastname, room, totalprice, depositedpaid, checkin, checkout, status
- When you asked for fewer columns, did the number of rows change? Why, or why not? Each named column is linked to a value that shows how it was booked

## PART 2

| # | Query | Expected | Actual | Result |
|---|---|---|---|---|
| 1 | SELECT * FROM bookings WHERE room = 'Double'; | It should display all bookings for double rooms | All bookings for double rooms are displayed | Pass |
| 2 | SELECT * FROM bookings WHERE lastname = 'Okafor'; | It should display all bookings with the lastname OKafor | Two bookings displayed with lastname Okafor | Pass |
| 3 | SELECT * FROM bookings WHERE totalprice > 200 | It should display bookings cost more than 200 | Displayed five bookings that cost more than 200 | Pass |
| 4 | SELECT * FROM bookings WHERE status = 'cancelled' | It should display bookings with cancelled | Displayed two bookings with cancelled | Pass |
| 5 | SELECT * FROM bookings WHERE id = 99; | Nothing should appear | Nothing appeared | Pass |

- In question 5, what did the book show? Is that a problem with the book, or simply the answer? The book showed no results, so there were no bookings with ID 99.
- Run question 1 again, but type the room with a small d. What happens, and why? Nothing appeared, Because the text is case-sensitive, it must be written exactly as it appears in the table.

- <img width="2819" height="1373" alt="Screenshot 2026-12-13 151901" src="https://github.com/user-attachments/assets/33509a85-3a02-42fe-a9fc-0b9b81cbfaaa" />
- <img width="2859" height="1543" alt="Screenshot 2026-12-13 152216" src="https://github.com/user-attachments/assets/34d6bb13-ae2e-49dd-b9ad-3ae3f142bbd9" />
- <img width="2849" height="1617" alt="Screenshot 2026-12-13 154438" src="https://github.com/user-attachments/assets/22789fb7-eb02-4249-951a-d873d68906b0" />
- <img width="2819" height="1566" alt="Screenshot 2026-12-13 160557" src="https://github.com/user-attachments/assets/c1613b0a-3e81-4fc6-9bdc-8ed4fda0b27b" />
- <img width="2852" height="1627" alt="Screenshot 2026-12-13 162333" src="https://github.com/user-attachments/assets/779eda27-1fc3-4668-8df7-f8165942d62d" />

## PART 3
| # | Query | Expected | Actual | Result | Who is it? |
|---|---|---|---|---|---|
| 1 | SELECT * FROM bookings WHERE totalprice < 0 | 0 rows | A booking with totalprice -100 displayed | Fail | Funke Ade |
| 2 | SELECT * FROM bookings WHERE firstname = '' | 0 rows | A booking with no firstname displayed | Fail | Musa |
| 3 | SELECT * FROM bookings WHERE checkin > checkout | 0 rows | A booking with a checkout and checkin displayed | Fail | Tobi Lawal |





