# Java Web Application

A simple Spring Boot web application that you can access from your browser.

## Prerequisites

1. **Java Development Kit (JDK) 17 or higher**
   - Download from: https://adoptium.net/

2. **Maven** (build tool)
   - Download from: https://maven.apache.org/download.cgi
   - Or install via Chocolatey: `choco install maven`

## Project Structure

```
Claude/Java/
├── pom.xml                          # Maven configuration
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/webapp/
│       │       ├── WebApplication.java      # Main application
│       │       └── HomeController.java      # Web controller
│       └── resources/
│           └── templates/
│               └── index.html               # HTML page
```

## How to Run

1. **Navigate to the project directory:**
   ```bash
   cd /c/Users/VenkateshJoshi/Claude/Java
   ```

2. **Build and run the application:**
   ```bash
   mvn spring-boot:run
   ```

3. **Access from browser:**
   - Open your browser and go to: http://localhost:8080
   - You should see the welcome page

## Features

- **Home page** (`/`) - Shows welcome message
- **Greet page** (`/greet?name=YourName`) - Personalized greeting
- Interactive form to enter your name and get a greeting

## Stopping the Application

Press `Ctrl+C` in the terminal where the application is running.

## Build JAR file (optional)

To create a standalone JAR file:
```bash
mvn clean package
java -jar target/webapp-1.0.0.jar
```
