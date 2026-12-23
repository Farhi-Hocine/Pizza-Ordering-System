# Pizza Ordering System

A Windows Forms application for customizing pizza orders and calculating prices dynamically through an interactive desktop interface.

## Overview

This project implements a simple pizza ordering system using C# and Windows Forms.

Users can customize their pizza by selecting its size, crust type, toppings, and dining preference. The application automatically updates the order summary and calculates the total price based on the selected options.

The implementation focuses on modular code organization, reusable methods, event-driven programming, and keeping UI updates separate from calculation logic.
<img width="808" height="416" alt="Screenshot 2026-12-23 114122" src="https://github.com/user-attachments/assets/6d73e7a2-4ceb-4168-86f5-6a7f29de3bb2" />

<img width="803" height="410" alt="Screenshot 2026-12-23 114208" src="https://github.com/user-attachments/assets/71b3e421-b3db-49f6-acbb-afd381884812" />



## Features

- **Pizza Size Selection:** Choose between Small, Medium, and Large.
- **Crust Customization:** Select Thin or Thick Crust.
- **Toppings Selection:** Add multiple toppings, including extra cheese, onion, mushrooms, olives, tomatoes, and green peppers.
- **Dining Preference:** Choose between Eat In and Take Out.
- **Dynamic Price Calculation:** Automatically calculate the total based on selected options.
- **Order Summary:** Display the selected pizza configuration and its total price.
- **Order Confirmation:** Confirm an order before placing it.
- **Reset Functionality:** Restore the default configuration and enable ordering again.

## Approach & Structure

The implementation follows a modular approach, dividing the application into small methods responsible for specific operations.

### 1. Selection Management

Dedicated methods update the order summary whenever the user changes an option.

| Method | Responsibility |
|---|---|
| `UpdateSize()` | Updates the selected pizza size. |
| `UpdateToppings()` | Displays the selected toppings. |
| `UpdateCrust()` | Updates the crust type. |
| `UpdateWhereToEat()` | Updates the dining preference. |
| `UpdateOrderSummary()` | Coordinates all summary updates. |

### 2. Price Calculation

Price calculation is separated into smaller methods, making the implementation easier to understand and maintain.

| Method | Responsibility |
|---|---|
| `GetSelectedSizePrice()` | Retrieves the selected size price. |
| `CalculateToppingsPrice()` | Calculates the combined toppings price. |
| `GetSelectedCrutPrice()` | Retrieves the selected crust price. |
| `CalculateTotalPrice()` | Combines the different price components. |
| `UpdateTotalPrice()` | Displays the calculated total. |

Prices are stored in the controls' `Tag` properties, avoiding the need to hardcode individual prices inside the calculation methods.

### 3. Order Management

- `btnOrderPizza_Click()` handles order confirmation and locks the selection controls after a successful order.
- `ResetForm()` restores the default selections and re-enables the interface.

### 4. Event-Driven Programming

The application uses Windows Forms events to respond to user interactions.

`CheckedChanged` events trigger the appropriate update methods whenever a radio button or checkbox changes state.

This approach keeps event handlers simple while centralizing the actual application logic in reusable methods.

## Design Principles

The implementation emphasizes:

- **Divide and Conquer:** Split the application into smaller, manageable operations.
- **Single Responsibility:** Give each method a clear and specific purpose.
- **Code Reusability:** Reuse update and calculation methods across multiple events.
- **Readability:** Use descriptive method names and organized code sections.
- **Maintainability:** Keep price calculations independent from UI presentation.
- **Complexity Control:** Avoid unnecessary duplication and simplify application logic.

## Key Outcomes

- Implemented an interactive pizza customization interface.
- Practiced handling multiple RadioButtons and CheckBoxes.
- Applied event-driven programming using `CheckedChanged` events.
- Implemented dynamic calculations using control properties.
- Organized pricing logic into independent and reusable methods.
- Implemented order confirmation and form reset operations.
- Practiced coordinating multiple UI components through shared methods.

## Technologies

- C#
- .NET Framework
- Windows Forms
- Visual Studio

## What This Is Not

- Not a database-backed ordering platform.
- Not an online food delivery application.
- Not a complete restaurant management system.
- Not an application implementing payment processing or order persistence.

The current implementation focuses on pizza customization, price calculation, and desktop UI interactions.

---

**Focus:** Clean Code · Modularity · Reusability · Event-Driven Programming · Windows Forms
