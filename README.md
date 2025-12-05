# Tourism Management System

A comprehensive ASP.NET Core MVC application for managing tourism services including hotels, restaurants, tour guides, and trip bookings.

## Getting Started

Follow these instructions to set up and run the project on your local machine.

### Prerequisites

Before you begin, ensure you have the following installed:

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) or later
- [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) (Express Edition or higher)
- [Visual Studio 2022](https://visualstudio.microsoft.com/) or [Visual Studio Code](https://code.visualstudio.com/)
- (Optional) [SQL Server Management Studio (SSMS)](https://aka.ms/ssmsfullsetup) for database management

### Installation & Setup

#### 1. Clone the Repository

```bash
git clone <repository-url>
cd Tourism
```

#### 2. Configure Database Connection

Update the connection string in `appsettings.json` or `appsettings.Development.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=YOUR_SERVER_NAME;Database=TourismDB;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=True;"
  }
}
```

Replace `YOUR_SERVER_NAME` with your SQL Server instance name (e.g., `localhost`, `(localdb)\\mssqllocaldb`, or `.`).

#### 3. Restore NuGet Packages

```bash
dotnet restore
```

#### 4. Apply Database Migrations

Run the following commands to create and initialize the database:

```bash
dotnet ef database update
```

This will create the database and apply all existing migrations.

#### 5. Build the Project

```bash
dotnet build
```

#### 6. Run the Application

```bash
dotnet run
```

The application will start and be available at:

- **HTTPS**: https://localhost:5001
- **HTTP**: http://localhost:5000

(Port numbers may vary; check the console output for exact URLs)

### Project Structure

- **Controllers/** - MVC controllers for handling requests
- **Models/** - Entity models and DbContext
- **Views/** - Razor views for the UI
- **Repository/** - Repository pattern implementations
- **IRepository/** - Repository interfaces
- **ViewModel/** - View models for data transfer
- **Migrations/** - Entity Framework database migrations
- **wwwroot/** - Static files (CSS, JS, images)
- **Photos/** - Image assets for destinations and products

### Key Features

- **Admin Dashboard** - Manage users, destinations, and system settings
- **Hotel Management** - Book rooms and manage hotel services
- **Restaurant Management** - Reserve tables and order meals
- **Tour Guide Services** - Browse and book tour guides
- **Trip Booking System** - Create and manage trip packages
- **Merchant Dashboard** - Manage products and sales
- **Payment Processing** - Handle credit card transactions

### User Roles

The system supports multiple user roles:

- **Admin** - Full system access and management
- **Tourist** - Browse and book services
- **Hotel Owner** - Manage hotel properties
- **Restaurant Owner** - Manage restaurant services
- **Tour Guide** - Offer tour guide services
- **Merchant** - Sell products

### Development Commands

#### Create a New Migration

```bash
dotnet ef migrations add MigrationName
```

#### Update Database

```bash
dotnet ef database update
```

#### Rollback to a Specific Migration

```bash
dotnet ef database update PreviousMigrationName
```

#### Remove Last Migration (if not applied)

```bash
dotnet ef migrations remove
```

### Troubleshooting

#### Database Connection Issues

- Ensure SQL Server is running
- Verify your connection string is correct
- Check that your SQL Server allows remote connections

#### Migration Errors

- Delete the `Migrations` folder and recreate with `dotnet ef migrations add Initial`
- Ensure no other applications are using the database

#### Port Already in Use

- Change the port in `Properties/launchSettings.json`
- Or stop the process using the current port

### Additional Notes

- The application uses cookie-based authentication with a 7-day expiration
- Session timeout is set to 30 minutes
- Default login path: `/Home/ChooseLogin`
- Multiple Active Result Sets (MARS) is enabled for the database connection

### Support

For issues or questions, please contact the development team or create an issue in the repository.

---

**Last Updated**: December 2025
