# Country–State–City Cascading Dropdown (PHP + MySQL + AJAX)
## Introduction
The Country–State–City Cascading Dropdown is a dynamic web application built using PHP, MySQL, HTML, and JavaScript (AJAX) that demonstrates how to implement dependent (cascading) dropdown menus.

This project allows users to:
* Select a Country
* Automatically load its corresponding States
* Select a State to dynamically load related Cities
* Select a City to display its Postal / ZIP Codes

All dropdown updates happen without page reload using AJAX, providing a smooth and responsive user experience.

## Purpose of the Project
This project is designed to:
* Demonstrate relational database usage with foreign keys
* Show how to build dynamic dependent dropdowns
* Explain AJAX-based data fetching in PHP
* Provide a real-world example of location-based form selection
* Serve as a reusable template for registration forms, e-commerce checkout pages, and address management systems

## Technologies Used
* Frontend: HTML5, JavaScript (Fetch API)
* Backend: PHP
* Database: MySQL
* Communication: AJAX (asynchronous requests)

## How It Works
1. Countries are loaded from the database on page load.
1. When a country is selected, an AJAX request fetches related states.
1. When a state is selected, cities are dynamically retrieved.
1. When a city is selected, postal/ZIP codes are displayed.
1. Each level depends on the previous selection (cascading behavior).

## Key Features
* Multi-level dependent dropdown
* AJAX-based data loading
* Structured relational database design
* Lightweight and beginner-friendly
* Easy to integrate into larger projects

## Use Cases
* User registration forms
* Address forms
* E-commerce checkout systems
* Location management systems
* Educational PHP & AJAX learning projects
