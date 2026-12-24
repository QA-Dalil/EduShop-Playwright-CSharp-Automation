**Project status:** Initial setup complete; build passed. Playwright scenarios have not been implemented or executed. The existing MSTest method is an empty template.

<div align="center">

# EduShop Playwright C# Automation

**UI, API and hybrid testing with Playwright for .NET**

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-10-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-1.66.1-2EAD33?style=flat-square)
![MSTest](https://img.shields.io/badge/MSTest-4.0.2-512BD4?style=flat-square)
![NuGet](https://img.shields.io/badge/NuGet-004880?style=flat-square&logo=nuget&logoColor=white)

</div>

Playwright C# automation for [EduShop](https://github.com/BayanAlhassoun/E-Commerce-test-project-for-API---JMeter---Automation), built gradually with MSTest. The project currently contains the solution, package references and starter test files.

## Planned coverage

| Area | Scope | Status |
| --- | --- | --- |
| UI | Login, search, wishlist, checkout and customer admin-access rejection | Planned |
| API | Authentication, products, permissions and cart validation | Planned |
| Hybrid | API product setup and cleanup with UI search and price verification | Planned |
| Execution | Chromium, Firefox and WebKit settings, failure traces and screenshots | Planned |
| Comparison | Selenium vs Playwright, including sequential and parallel timings | Planned |

## Set up locally

1. Install **.NET 10 SDK** and clone this repository
2. Open `EduShopPlaywright.slnx` in Visual Studio, or run `dotnet restore`
3. Build with `dotnet build EduShopPlaywright.slnx`
4. In PowerShell, install browsers with `& .\bin\Debug\net10.0\playwright.ps1 install`

Build success verifies the starter project compiles; the empty template does not validate EduShop. Browser-specific run commands and reports will be added with the implemented scenarios.

## Project structure

```text
EduShopPlaywright.slnx    Visual Studio solution
EduShopPlaywright.csproj  .NET and NuGet configuration
MSTestSettings.cs        MSTest parallel execution configuration
Test1.cs                 Empty MSTest starter test
```

Build output, Visual Studio files and private session state are excluded through `.gitignore`.

Related work: [Selenium](https://github.com/QA-Dalil/EduShop-Selenium-CSharp-Automation) · [Manual & API](https://github.com/QA-Dalil/EduShop-QA-Testing) · [JMeter](https://github.com/QA-Dalil/EduShop-JMeter-Performance-Testing)
