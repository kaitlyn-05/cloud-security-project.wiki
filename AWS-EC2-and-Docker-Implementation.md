# AWS EC2 and Docker Implementation Documentation
## Risk-Based Detection of Vulnerable and Malicious Dependencies in Cloud-Native Software Supply Chains

**Project Component:** Application Containerization and AWS Environment Setup  
**Platform:** AWS EC2 running Ubuntu  
**Application:** Study Room Site  
**Container Image:** `study-room-test:latest`  
**Status:** Docker build and local application response verified

---

## 1. Objective

The purpose of this implementation was to prepare an existing web application for container-based software supply-chain security analysis. The application is packaged into a Docker image so that its dependencies can be examined using tools such as Syft, Grype, and Trivy.

The work involved retrieving the project from GitHub, preparing a Dockerfile, installing application dependencies, resolving container configuration issues, and verifying that the application could run inside a Docker container on AWS EC2.

## 2. Project Environment

The project repository is named `cloud-security-project`. Its relevant structure includes:

```text
cloud-security-project/
├── .github/
│   └── workflows/
│       ├── Grype-Scan.yml
│       ├── SBOM-Generation.yml
│       └── Secuirty-scan.yml
├── Study-Room-Site-main/
│   ├── app.py
│   ├── detectionTest.py
│   ├── requirements.txt
│   ├── templates/
│   ├── static/
│   └── ...
├── run_grype/
├── Dockerfile
├── .gitignore
└── README.md
```

The repository also contains existing GitHub Actions workflow templates for security scanning and SBOM generation.

The application uses Python and Flask, with additional dependencies for cross-origin requests, database integration, and computer vision through OpenCV.

## 3. Connecting the GitHub Repository to AWS EC2

The GitHub repository and AWS EC2 instance are separate environments. The repository stores the source code, while EC2 provides a Linux environment where the application can be built and tested.

Git was checked and used to retrieve the repository onto the Ubuntu instance. The repository was available in the following directory:

```text
~/cloud-security-project
```

The Docker build was executed from the repository root. This is important because the Dockerfile references files inside the `Study-Room-Site-main` subdirectory.

## 4. Preparing the Python Dependencies

The application's `requirements.txt` file lists the Python packages needed to run the application.

The dependencies include:

| Package | Purpose |
|---|---|
| Flask | Web application framework |
| Flask-CORS | Cross-origin request handling |
| Flask-SQLAlchemy | Database integration |
| SQLAlchemy | Database toolkit and object-relational mapper |
| NumPy | Numerical computing |
| OpenCV (`opencv-python`) | Computer vision and image processing |
| Werkzeug | WSGI utilities and HTTP support |
| Jinja2 | HTML templating |
| Click | Command-line utilities |
| Blinker | Signaling support |
| itsdangerous | Data signing utilities |
| MarkupSafe | Safe string handling |
| typing-extensions | Additional typing features |

The original requirements file contained duplicate entries for the same dependencies. These duplicates were removed to make the file easier to maintain. The package versions were retained.

During the Docker build, pip successfully installed the listed Python packages.

## 5. Creating the Dockerfile

A file named `Dockerfile` was created in the root of the GitHub repository, alongside the `Study-Room-Site-main` directory.

The Dockerfile defines the environment and instructions for packaging the application.

The implemented configuration was:

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

# Install Linux libraries required by OpenCV
RUN apt-get update && apt-get install -y --no-install-recommends \
    libxcb1 \
    libgl1 \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY Study-Room-Site-main/requirements.txt ./requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# Copy application files
COPY Study-Room-Site-main/ ./

EXPOSE 5000

