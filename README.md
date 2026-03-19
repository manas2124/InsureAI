# Insurance Management System (Java)

A Java web application for managing insurance customers, policies, and claims.

## Tech Stack

- Java 19
- Maven (WAR packaging)
- JSP + Servlet (javax.servlet)
- Apache Tomcat 9
- JDBC-based database access

## Project Structure

- `src/main/java/com/ilp/ims/Bean` - Domain model classes
- `src/main/java/com/ilp/ims/Controller` - Servlet controllers
- `src/main/java/com/ilp/ims/DAO` - Data access layer
- `src/main/java/com/ilp/ims/Service` - Business service layer
- `src/main/java/com/ilp/ims/Util` - Utility classes (including DB connection)
- `src/main/webapp` - JSP views, static assets, and `WEB-INF/web.xml`

## Prerequisites

1. JDK 19 installed
2. Maven 3.8+ installed
3. Apache Tomcat 9 installed
4. Database server configured and reachable

## Build

Run from project root:

```bash
mvn clean package -DskipTests
```

Generated artifact:

- `target/insurance-management-1.0.war`

## Run on Tomcat

1. Build the project to generate the WAR file.
2. Copy `target/insurance-management-1.0.war` into Tomcat `webapps`.
3. Start Tomcat (`startup.bat` on Windows).
4. Open:

```text
http://localhost:8080/insurance-management-1.0/
```

Default welcome page is `Login.jsp` (configured in `web.xml`).

## Database Configuration

Database settings are currently hardcoded in:

- `src/main/java/com/ilp/ims/Util/DBConnection.java`

Current code points to Oracle:

- Driver: `oracle.jdbc.driver.OracleDriver`
- URL format: `jdbc:oracle:thin:@host:port:sid`

### Important Note

`pom.xml` currently includes MySQL connector dependency, while `DBConnection.java` is configured for Oracle. You should align these:

- Option A: Keep Oracle settings and add Oracle JDBC dependency/jar.
- Option B: Switch `DBConnection.java` to MySQL driver/url/credentials.

## Main Servlet Endpoints

Configured in `src/main/webapp/WEB-INF/web.xml`:

- `/ClaimController`
- `/LogInController`
- `/CustomerController`
- `/InsuranceController`

## Git Quick Start

If not already pushed:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## Troubleshooting

- If build fails, run `mvn -v` and verify Java version is 19.
- If app returns HTTP 500, check database driver, URL, username, password, and DB reachability.
- Use Tomcat logs (`logs/catalina*.log`) for runtime errors.

## License
This project is licensed under the MIT License.
