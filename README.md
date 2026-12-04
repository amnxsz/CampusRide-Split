# CampusRide Split

## ICT602 Mobile Technology and Development Individual Assignment

### Project Overview

CampusRide Split is an Android application developed to help university students split shared ride, fuel, toll, and campus travel expenses fairly among passengers.

The application calculates each passenger's exact share based on the total trip cost, number of riders, and optional tip or extra charges, and provides clear payment breakdowns for group trips.

---

# Problem Statement

Many university students rely on carpooling, e-hailing, and shared inter-campus trips to commute between residential colleges, classes, and home.

After completing a shared ride, students often struggle to quickly calculate equal or custom cost splits, track who owes how much, and share payment breakdowns cleanly in group chats.

This application helps students calculate shared travel expenses accurately and encourages transparent cost-sharing for campus life.

---

# Objectives

- Calculate total trip cost and per-person split amount accurately.
- Categorize trip expense levels and provide cost-saving travel tips.
- Validate user inputs to prevent calculation errors.
- Store trip split calculation history using SharedPreferences.
- Allow users to share trip split summaries via Android Share Intent.

---

# Features

## Ride Cost Split Calculation

Formula:

Total Cost = Base Fare + Fuel / Toll Charges + Extra Charges

Per Person Share = Total Cost / Number of Passengers

---

## Trip Cost Level Detection

### Budget-Friendly

Per Person Share less than RM10.00

Recommendation:

Great value! Keep carpooling to save on daily campus travel.

---

### Moderate

Per Person Share between RM10.00 and RM25.00

Recommendation:

Reasonable split. Consider sharing rides during peak hours to reduce costs.

---

### High

Per Person Share more than RM25.00

Recommendation:

High travel cost. Plan group trips in advance or compare public transit options.

---

## Input Validation

The application prevents:

- Empty input fields
- Invalid numeric values
- Zero or negative passenger counts

Error messages are displayed directly on invalid input fields.

---

## SharedPreferences Storage

Stores:

- Latest trip total and per-person share
- Trip cost status and recommendation
- Recent ride split calculation records

---

## Trip Split History

Users can view:

- Latest split result
- Previous ride calculations
- Cost recommendation history

---

## Share Result

Users can share ride split summaries using Android Share Intent.

Supported applications include:

- WhatsApp
- Telegram
- Gmail
- Other Android applications

---

## About Screen

Displays:

- Application information
- Key features
- Student information
- GitHub repository link

---

# Technologies Used

- Kotlin
- Android Studio
- SharedPreferences
- Android Intent
- Material Components

---

# Installation Guide

1. Download or clone the repository.

2. Open Android Studio.

3. Select:

File → Open

4. Open the project folder (`CampusRideSplit`).

5. Wait for Gradle Sync.

6. Connect an Android Emulator or physical Android Device.

7. Click Run.

---

# Application Screens

## Main Screen

Description:

Users enter trip destination/details, base fare, toll/fuel charges, and number of passengers.

Screenshot:<img width="325" height="736" alt="Screenshot 2026-12-05 011148" src="https://github.com/user-attachments/assets/2c1a77ea-11ea-4015-8897-091aba415ec6" />




---

## Result Screen

Description:

Displays total ride cost, per-person share, cost level status, and travel recommendation.

Screenshot:<img width="321" height="181" alt="Screenshot 2026-12-05 011346" src="https://github.com/user-attachments/assets/cf45685e-a6b6-4635-becb-04562397b56a" />


---

## History Screen

Description:

Displays latest split result and previous campus ride calculation history.

Screenshot:<img width="322" height="311" alt="Screenshot 2026-12-05 011426" src="https://github.com/user-attachments/assets/11a94b82-253c-432a-98d5-60e9efd71188" />


---

## About Screen

Description:

Displays project and student information.

Screenshot:<img width="320" height="317" alt="Screenshot 2026-12-05 011458" src="https://github.com/user-attachments/assets/3bc7358e-7d17-4cd1-bc42-39af7ff2b0dc" />


---

# Testing

## Normal Test Cases

### Test Case 1

Input

Total Trip Cost = RM40.00

Passengers = 4

Expected Result

Per Person Share = RM10.00

Status = Moderate

Recommendation = Reasonable split. Consider sharing rides during peak hours to reduce costs.

Result

PASS

---

### Test Case 2

Input

Total Trip Cost = RM24.00

Passengers = 4

Expected Result

Per Person Share = RM6.00

Status = Budget-Friendly

Recommendation = Great value! Keep carpooling to save on daily campus travel.

Result

PASS

---

### Test Case 3

Input

Total Trip Cost = RM90.00

Passengers = 3

Expected Result

Per Person Share = RM30.00

Status = High

Recommendation = High travel cost. Plan group trips in advance or compare public transit options.

Result

PASS

---

### Test Case 4

Input

Total Trip Cost = RM50.00

Passengers = 2

Expected Result

Per Person Share = RM25.00

Status = Moderate

Recommendation = Reasonable split. Consider sharing rides during peak hours to reduce costs.

Result

PASS

---

## Boundary Test Cases

### Test Case 5

Input

Total Trip Cost = RM10.00

Passengers = 1

Expected Result

Per Person Share = RM10.00

Status = Moderate

Recommendation = Reasonable split. Consider sharing rides during peak hours to reduce costs.

Result

PASS

---

### Test Case 6

Input

Total Trip Cost = RM0.00

Passengers = 1

Expected Result

Per Person Share = RM0.00

Status = Budget-Friendly

Recommendation = Great value! Keep carpooling to save on daily campus travel.

Result

PASS

---

## Invalid Test Cases

### Test Case 7

Input

Total Trip Cost = RM40.00

Passengers = empty

Expected Result

The error message "Please enter number of passengers" is displayed under the Passengers field with a red exclamation mark.

Result

PASS

---

### Test Case 8

Input

Total Trip Cost = empty

Passengers = 3

Expected Result

The error message "Please enter trip cost" is displayed under the Trip Cost field with a red exclamation mark.

Result

PASS

---

# Future Improvements

- Dark Mode Support
- Custom Unequal Split by Percentage or Item
- DuitNow QR / Payment Status Tracker per Rider
- Firebase Cloud Sync for Group Trips
- PDF / Receipt Export

---

# GitHub Repository

Repository Link:

https://github.com/amnxsz/CampusRide-Split

---

# Student Information

Name: MUHAMMAD AIMAN BIN MANSUR

Student ID: [Enter Your UiTM Student ID]

Group: [Enter Your Group, e.g., CS2703B1]

Programme: CS270

Course: ICT602 Mobile Technology and Development

---

# Copyright

© 2026 CampusRide Split

Developed for ICT602 Mobile Technology and Development.
