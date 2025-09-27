# H2 Database Console Access Guide

## Step-by-Step Instructions

### 1. Start the Application
```bash
mvn spring-boot:run
```

### 2. Access H2 Console
Open your browser and navigate to:
```
http://localhost:8080/h2-console
```

### 3. Login Credentials

#### For In-Memory Database (Default):
- **JDBC URL**: `jdbc:h2:mem:librarydb`
- **User Name**: `sa`
- **Password**: `password`
- **Driver Class**: `org.h2.Driver` (should auto-fill)

#### For File-Based Database (if enabled):
- **JDBC URL**: `jdbc:h2:file:./data/librarydb`
- **User Name**: `sa`
- **Password**: `password`
- **Driver Class**: `org.h2.Driver` (should auto-fill)

### 4. Connection Settings
Make sure these fields are set correctly in the H2 login screen:

| Field | Value |
|-------|-------|
| Saved Settings | Generic H2 (Embedded) |
| Setting Name | Generic H2 (Embedded) |
| Driver Class | org.h2.Driver |
| JDBC URL | jdbc:h2:mem:librarydb |
| User Name | sa |
| Password | password |

### 5. Common Issues and Solutions

#### Issue 1: "Database may be already in use"
**Solution**: Use the in-memory database URL: `jdbc:h2:mem:librarydb`

#### Issue 2: "Connection refused"
**Solution**: 
1. Ensure the application is running
2. Check if port 8080 is accessible
3. Verify H2 console is enabled in application.properties

#### Issue 3: "Wrong user name or password"
**Solution**: 
1. Use exact credentials: username=`sa`, password=`password`
2. Make sure there are no extra spaces

#### Issue 4: Blank/White screen
**Solution**: 
1. Clear browser cache
2. Try incognito/private browsing mode
3. Check browser console for JavaScript errors

### 6. Verify Database Tables

Once logged in, you should see these tables:
- `USERS`
- `BOOKS` 
- `CATEGORIES`
- `BOOK_TRANSACTIONS`

### 7. Sample Queries to Test

```sql
-- Check all tables
SELECT TABLE_NAME FROM INFORMATION_SCHEMA.TABLES WHERE TABLE_SCHEMA = 'PUBLIC';

-- View users
SELECT * FROM USERS;

-- View books
SELECT * FROM BOOKS;

-- View categories
SELECT * FROM CATEGORIES;

-- View transactions
SELECT * FROM BOOK_TRANSACTIONS;

-- Check user count
SELECT COUNT(*) as user_count FROM USERS;

-- Check book count by category
SELECT c.name as category, COUNT(b.id) as book_count 
FROM CATEGORIES c 
LEFT JOIN BOOKS b ON c.id = b.category_id 
GROUP BY c.name;
```

### 8. Alternative Access Methods

If the web console doesn't work, you can also connect using:

#### Using H2 Client Tools:
```bash
java -cp h2*.jar org.h2.tools.Shell
```

#### Using JDBC Connection String in Code:
```java
jdbc:h2:mem:librarydb;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE
```

### 9. Troubleshooting Checklist

- [ ] Application is running on port 8080
- [ ] H2 console is enabled (`spring.h2.console.enabled=true`)
- [ ] Using correct JDBC URL (`jdbc:h2:mem:librarydb`)
- [ ] Using correct credentials (sa/password)
- [ ] Browser allows iframe content
- [ ] No firewall blocking localhost:8080

### 10. Security Note

The H2 console is configured to work in development mode. For production:
- Disable H2 console (`spring.h2.console.enabled=false`)
- Use a production database (MySQL, PostgreSQL, etc.)
- Remove H2 console from security permitAll list
