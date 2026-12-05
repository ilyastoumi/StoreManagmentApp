# Store Management App

A Windows Forms application for managing a store's product inventory. It supports listing, searching, adding, updating, and deleting products. The interface uses Guna.UI2 controls and the application stores data in SQL Server LocalDB.

## Requirements

- Windows
- Visual Studio with .NET desktop development tools
- .NET Framework 4.7.2 targeting pack
- SQL Server Express LocalDB

## Setup

1. Clone or download this repository and open `StoreManagmentApp.slnx` in Visual Studio.
2. Restore the NuGet package for Guna.UI2 if prompted, then build the solution.
3. Create the LocalDB database and table expected by the app. In SQL Server Object Explorer or a SQL query window connected to `(localdb)\MSSQLLocalDB`, run:

   ```sql
   CREATE DATABASE StoreDB;
   GO
   USE StoreDB;
   GO
   CREATE TABLE Products (
	   ProductID INT IDENTITY(1,1) PRIMARY KEY,
	   ProductName NVARCHAR(200) NOT NULL,
	   Category NVARCHAR(100) NULL,
	   Price DECIMAL(18,2) NOT NULL,
	   StockQuantity INT NOT NULL
   );
   ```

4. Run the project from Visual Studio. The application connects using Windows authentication to `(localdb)\MSSQLLocalDB`, database `StoreDB`.

## Usage

- Enter product details and choose **Add** to create a product.
- Select a product in the grid to load its details, then choose **Update** or **Delete**.
- Use the search field to filter by product name or category.
- Choose **Clear** to reset the entry fields.

The form labels are in English, while the application's dialog messages are in Arabic.