CMD ["python", "app.py"]
```

### Explanation of the Dockerfile

- `FROM python:3.12-slim` selects a lightweight Python base image.
- The environment variables prevent Python from writing bytecode files and enable unbuffered output.
- `WORKDIR /app` establishes the working directory inside the container.
- `apt-get` installs Linux libraries required by OpenCV.
- `COPY` transfers the dependency file and application source code into the image.
- `pip install` installs the Python dependencies.
- `EXPOSE 5000` documents a container port, although the Flask application actually listens on port 8000.
- `CMD` starts the application using Python.

**Port configuration note:** The application listens on port 8000. Therefore, the working Docker port mapping is `5000:8000`, regardless of the `EXPOSE 5000` declaration. The Dockerfile's exposed-port declaration can be updated to `EXPOSE 8000` for consistency.

## 6. Building the Docker Image

The Docker image was built from the root of the repository using:

```bash
sudo docker build -t study-room-test:latest .
```

### Initial permission issue

The first build attempt failed with a permission-denied error while accessing the Docker socket:

```text
permission denied while trying to connect to the docker API
```

This occurred because the Ubuntu user did not have permission to access the Docker daemon directly.

The problem was resolved by running Docker with `sudo`.

The Docker output also included a warning that the legacy builder is deprecated. This was a warning about Docker's build system, not the cause of the original permission error.

### Dependency installation

During the build, pip successfully installed the Python packages.

However, successful dependency installation alone did not establish that the application could start. A subsequent container run was necessary to test the application.

## 7. Resolving the OpenCV Library Error

The first container startup failed with:

```text
ImportError: libxcb.so.1: cannot open shared object file:
No such file or directory
```

The traceback showed that `app.py` imported `detectionTest.py`, which imported OpenCV through `cv2`.

Although the Python package was installed, the lightweight base image did not contain a required operating-system library.

The Dockerfile was updated to install the following packages:

- `libxcb1`
- `libgl1`
- `libglib2.0-0`

The image was rebuilt after updating the Dockerfile. This resolved the reported missing-library error, allowing Flask to start.

This demonstrates that containerization requires both Python package dependencies and compatible operating-system libraries.

## 8. Running the Container and Resolving Port Conflicts

The initial container command was:

```bash
sudo docker run --rm -p 5000:5000 study-room-test:latest
```

The application started, but Flask reported:

```text
Running on all addresses (0.0.0.0)
Running on http://127.0.0.1:8000
Running on http://172.17.0.2:8000
```

This revealed that Flask listens on port 8000, not port 5000 inside the container.

The original port mapping was therefore incorrect.

A second attempt used:

```bash
sudo docker run --rm -p 8000:8000 study-room-test:latest
```

That attempt failed because port 8000 on the EC2 host was already in use.

### Final working port mapping

The issue was resolved by using port 5000 on the host and port 8000 inside the container:

```bash
sudo docker run --rm -p 5000:8000 study-room-test:latest
```

The mapping has the following meaning:

| Port | Location | Purpose |
|---|---|---|
| 5000 | EC2 host | Receives incoming connections |
| 8000 | Docker container | Flask application's listening port |

The `--rm` option removes the container automatically when it stops. It does not remove the Docker image.

## 9. Verifying Application Functionality

With the container running, a second terminal session was opened to test the application from the EC2 host.

The following command was executed:

```bash
curl http://localhost:5000/
```

The application returned HTML containing:

- A Room Information heading
- A room number input field
- An availability input field
- A Submit button
- A link to clear stored data

The returned HTML confirmed that Flask was responding through the Docker port mapping.

### Verification result

**The Docker image built, the container started, and the application returned its homepage HTML through the EC2 host.**

This verifies basic application startup and HTTP response behavior. It does not yet establish that all application features, database operations, or external browser access work correctly.

## 10. Problems Encountered and Solutions

| Problem | Cause | Solution |
|---|---|---|
| Docker socket permission denied | Ubuntu user lacked permission to access Docker | Used `sudo` for Docker commands |
| Missing `libxcb.so.1` | OpenCV required a Linux library absent from the base image | Installed the required system libraries in the Dockerfile |
| Incorrect port mapping | Flask listened on port 8000 instead of 5000 | Mapped host port 5000 to container port 8000 |
| Port 8000 already in use | Another process or service occupied the host port | Used port 5000 on the host |
| Application testing required another terminal | The container occupied the initial terminal while running | Opened a second EC2 terminal and used `curl` |

## 11. Security and Operational Considerations

Several considerations remain important for the project:

1. **Development server:** Flask displayed a warning that its built-in server is intended for development. A production deployment should use an appropriate WSGI server.
2. **Container privileges:** Docker commands currently use `sudo`. The application itself should eventually run as a non-root user inside the container.
3. **Network exposure:** Successful local testing does not make the application publicly accessible. External access requires suitable AWS security group rules and a reachable public IP address. Port 5000 should not be exposed broadly or unnecessarily.
4. **Data persistence:** The `--rm` flag removes the container after it stops. Files written only inside the container may be lost. Persistent uploads or application data may require a mounted volume or external storage.
5. **Dependency security:** Installing the dependencies successfully does not mean they are free of vulnerabilities. Their security status must be assessed using the project's scanning tools.
6. **Image reproducibility:** The Python base image uses a version tag. For stronger reproducibility, the base image can eventually be pinned to a specific digest, and image builds can be tracked over time.

## 12. Current Project Status 
### Completed

- Retrieved the application source code onto AWS EC2.
- Prepared the Python dependency file.
- Created the Dockerfile in the repository root.
- Built the Docker image.
- Installed the required OpenCV system libraries.
- Resolved the Docker permission and port-mapping issues.
- Started the Flask application inside a container.
- Verified that the application returned HTML through `curl`.


## 13. Conclusion

This implementation established a working starting point for container-based supply-chain security analysis. The existing Study Room application was packaged into a Docker image and launched on AWS EC2. Several issues involving Docker permissions, operating-system libraries, and port mapping were identified and resolved.

The successful HTTP response confirms that the application can run in the current container environment. The next phase will use the container image as the target for SBOM generation and vulnerability scanning, providing data for the project's risk-based dependency analysis.
One detail worth correcting in the Dockerfile is EXPOSE 5000 to EXPOSE 8000, since Flask actually listens on port 8000. The working command -p 5000:8000 can remain unchanged.

