# Smart Home Automation Simulator (Java)

## 1. Introduction

The Smart Home Automation Simulator is a simple Java console-based project that allows users to control different home devices using a menu.

In a real smart home, we can control devices like lights, fans, air conditioners, and cameras. This project simulates those operations through a command-line interface.

Users can turn devices ON or OFF, change fan speed, set AC temperature, and control camera recording.

## 2. Features

The project supports four different devices:

- **Light:** Turn the light ON or OFF.
- **Fan:** Turn the fan ON or OFF and change its speed (1–5).
- **AC:** Turn the AC ON or OFF and set the temperature (16–35°C).
- **Camera:** Turn the camera ON or OFF, start recording, and stop recording.

Additional feature:

- View the current status of all devices.
- Prevent unnecessary operations, such as starting camera recording when the camera is OFF.
- Display messages when a device is already ON or OFF.

## 3. How Does It Work?

When the program starts, it displays a main menu with six options:

1. Control Light
2. Control Fan
3. Control AC
4. Control Camera
5. View Device Status
6. Exit

The user selects a device by entering its corresponding number.

Each device has its own menu of operations.

For example, when the user selects the fan, the program displays options to turn it ON, turn it OFF, or change its speed.

After performing an operation, the program returns to the main menu.

The program continues running until the user selects the Exit option.

## 4. Object-Oriented Programming Concepts Used

This project demonstrates the basic concepts of Object-Oriented Programming (OOP) in Java.

### 1. Classes and Objects

A class is a blueprint used to create objects.

For example, `ControlLight`, `ControlFan`, `ControlAC`, and `ControlCamera` are classes.

Objects are created from these classes to control individual devices.

### 2. Inheritance

Inheritance allows one class to reuse the properties and methods of another class.

Here, `ControlDevice` is the parent class.

The following classes inherit from it:

- ControlLight
- ControlFan
- ControlAC
- ControlCamera

This allows all devices to reuse common properties and methods such as `isOn`, `turnOn()`, and `turnOff()`.

### 3. Method Overriding

Method overriding allows a child class to provide its own implementation of a method inherited from the parent class.

For example, the `ControlLight` class overrides `turnOn()` and `turnOff()` to display light-specific messages.

Other device classes also override methods to provide their own behavior.

### 4. Polymorphism

Polymorphism allows different objects to provide their own behavior through inherited methods.

For example, when `turnOn()` is called, each device executes its own implementation of that method.

The fan, AC, camera, and light can behave differently even though they share the same method name.

## 5. Java Concepts Used

- Classes and Objects
- Inheritance
- Method Overriding
- Polymorphism
- Methods
- Constructors (default constructors)
- Variables and Data Types
- Boolean Conditions
- If-Else Statements
- Switch Statements
- While Loops
- Scanner Class for User Input

## 6. How to Run the Project

### Requirements

- Java JDK installed on your computer.
- Any Java IDE or a code editor (IntelliJ IDEA, Eclipse, or VS Code).

### Steps

1. Clone or download this repository.
2. Open the project in your Java IDE.
3. Make sure the Java file is inside the `Projects` package.
4. Run the `SmartHomeMain` class.
5. Select the required options from the menu.

## 7. Example

```text
Smart Home Automation Simulator

Menu Selection:

1. Control Light
2. Control Fan
3. Control AC
4. Control Camera
5. View Device Status
6. Exit

Enter your choice: 2

1. Turn On
2. Turn Off
3. Set Speed
4. Exit

Select an action: 1

Fan is now On
```

## 8. Project Purpose

The main purpose of this project is to understand how Object-Oriented Programming concepts work in a practical Java application.

It demonstrates how common device operations can be organized using classes, inheritance, and method overriding while creating an interactive menu-driven program.

---

**Project Type:** Console-Based Java Application

**Language:** Java

**Concepts:** Object-Oriented Programming (OOP)
