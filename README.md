# 🏢 Enterprise Human Resource Management System (HRMS) – V2

[![.NET](https://img.shields.io/badge/.NET-8.0-blueviolet)](https://dotnet.microsoft.com/)
[![Database](https://img.shields.io/badge/Oracle-19c-red)](https://www.oracle.com/database/)
[![UI](https://img.shields.io/badge/DevExpress-24.1.4-orange)](https://www.devexpress.com/)
[![AI](https://img.shields.io/badge/AI-Ollama%20%2F%20Llama3-blue)](https://ollama.com/)
[![Architecture](https://img.shields.io/badge/Architecture-Three%20Layer-success)]()

> 🚀 **Version 2 (Improved & Modernized Edition)** of the Human Resource Management System.  
> This version is a complete architectural upgrade and modernization of the previous project.

🔎 **Previous Version (V1):**  
https://github.com/duy2k1lnbg/QuanLyNhanSu

---

## 📌 Overview

HRMS V2 is a modern enterprise desktop application built for medium-to-large organizations requiring:

- Structured employee lifecycle management  
- Hierarchical organizational control  
- Advanced RBAC (Role-Based Access Control)  
- High-performance Oracle database operations  
- Secure, fully private AI-powered HR assistance  

This version focuses on modernization, scalability, performance optimization, and secure AI deployment.

---

## 🔄 Improvements from V1

| Version 1 | Version 2 |
|------------|------------|
| Legacy .NET Framework | .NET 8 (LTS) |
| Basic layered structure | Enterprise Three-Layer Architecture |
| Traditional CRUD logic | Optimized EF Core 8 |
| No AI integration | On-Premise LLM Integration |
| Older UI implementation | DevExpress v24.1.4 |

---

## 🏗 System Architecture – Three-Layer (3-Tier)

The solution follows a traditional enterprise Three-Layer architecture:

```
HRMS.sln
│
├── HRMS.Presentation   (UI Layer - WinForms + DevExpress)
├── HRMS.BLL            (Business Logic Layer)
└── HRMS.DAL            (Data Access Layer - EF Core + Oracle)
```

### 1️⃣ Presentation Layer

**Responsibilities:**

- User interaction  
- Form navigation  
- Data binding  
- UI-based permission control  
- Calling business services  

**Technologies:**

- .NET 8 WinForms  
- DevExpress v24.1.4  
- Built-in Dependency Injection  

---

### 2️⃣ Business Logic Layer (BLL)

**Responsibilities:**

- Business rule enforcement  
- Validation logic  
- Workflow orchestration  
- RBAC permission validation  
- AI service coordination  
- Transaction handling  

**Core Services:**

- EmployeeService  
- DepartmentService  
- PermissionService  
- ReportService  
- AIService  

This layer acts as the system’s processing engine.

---

### 3️⃣ Data Access Layer (DAL)

**Responsibilities:**

- Database communication  
- Entity mapping  
- Query optimization  
- Transaction management  
- Repository pattern implementation  

**Technologies:**

- Entity Framework Core 8  
- Oracle Managed Data Access (ODP.NET Core)  
- Oracle Database 19c  

---

## 🛠 Technology Stack

| Category | Technology |
|------------|------------|
| Runtime | .NET 8 (LTS) |
| UI Framework | DevExpress WinForms v24.1.4 |
| Database | Oracle Database 19c |
| ORM | Entity Framework Core 8 |
| Architecture | Three-Layer (3-Tier) |
| Logging | Microsoft.Extensions.Logging |
| AI Runtime | Ollama (Local LLM Instance) |
| LLM Model | Llama 3 8B Instruct (q4_1 quantized) |

---

## 🔐 Core Features

### 👤 Employee Lifecycle Management
- Full CRUD operations  
- Soft delete strategy  
- Audit logging  
- Historical record tracking  

### 🏢 Organizational Structure Management
- Hierarchical department tree  
- Dynamic role assignment  
- Recursive hierarchy loading  
- Optimized structure queries  

### 🔐 RBAC (Role-Based Access Control)
- User → Group → Role → Permission → Function mapping  
- Function-level authorization  
- Report-level access control  
- Permission caching for high performance  

### 📊 Reporting & Export
- DevExpress XtraReport integration  
- Export to Excel, PDF, Word  
- Enterprise-ready reporting architecture  

### 🤖 Private AI Assistant (On-Premise)

AI is fully deployed locally:

- Runtime: Ollama  
- Model: `llama3:8b-instruct-q4_1`  
- Communication: Local HTTP  
- No external API calls  

**Capabilities:**

- HR performance summarization  
- Policy explanation  
- Internal HR Q&A automation  
- HR communication drafting  

All AI processing occurs within the internal network, ensuring complete data sovereignty.

---

## ⚙️ Installation & Setup

### 1️⃣ Prerequisites

- Visual Studio 2022 (17.8+)  
- .NET 8 SDK  
- Oracle Database 19c  
- ODP.NET Core  
- DevExpress v24.1.4  
- Ollama Runtime  

---

### 2️⃣ Database Configuration

Configure `appsettings.json`:

```json
{
  "ConnectionStrings": {
    "HRDbContext": "User Id=your_user;Password=your_password;Data Source=your_oracle_datasource"
  }
}
```

---

### 3️⃣ Run AI Model

```bash
ollama pull llama3:8b-instruct-q4_1
ollama run llama3:8b-instruct-q4_1
```

---

## 🚀 Engineering Highlights

- Complete modernization from V1 to V2  
- Enterprise Three-Layer Architecture implementation  
- EF Core 8 optimized for Oracle 19c  
- Advanced RBAC security model  
- On-Premise LLM integration (Zero cloud dependency)  
- Dependency Injection in WinForms (.NET 8)  
- Performance-focused permission caching  
- Production-grade DevExpress UI implementation  

---

## 🎯 Project Purpose

HRMS V2 demonstrates:

- Enterprise desktop system architecture  
- Secure AI deployment strategy  
- Scalable RBAC implementation  
- Modern .NET 8 migration strategy  
- Professional-grade WinForms engineering  

---

## 👨‍💻 Author

Nguyễn Thọ Duy  
Enterprise Software Developer  
Specializing in .NET, Oracle, DevExpress, and On-Premise AI Systems# HRMS
