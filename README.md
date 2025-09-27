# Online Library Management System

A comprehensive online library management system built with Spring Boot that allows users to browse, borrow, and manage books with proper authentication and membership management.

## Features

### User Management
- **Guest and Logged-in Users**: Support for different user types with varying privileges
- **User Authentication**: JWT-based authentication system
- **Membership Management**: Track membership validity and expiration dates
- **User Profiles**: Detailed user information with borrowing history

### Book Management
- **Book Catalog**: Comprehensive book information including name, author, category, ISBN, publisher, etc.
- **Category Management**: Organize books by categories (Fiction, Science, Technology, etc.)
- **Book Status Tracking**: Available, Taken, Reserved, Maintenance statuses
- **Search Functionality**: Search books by name, author, category, or status

### Transaction Management
- **Book Borrowing**: Users can borrow books for specified days
- **Book Returns**: Track return dates and calculate fines for overdue books
- **Transaction History**: Complete history of all borrowing and return transactions
- **Overdue Management**: Automatic fine calculation for late returns

### Reporting
- **Category Statistics**: Analyze which categories are most popular
- **User Analytics**: Track user reading patterns and preferences
- **Borrowing Reports**: Detailed reports on book circulation

## API Endpoints

### Authentication APIs
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration

### User Management APIs
1. `GET /api/users` - Get list of all users with details
2. `GET /api/users/{id}` - Get specific user details with books read and current books
3. `GET /api/users/{id}/membership/check` - Check user membership validity
4. `PUT /api/users/{id}/membership/update` - Update user membership

### Book Management APIs
5. `GET /api/books` - Get list of all books with details by category/status/name/author
6. `POST /api/books` - Add book to library
7. `PUT /api/books/{id}/status` - Update book status once user takes or returns book
8. `GET /api/books/search` - Search books with multiple filters

### Transaction APIs
9. `POST /api/transactions/borrow` - Borrow a book (checks membership before allowing)
10. `POST /api/transactions/return` - Return a book
11. `GET /api/transactions/user/{userId}/history` - Get user's borrowing history

### Reporting APIs
12. `GET /api/reports/category-statistics` - Get category borrowing statistics with percentages

## Technology Stack

- **Backend**: Spring Boot 3.1.5
- **Database**: H2 (in-memory for development)
- **Security**: Spring Security with JWT
- **API Documentation**: Swagger/OpenAPI 3.0 with SpringDoc
- **JWT Security**: Secure 256-bit HMAC-SHA256 keys with environment-specific configuration
- **Build Tool**: Maven

## Getting Started

### Prerequisites
- Java 17 or higher
- Maven 3.6 or higher

### Running the Application

1. Clone the repository
2. Navigate to the project directory
3. Run the application:
   ```bash
   mvn spring-boot:run
   ```

4. The application will start on `http://localhost:8080`

### Database Configuration

#### Automatic Table Creation/Update
The application is configured to automatically create or update database tables using JPA/Hibernate DDL features:

- **`spring.jpa.hibernate.ddl-auto=update`** - Creates tables if they don't exist, updates schema if needed
- **`spring.jpa.generate-ddl=true`** - Enables DDL generation

#### Database Access
- **H2 Console**: `http://localhost:8080/h2-console`
- **JDBC URL**: `jdbc:h2:mem:librarydb` (in-memory) or `jdbc:h2:file:./data/librarydb` (file-based)
- **Username**: `sa`
- **Password**: `password`

#### H2 Console Login Steps:
1. Go to `http://localhost:8080/h2-console`
2. Ensure these settings:
   - **JDBC URL**: `jdbc:h2:mem:librarydb`
   - **User Name**: `sa`
   - **Password**: `password`
   - **Driver Class**: `org.h2.Driver`
3. Click "Connect"

#### Troubleshooting H2 Console:
- If login fails, verify the application is running
- Make sure to use the exact JDBC URL: `jdbc:h2:mem:librarydb`
- Clear browser cache if you see a blank screen
- Check the `H2_CONSOLE_GUIDE.md` file for detailed troubleshooting

#### DDL Options Available
- **`create`** - Drop and recreate tables on startup
- **`create-drop`** - Create tables on startup, drop on shutdown
- **`update`** - Update existing schema, create if doesn't exist (recommended)
- **`validate`** - Validate schema without changes (production)
- **`none`** - No DDL operations

#### Environment Profiles
- **Development**: Use `application-dev.properties` with `create-drop` for fresh data
- **Production**: Use `application-prod.properties` with `validate` for safety

