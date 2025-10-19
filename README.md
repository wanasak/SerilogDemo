# SerilogDemo

A demonstration project showcasing Serilog integration in .NET Core applications.

## Overview

This project demonstrates how to implement structured logging using Serilog in a .NET Core application. Serilog is a powerful logging library that provides structured event data and flexible output formatting.

## Features

- Structured logging with Serilog
- Multiple sink configurations (Console, File, etc.)
- Log enrichment with contextual information
- Configuration through appsettings.json
- Best practices for logging in .NET Core applications

## Getting Started

### Prerequisites

- .NET 9.0 SDK or higher
- Visual Studio 2022 or Visual Studio Code

### Installation

1. Clone the repository
```bash
git clone <repository-url>
cd SerilogDemo
```

2. Restore dependencies
```bash
dotnet restore
```

3. Run the application
```bash
dotnet run
```

## Configuration

Serilog is configured in `appsettings.json`. You can customize:
- Minimum log levels
- Output sinks (Console, File, etc.)
- Log formatting
- Enrichers

## Usage

The demo includes examples of:
- Basic logging (Information, Warning, Error, etc.)
- Structured logging with properties
- Exception logging
- Contextual logging with enrichers

## License

This project is for demonstration purposes.

