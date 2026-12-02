# RentBridge-2026-2027
Final-year web development project- No. G157
# RentBridge

RentBridge is an equipment-rental website. It has three parts:

- **Frontend:** the website you open in your browser (React).
- **Backend:** the program that handles accounts, equipment, bookings, and payments (Java and Spring Boot).
- **Database:** PostgreSQL stores the information used by the backend.

Follow the steps below to run it on your computer.

## What you need to install

Install these programs first:

1. **Java 17 (JDK):** [Download Java](https://adoptium.net/temurin/releases/?version=17)
2. **Apache Maven 3.6.3 or newer:** [Install Maven](https://maven.apache.org/install.html)
3. **Node.js 18 or newer (npm 9 or newer comes with it):** [Download Node.js](https://nodejs.org/)
4. **A PostgreSQL database:** install [PostgreSQL](https://www.postgresql.org/download/) locally, or use a hosted PostgreSQL service such as [Supabase](https://supabase.com/). If you use Supabase, you do not need to install PostgreSQL on your computer.

After installing, open a new terminal and check that Java, Maven, and Node.js are available:

```text
java -version
mvn -version
node --version
npm --version
```

Java should report version 17, Node.js should report version 18 or newer, and npm should report version 9 or newer.

## Before you start: get a database

The backend needs a PostgreSQL database with the RentBridge tables already created. Supabase works because it provides a hosted PostgreSQL database; the other person's computer can connect to it over the internet. The project automatically updates some existing tables when it starts, but **it does not include the initial SQL script that creates all the main tables**.

Use either a prepared RentBridge database or ask the project owner for the database setup/export SQL file. A newly created, empty PostgreSQL database (including a new Supabase project) is not enough.

For Supabase, use a project you are authorized to access. In its dashboard, find the database connection details and use the host, port, database name, database username, and database password in `application.properties`. The URL should be in JDBC format, for example:

```properties
spring.datasource.url=jdbc:postgresql://YOUR_SUPABASE_HOST:5432/postgres?sslmode=require
spring.datasource.username=YOUR_DATABASE_USERNAME
spring.datasource.password=YOUR_DATABASE_PASSWORD
```

Use the exact connection details Supabase provides; some networks or project configurations may require its session-pooler details instead of the direct host. The backend needs the **database password**, not a Supabase `anon` or `service_role` API key. Keep all credentials private. If each person uses a separate Supabase project, the RentBridge tables must be set up in each one. Avoid pointing development copies at a production database.

If you have the setup SQL file, create a database (for example, `rentbridge`) locally or in Supabase, then follow the instructions provided with that file to load it.

## Get the project files

If you have a Git copy of the project, clone it and open the project folder that contains `frontend` and `springboot-backend`. If you received the project as a ZIP file, extract it and open that same folder.

The folder should look like this:

```text
RentBridge/
  frontend/
  springboot-backend/
  README.md
```

Open **two terminal windows** in this folder. You will run the backend in one and the frontend in the other.

## Set up the backend

The backend needs to know how to connect to your database and which payment keys to use.

1. In the first terminal, go into `springboot-backend`:

```text
cd springboot-backend
```

2. Copy the example settings file. Use the command for your terminal:

```powershell
# Windows PowerShell
Copy-Item src\main\resources\application.properties.example src\main\resources\application.properties
```

```bash
# macOS or Linux
cp src/main/resources/application.properties.example src/main/resources/application.properties
```

3. Open `application.properties` in a text editor. Replace the database placeholders and the JWT and Razorpay placeholders with your own settings:

```properties
server.port=5000
spring.datasource.url=jdbc:postgresql://localhost:5432/rentbridge
spring.datasource.username=YOUR_POSTGRES_USERNAME
spring.datasource.password=YOUR_POSTGRES_PASSWORD
jwt.secret=REPLACE_WITH_A_LONG_RANDOM_SECRET
razorpay.key.id=YOUR_RAZORPAY_TEST_KEY_ID
razorpay.key.secret=YOUR_RAZORPAY_TEST_KEY_SECRET
frontend.url=http://localhost:3000
```

Keep the other settings from the example file. If your database is hosted somewhere else, use the connection address and credentials provided by its owner instead of the localhost example.

For browsing the site, Razorpay test credentials are fine. Real payment processing requires valid Razorpay credentials. Never publish your passwords or secret keys, and do not commit `application.properties`.

4. Start the backend:

```text
mvn spring-boot:run
```

Leave this terminal open. The backend listens at `http://localhost:5000`.

## Set up the website

In the second terminal, from the project folder:

1. Go into `frontend`:

```text
cd frontend
```

2. Copy `.env.example` to `.env`. Use the command for your terminal:

```powershell
# Windows PowerShell
Copy-Item .env.example .env
```

```bash
# macOS or Linux
cp .env.example .env
```

3. Open `.env` and set `REACT_APP_RAZORPAY_KEY_ID` to the same Razorpay test key ID you used in the backend. The API address should be:

```text
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_RAZORPAY_KEY_ID=YOUR_RAZORPAY_TEST_KEY_ID
```

4. Install the website's packages and start it:

```text
npm install
npm start
```

Leave this terminal open too. Your browser should open the website at [http://localhost:3000](http://localhost:3000).

## Stop the project

Click each terminal window and press **Ctrl+C** to stop its program.

## If something goes wrong

- **`java`, `mvn`, or `npm` is not recognized:** install the program listed above, then close and reopen your terminal.
- **The backend cannot connect to PostgreSQL or Supabase:** check that the database is available, the host, port, database name, username and password are correct, and that your network allows the connection.
- **The backend reports a missing table:** the database does not have the required RentBridge tables. Ask the project owner for a prepared database or its initial SQL setup file.
- **The website cannot reach the backend:** make sure the backend is still running at port `5000` and that the API address in `frontend/.env` is `http://localhost:5000/api`.
- **Port 3000 or 5000 is already in use:** close the other program using that port, then start RentBridge again.
- **Payments do not work:** check that you used matching Razorpay test key IDs in both configuration files and valid test credentials in the backend.

## Useful commands

Run these from their respective folders:

```text
# In springboot-backend: compile the backend
mvn compile

# In frontend: create a production website build
npm run build
```
