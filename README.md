# StaySwift Hotel Reservation System 🏨

A full-stack web application for managing hotel room reservations, billing, and administration—developed using **ASP.NET MVC**, **Entity Framework Core**, and **SQL Server**. StaySwift provides distinct interfaces for customers, clerks, travel companies, and hotel managers.

## 📌 Features

### 🧑 Customer
- Register/login and manage profile
- Make, edit, or cancel reservations
- View booking history and statuses
- Optional card payment details during booking

### 🧑‍💼 Clerk
- Clerk login with dashboard access
- View all reservations (not customer-specific)
- Create new reservations for customers
- Perform check-ins and check-outs
- Late checkout billing support with extra charges
- Optional billing for restaurant, room service, laundry, etc.

### 🧳 Travel Company
- Register and login as a travel company
- Make block bookings with discount rates
- View billing details for all bookings

### 📊 Hotel Manager
- View revenue breakdown (Room Revenue + Block Booking Revenue)
- See all reservations with status: Pending / Checked-In / Checked-Out

---

## 🛠️ Tech Stack

- **Backend**: ASP.NET MVC 6 (C#)
- **Frontend**: Razor Views, HTML5, CSS3, Bootstrap 5
- **Database**: SQL Server with Entity Framework Core
- **Authentication**: Session-based login for each role
- **Billing**: Auto-calculation of total charges based on stay and optional services

---

## 📁 Project Structure

```bash
StaySwift/
├── Controllers/
│   ├── CustomerController.cs
│   ├── ClerkController.cs
│   ├── ReservationController.cs
│   ├── TravelCompanyController.cs
│   └── ManagerController.cs
│
├── Models/
│   ├── Reservation.cs
│   ├── Billing.cs
│   ├── BlockBooking.cs
│   ├── TravelCompany.cs
│   └── ViewModels/
│       ├── BlockBookingViewModel.cs
│       └── TravelCompanyRegisterViewModel.cs
│
├── Views/
│   ├── Customer/
│   ├── Clerk/
│   ├── TravelCompany/
│   ├── Manager/
│   └── Shared/
│
├── wwwroot/
│   ├── css/
│   ├── images/
│   └── js/
│
├── Data/
│   └── ApplicationDbContext.cs
├── Startup.cs / Program.cs
└── StaySwift.csproj
```

## 🔧 Setup Instructions
1. **Clone the repository**:
   ```bash
   git clone https://github.com/Um4r-Arafath/StaySwift-Hotel-Reservation-System.git
   cd StaySwift-Hotel-Reservation-System
    ```
2. **Configure the Database**:
- Update your connection string in `appsettings.json`:
    ```json
    "ConnectionStrings": {
        "DefaultConnection": "Server=YOUR_SERVER;Database=StaySwift;Trusted_Connection=True;"
    }
    ```
3. **Run Migrations(If needed)**:
    ```bash
    dotnet ef database update
    ```
4. **Run the Application**:
    ```bash
    dotnet run
    ```
5. **Access the Application**:
- Open your browser and navigate to `http://localhost:5000` or the port specified in your terminal.

## Acknowledgements
- Developed by Um4r Arafath, Anfal Ahamed, Rikaz Rizwan and Umar Fareed
- Bootstrap 5 for responsive UI
- Entity Framework Core for ORM

## 🚀 Future Enhancements
- Email confirmations for bookings
- Real-time availability calendar
- Role-based dashboards with analytics charts
- Payment gateway integration (Stripe/PayHere)