### API Documentation
- Swagger UI: `http://localhost:8080/swagger-ui.html`
- OpenAPI JSON: `http://localhost:8080/v3/api-docs`
- OpenAPI YAML: `http://localhost:8080/v3/api-docs.yaml`

### Logging and Monitoring
- **Log Files Location**: `logs/` directory
  - `library-app.log` - All application logs
  - `library-app-error.log` - Error logs only
  - `library-app-api.log` - API request/response logs
- **Console Logs**: Colored output with timestamps
- **Log Levels**: DEBUG, INFO, WARN, ERROR with different configurations per package

### Default Users
The application comes with pre-populated data:

**Admin User:**
- Email: `admin@library.com`
- Password: `admin123`

**Regular Users:**
- Email: `john@example.com`, Password: `password123`
- Email: `jane@example.com`, Password: `password123`
- Email: `guest@example.com`, Password: `guest123` (Guest user)

## API Usage Examples

### Login
```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "john@example.com", "password": "password123"}'
```

### Get All Books
```bash
curl -X GET http://localhost:8080/api/books \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### Borrow a Book
```bash
curl -X POST http://localhost:8080/api/transactions/borrow \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{"userId": 1, "bookId": 1, "borrowDays": 14}'
```

### Search Books
```bash
curl -X GET "http://localhost:8080/api/books/search?name=Harry&author=Rowling&status=AVAILABLE" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### Using Swagger UI
1. Start the application
2. Navigate to `http://localhost:8080/swagger-ui.html`
3. Click on "Authorize" button
4. Enter `Bearer YOUR_JWT_TOKEN` (get token from login endpoint)
5. Test all APIs directly from the browser interface

## Logging Features Implemented

### Comprehensive Logging System ✅
- ✅ **Global Exception Handler** - Catches and logs all exceptions with detailed context
- ✅ **AOP-based Method Logging** - Automatic logging for all controller, service, and repository methods
- ✅ **Request/Response Filter** - Logs all HTTP requests and responses with timing
- ✅ **Multiple Log Files** - Separate files for different log types (API, Error, General)
- ✅ **Structured Logging** - Consistent log format with timestamps, thread info, and request IDs
- ✅ **Performance Monitoring** - Logs method execution times and slow operations
- ✅ **Security Event Logging** - Tracks authentication attempts and security events
- ✅ **Business Event Logging** - Logs important business operations (user creation, book borrowing, etc.)
- ✅ **Custom Exception Types** - Library-specific exceptions with proper error codes
- ✅ **Sensitive Data Protection** - Automatically hides passwords and sensitive information in logs

### Log Categories
- **API Logs**: All HTTP requests/responses with timing and status codes
- **Service Logs**: Business logic operations and method calls
- **Security Logs**: Authentication, authorization, and security events
- **Error Logs**: All exceptions and errors with full stack traces
- **Performance Logs**: Slow operations and execution timing
- **Database Logs**: SQL queries and database operations

## Key Features Implemented

### Simple APIs ✅
1. ✅ Get list of all users with details
2. ✅ Get list of all books with details by category/status/name/author  
3. ✅ Login user (name, email, password, membership months)
4. ✅ Add book to library
5. ✅ Update book status once user takes or returns book
6. ✅ Check/Update user membership validity

### Complex APIs ✅
7. ✅ Before letting user take the book, check user membership and show message, update user and book status
8. ✅ Get specific user details with books read by that user earlier and current book
9. ✅ Get details of which category books are read by most users (in percentage for reporting)

## Database Schema

### Users Table
- User information with membership details
- Support for Guest and Logged-in user types
- Membership validity tracking

### Books Table  
- Complete book information
- Category association
- Status tracking (Available/Taken/Reserved/Maintenance)

### Categories Table
- Book categorization
- Category-wise statistics

### Book Transactions Table
- Complete transaction history
- Borrowing and return tracking
- Fine calculation for overdue books

## Business Logic

### Membership Validation
- Users must have valid membership to borrow books
- Automatic membership expiry checking
- Membership extension functionality

### Book Borrowing Rules
- Maximum 5 books per user
- Configurable borrowing period
- Automatic status updates

### Fine Calculation
- $1 per day for overdue books
- Automatic fine calculation on return

## Security Features

- JWT-based authentication
- Password encryption using BCrypt
- Role-based access control
- CORS configuration for web clients

## Future Enhancements

- Email notifications for due dates
- Book reservations
- Multiple book copies management
- Advanced reporting dashboard
- Mobile app integration
- Payment gateway for fines
