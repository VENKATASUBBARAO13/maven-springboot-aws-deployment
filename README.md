# Apache Maven | Spring Boot Application Deployment on AWS

![Maven](https://img.shields.io/badge/Apache_Maven-C71A36?logo=apachemaven&logoColor=white)
![Java](https://img.shields.io/badge/Java-11%20%7C%2017-orange)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-2.7.17-6DB33F?logo=springboot&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20RDS-232F3E)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)

## Project Overview

This repository documents my hands-on Apache Maven practice using an existing Java Spring Boot student management application. The exercise covers dependency management, Java compilation, JAR packaging and deployment of a three-tier application on AWS using separate EC2 instances and an Amazon RDS MySQL database.

### Application Source Code

The application used for this practice is available in the following repository:

**[Java-springboot-project — View source code](https://github.com/VENKATASUBBARAO13/Java-springboot-project)**

The source repository contains the Spring Boot backend, Python Streamlit frontend and supporting deployment files. This repository focuses on the Maven build and manual AWS deployment practice rather than original application development.

## Architecture

```mermaid
flowchart LR
    U[User / Browser] -->|HTTP 8501| F[EC2 Frontend - Streamlit]
    F -->|REST API 8084| B[EC2 Backend - Spring Boot]
    B -->|MySQL 3306| R[(Amazon RDS MySQL)]
    G[GitHub Source Code] --> M[Apache Maven Build]
    M -->|Executable JAR| B
```

## Technologies Used

| Technology | Purpose |
| --- | --- |
| Apache Maven | Dependency management, compilation, testing and packaging |
| Java | Backend build and runtime |
| Spring Boot | REST API and application logic |
| Python / Streamlit | Web frontend |
| Amazon EC2 | Separate frontend and backend servers |
| Amazon RDS / MySQL | Persistent student data |
| Git / GitHub | Application source code |

## Step-by-Step Implementation

The steps below reconstruct the practice from the existing documentation, application configuration and lab results. Replace placeholders with your own lab values.

### Step 1 — Create the RDS MySQL database

- Open the AWS RDS console and create a MySQL database instance.
- Select an appropriate lab instance class (the practice used `db.t4g.micro`).
- Configure credentials securely and wait until the database status is **Available**.
- Copy the RDS endpoint. The application uses the `datastore` schema and can create it if the database user has permission.
- Allow inbound TCP **3306** on the RDS security group from the backend EC2 security group only.

### Step 2 — Launch and configure EC2 instances

Create two Linux EC2 instances, `backend-server` and `frontend-server`, with appropriate VPC connectivity.

| Destination | Port | Allowed source |
| --- | --- | --- |
| Frontend EC2 | 8501 | Trusted client IP |
| Backend EC2 | 8084 | Frontend EC2 security group |
| RDS MySQL | 3306 | Backend EC2 security group |

Use EC2 Instance Connect or approved SSH access to administer the instances. Avoid exposing the backend and database publicly.

On the backend server, install Git, a compatible JDK and Maven using your Linux distribution's package manager. The application POM targets Java 11; JDK 17 can also compile Java 11 code.

```bash
git --version
java -version
mvn -version
```

### Step 3 — Clone the Spring Boot application

On the backend server:

```bash
git clone https://github.com/VENKATASUBBARAO13/Java-springboot-project.git
cd Java-springboot-project/backend
ls
cat pom.xml
```

The [backend POM](https://github.com/VENKATASUBBARAO13/Java-springboot-project/blob/main/backend/pom.xml) defines the application coordinates, Java version, dependencies and Maven build plugins.

| Property | Value |
| --- | --- |
| Group ID | `com.datastore` |
| Artifact ID | `datastore` |
| Version | `0.0.7` |
| Spring Boot | `2.7.17` |
| Java target | `11` |

### Step 4 — Configure database environment variables

Run the following on the backend server from the backend directory:

```bash
export MYSQL_HOST='YOUR_RDS_ENDPOINT'
export MYSQL_USERNAME='YOUR_DB_USERNAME'
read -rs -p 'Database password: ' MYSQL_PASSWORD
echo
export MYSQL_PASSWORD

mkdir -p "$HOME/datastore-logs"
export LOG_FILE_PATH="$HOME/datastore-logs/datastore.log"
```

These variable names match the application's configuration. MySQL port `3306` and schema `datastore` are defined in the source application properties. Do not commit real passwords or endpoints to GitHub.

### Step 5 — Build the application using Maven

```bash
mvn clean package
```

Maven resolves dependencies, compiles source code, runs tests and packages the Spring Boot application. The application includes a Spring context test, which may need working database access; configure the database before building and investigate any test failures.

Expected build result:

```text
[INFO] BUILD SUCCESS
```

The practice screenshots show a successful Maven build and repackaging of the application JAR.

### Step 6 — Inspect the generated build artifacts

```bash
ls -lh target/
find target -maxdepth 3 -type f
```

The Maven build generates the following artifacts:

```text
target/
├── classes/
├── test-classes/
├── generated-sources/
├── generated-test-sources/
├── maven-archiver/
├── maven-status/
├── datastore-0.0.7.jar
└── datastore-0.0.7.jar.original
```

The Spring Boot repackaged JAR contains the application and its runtime dependencies.

### Step 7 — Run the Spring Boot backend

From the backend directory, with the environment variables from Step 4 still set:

```bash
nohup java -jar target/datastore-0.0.7.jar --server.port=8084 \
  > "$HOME/datastore-logs/nohup.out" 2>&1 &

tail -f "$HOME/datastore-logs/nohup.out"
```

Once startup completes, open another terminal and verify the backend:

```bash
curl http://localhost:8084/actuator/health
curl http://localhost:8084/student/all
```

The backend listens on port **8084** and communicates with Amazon RDS MySQL.

### Step 8 — Configure the Streamlit frontend

On the separate frontend EC2 instance, install Git, Python 3 and pip if needed. Then run:

```bash
git clone https://github.com/VENKATASUBBARAO13/Java-springboot-project.git
cd Java-springboot-project/frontend

python3 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt

export API_URL='http://YOUR_BACKEND_PRIVATE_IP:8084'
streamlit run app.py --server.address 0.0.0.0 --server.port 8501
```

The `API_URL` environment variable directs frontend REST requests to the backend EC2 instance.

### Step 9 — Access and test the application

Open the following URL from an authorized browser:

```text
http://YOUR_FRONTEND_PUBLIC_IP:8501
```

1. Select **Add New Student**.
2. Enter a sample student name and age.
3. Submit the registration form and verify the success message.
4. Select **View All Students** and confirm the new record appears in the directory.

The practice demonstrated successful student registration and retrieval through the frontend, backend and database.

## Maven Commands

| Command | Description |
| --- | --- |
| `mvn -version` | Check the Maven and Java environment |
| `mvn validate` | Validate project configuration |
| `mvn compile` | Compile Java source code |
| `mvn test` | Run unit tests |
| `mvn package` | Package the compiled application |
| `mvn verify` | Run checks through the verify phase |
| `mvn install` | Install the artifact into the local Maven repository |
| `mvn clean` | Remove previous build output |
| `mvn clean package` | Clean, compile, test and package the application |

These commands are a lifecycle reference; the screenshots establish a successful packaged build, not that every listed command was executed.

## Standalone Maven Practice POM

The [pom.xml](./pom.xml) in this repository is a separate Maven fundamentals exercise. It uses Java 17 and the coordinates `com.tcs:project:0.0.1-SNAPSHOT`, with TestNG, MySQL Connector/J and Maven plugins.

For the student management web application, build using the source repository's **backend/pom.xml**, not this standalone POM. The standalone POM requires its corresponding Java source files to produce a usable application.

## Results

- Amazon RDS MySQL database provisioned and available.
- Maven build completed successfully with an executable Spring Boot JAR.
- Backend and frontend deployed on separate EC2 instances.
- Streamlit application accessed on port 8501.
- Student registration and directory retrieval demonstrated successfully.

## Key Learnings

- Maven project configuration and dependency management using `pom.xml`.
- Maven lifecycle, compilation and executable JAR packaging.
- Running a Java application on Linux using `nohup` and inspecting logs.
- Connecting a frontend, REST backend and MySQL database across AWS services.
- Validating an application through end-to-end create/read functionality.

## Troubleshooting

| Issue | Check |
| --- | --- |
| Maven or Java not found | Installation, PATH and JDK compatibility |
| Build failure | Maven logs, test failures and database connectivity |
| Backend fails to start | Environment variables, RDS access and application logs |
| Frontend cannot reach backend | API_URL, backend process, port 8084 and security groups |
| Browser cannot access frontend | Streamlit process and inbound port 8501 |

After the lab, stop application processes and remove unused AWS resources to avoid charges.

## References

- [Java Spring Boot application source](https://github.com/VENKATASUBBARAO13/Java-springboot-project)
- [Apache Maven documentation](https://maven.apache.org/guides/)
- [Spring Boot application configuration](https://github.com/VENKATASUBBARAO13/Java-springboot-project/blob/main/backend/src/main/resources/application.properties)

---

Hands-on practice focused on Maven, Java application builds and AWS deployment.
