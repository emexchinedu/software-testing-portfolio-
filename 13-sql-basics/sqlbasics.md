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

- <img width="2864" height="1638" alt="Screenshot 2026-12-13 163426" src="https://github.com/user-attachments/assets/4a71bf4d-a565-45b8-bc23-f2b846c5ca4b" />
- <img width="2847" height="1643" alt="Screenshot 2026-12-13 163509" src="https://github.com/user-attachments/assets/e8def9e8-427d-49d9-917e-c86eb324c46e" />
- <img width="2864" height="1622" alt="Screenshot 2026-12-13 170108" src="https://github.com/user-attachments/assets/81ab026e-bea2-48b7-8c19-f1d6c0625e73" />

- Ask the book for any booking with a price of exactly 0. What did you find? Is it a bug, or a question for the team? Say why in one sentence? Its a bug, A booking shouldn’t be saved in the system until a payment or deposit has been made.
- Ask the book for every booking where the first name is Ada and the last name is Okafor. How many rows? Look at every box in those rows. What do you notice? Which smart guessing word is this (Empty, Wrong, Edge, Weird, Twice, Interrupt, Device)? Bug, or question for the team? There are two rows with the same booking details. I noticed that “Smart Guessing” appears twice. I have a question for the team.

- <img width="2863" height="1636" alt="Screenshot 2026-12-13 171644" src="https://github.com/user-attachments/assets/b4de10b4-b0bb-43f9-b682-c8b9a7b3f99e" />
- <img width="2866" height="1645" alt="Screenshot 2026-12-13 172648" src="https://github.com/user-attachments/assets/969195b5-7ce6-40d8-bfd0-956307c1b0f1" />

| Title | Query | Expected | Actual | Priority | 
|-|-|-|-|-|
| Any booking with a price below zero | SELECT * FROM bookings WHERE totalprice < 0 | No rows should be displayed, and it must not be possible to save the item to the system | Highest |

- <img width="2864" height="1638" alt="Screenshot 2026-12-13 163426" src="https://github.com/user-attachments/assets/1971ab7c-af6a-4715-8d57-fbe1c993003a" />

  ## PART 4
  
| # | Query | Expected | Actual | Result |
|---|---|---|---|---|
| 1 | SELECT * FROM bookings WHERE depositpaid = 'no' AND status = 'confirmed'; | Bookings with no deposit should appear | five bookings with no deposit displayed | Pass |
| 2 | SELECT * FROM bookings WHERE room = 'Suite' AND totalprice = 900 | Bookings with suite and less 900 should appear | three bookings with the query displayed | Pass |
| 3 | SELECT firstname, totalprice FROM bookings ORDER BY totalprice ASC; | Bookings showing from the cheapest price should display | 12 bookings showing from cheapest price displayed | Pass |
| 4 | SELECT COUNT (*) FROM bookings WHERE status = 'cancelled' | A Number should display | 2 displayed | Pass |
| 5 | SELECT COUNT (*) FROM bookings WHERE room = 'Suite' | A number should display | 3 displayed | Pass |

<img width="2845" height="1648" alt="Screenshot 2026-12-13 181625" src="https://github.com/user-attachments/assets/71a23e22-052c-4fe6-ba6d-4a884fb6392a" />
<img width="2875" height="1541" alt="Screenshot 2026-12-13 181552" src="https://github.com/user-attachments/assets/478d67bc-9553-4053-ac48-263b46f0a791" />
<img width="2852" height="1641" alt="Screenshot 2026-12-13 183421" src="https://github.com/user-attachments/assets/1db48ad9-c82b-4724-90be-a265e91c8674" />
<img width="2819" height="1625" alt="Screenshot 2026-12-13 185131" src="https://github.com/user-attachments/assets/75a05ebf-f514-42ac-9c7a-62c4ef856203" />
<img width="2835" height="1632" alt="Screenshot 2026-12-13 185033" src="https://github.com/user-attachments/assets/63dffbd8-bf75-4a5a-9598-90054f01b63f" />

- The front desk screen says “3 cancelled bookings”. What does the book say? What would you do? The book confirms that two were cancelled. I need to check with the front desk and the postman. If they confirm that three were cancelled, I’ll report it as a bug.
- A tester checks the database even when the response is **200 OK** to confirm that the record was actually saved correctly and that no data is missing.











