# The Masjid: A Community Service Hub

A Blazor Server-side application designed to serve as a central digital hub for an Islamic community. Inspired by the traditional role of a masjid as a social and administrative center, this platform provides essential services to connect and empower community members.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Prerequisites](#prerequisites)
- [Setup Instructions](#setup-instructions)
- [Authors](#authors)
- [Contributing](#contributing)
- [License](#license)

---

## Project Overview

"The Masjid" is a comprehensive community service application built with Blazor Server-side. It digitizes key functions of a community center, providing a centralized platform for communication, commerce, fundraising, and volunteer coordination. The application is a testament to the community-centric ethos of Islamic society, leveraging modern technology to enhance connectivity and mutual support.

---

## Key Features

The application is structured around four core modules, each designed to meet a specific community need:

1.  **Chatting:** A real-time communication platform allowing community members to connect with each other. It facilitates open discussions, group chats, and direct messaging, helping to build stronger bonds and improve information flow within the community.

2.  **E-commerce Store:** An integrated marketplace where community members can buy and sell goods. This module supports local businesses and artisans, providing a platform for economic activity and community-supported commerce.

3.  **Donations:** A secure and straightforward system for accepting donations. The module simplifies the process of fundraising for community projects, charitable causes, and operational needs, ensuring transparency and ease of use.

4.  **Volunteers:** A dedicated module for coordinating volunteer efforts. Community leaders can post volunteer opportunities for various events, services, or projects, and members can easily sign up, track their hours, and contribute their time and skills to the community.

---

## Technology Stack

-   **Frontend:** Blazor Server-Side
-   **Backend:** ASP.NET Core
-   **Framework:** .NET
-   **Database:** Microsoft SQL Server
-   **Other Libraries:** Entity Framework Core (for data access), SignalR (for real-time features)

---

## Prerequisites

Before you begin, ensure you have the following installed on your machine:

-   [.NET SDK](https://dotnet.microsoft.com/download) (Version 8.0 or higher)
-   [Visual Studio](https://visualstudio.microsoft.com/) or [Visual Studio Code](https://code.visualstudio.com/) with the C# extension.
-   [Microsoft SQL Server Management Studio](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms) (SSMS) (Version 19.0.2 or higher)

---

## Setup Instructions

Follow these steps to get the project running locally on your machine.

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/sabbas-ctrl/The-Masjid-Community-Hub.git](https://github.com/sabbas-ctrl/The-Masjid-Community-Hub.git)
    cd The-Masjid-Community-Hub
    ```

2.  **Restore NuGet packages:**
    Open the solution in Visual Studio or run the following command in the terminal from the project's root directory:
    ```bash
    dotnet restore
    ```

3.  **Database Setup:**
    -   Open `appsettings.json` in the main project folder.
    -   Update the `ConnectionStrings` section with your database connection string.
    -   *Example for SQL Server:*
        ```json
        "ConnectionStrings": {
          "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=TheMasjidDb;Trusted_Connection=True;MultipleActiveResultSets=true"
        }
        ```
    -   Run database migrations to create the necessary tables:
    ```bash
    dotnet ef database update
    ```

4.  **Run the application:**
    Start the application from Visual Studio by pressing F5, or use the command line:
    ```bash
    dotnet watch run
    ```
    The application will be accessible at `https://localhost:5001` or the specified port.

---

## Authors

* **Sabbas Ahmad**
* **Syed Wasif Ali Shah**

---

## Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

---
