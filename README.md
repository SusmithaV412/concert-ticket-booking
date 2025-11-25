🎟️ CONCERT TICKET BOOKING:

   A GUI-based concert ticket booking application built using Python, Tkinter, CSV, and Pillow for image handling. 
This project allows users to sign up / log in, choose a concert, view seat availability, select seats by tier (VIP/Gold/Silver), and confirm booking. Bookings are saved in CSV files.


📌 FEATURES

🔐 User Authentication:
1. Create an account
2. Login using username & password
3. Duplicate usernames are prevented

🎤 Concert Selection:
1. Choose from multiple concerts
2. Artist posters displayed using Pillow
3. Available concerts:
         Vijay Antony
         Hip Hop Tamizha
         Anirudh
         Yuvan X STR

🎫 Seat Booking System:
1. Three seating tiers:
       I. VIP
      II. Gold
     III. Silver
2. Each tier has 10 seats
3. Booked seats shown in red
4. Available seats shown in gray
5. Selected seats shown in green
6. Max 10 seats per tier

💾 CSV Storage
1. users.csv → Stores user accounts
2. concert_bookings.csv → Stores booking history
3. Handles missing/incorrect file formats safely

📸 Screenshots

🔐 Login / Signup Page
<img width="1116" height="622" alt="image" src="https://github.com/user-attachments/assets/8f571e27-cb24-483e-a985-859cb7ab1829" />

🎤 Concert Selection Screen
<img width="1115" height="550" alt="image" src="https://github.com/user-attachments/assets/af885078-496c-4c7b-8927-906adbea097e" />

🪑 Seat Selection Screen
<img width="1116" height="621" alt="image" src="https://github.com/user-attachments/assets/868cfb22-7b95-4d99-b21a-b64baec0a6f3" />

✅ Booking Confirmation Popup
<img width="896" height="647" alt="image" src="https://github.com/user-attachments/assets/66be7c19-046f-46dd-b208-95b8738f9d9c" />



🛠️ TECHNOLOGIES USED
1. Python 3
2. Tkinter (GUI)
3. Pillow / PIL
4. CSV module
5. OOP + Error handling

📂 FILE STRUCTURE

project/
│-- concert_bookings.csv
│-- users.csv
│-- vijay.jpg
│-- hip.jpg
│-- anirudh.jpg
│-- str.jpg
│-- concert.py
│-- README.md

▶️ HOW TO RUN THE PROJECT

1️. Install dependencies:
       pip install pillow

2️. Run the app:
      python concert_app.py

📝 FUTURE IMPROVEMENTS
1. Add payment gateway
2. Add QR code ticket generation
3. Admin panel for viewing bookings
4. Better seat visualization
5. Dark/Light theme

🙌 Author:
Susmitha
First-year M.Sc Data Science student | CIT
Passionate about Python, UI/UX, and real-world applications ✨
