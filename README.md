# Authenticated MVC App

This is a .NET MVC application that demonstrates user authentication and authorization using ASP.NET Identity.

## Features

- User Registration
- User Login & Logout
- Authentication using ASP.NET Identity
- Authorization (restrict access to authenticated users)
- Password validation
- Session management
- Display logged-in user information

## Technologies Used

- ASP.NET MVC
- C#
- Entity Framework
- ASP.NET Identity
- SQL Server / LocalDB

## Getting Started

### Prerequisites

- Visual Studio 2026
- .NET Framework / .NET SDK installed
- SQL Server or LocalDB

### Installation

1. Clone the repository:

2. Open the solution file in Visual Studio.

3. Restore NuGet packages.

4. Update the connection string in `Web.config` if needed.

5. Run the application.

## Project Structure

- `Controllers/` → Handles user requests (Account, Home, etc.)
- `Models/` → Contains application models and view models
- `Views/` → UI pages (Login, Register, etc.)
- `App_Start/` → Configuration files (Identity, Startup)
- `Scripts/` → JavaScript libraries
- `Content/` → CSS and styling

## Authentication Flow

1. User registers with email and password.
2. Credentials are stored securely (hashed).
3. User logs in using registered credentials.
4. System validates and creates authentication session.
5. Authorized users can access protected pages.

## Authorization

- صفحات معينة تتطلب تسجيل الدخول
- يتم استخدام `[Authorize]` attribute لحماية الـ Controllers أو Actions

## Future Improvements

- Email verification
- Password reset functionality
- Social login (Google, Facebook, GitHub)
- Role-based authorization (Admin/User)

## License

This project is for educational purposes.

## Author

- Moaaz
