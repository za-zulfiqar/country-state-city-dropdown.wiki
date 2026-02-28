### Database, Tables schema:

Create Tables
`CREATE DATABASE location_db;`
`USE location_db;`

`CREATE TABLE countries (`
    `id INT AUTO_INCREMENT PRIMARY KEY,`
    `name VARCHAR(100) NOT NULL`
`);`

`CREATE TABLE states (`
    `id INT AUTO_INCREMENT PRIMARY KEY,`
    `country_id INT,`
    `name VARCHAR(100) NOT NULL,`
    `FOREIGN KEY (country_id) REFERENCES countries(id)`
`);`

`CREATE TABLE cities (`
    `id INT AUTO_INCREMENT PRIMARY KEY,`
    `state_id INT,`
    `name VARCHAR(100) NOT NULL,`
    `FOREIGN KEY (state_id) REFERENCES states(id)`
`);`

`CREATE TABLE postal_codes (`
    `id INT AUTO_INCREMENT PRIMARY KEY,`
    `city_id INT,`
    `postal_code VARCHAR(20) NOT NULL,`
    `FOREIGN KEY (city_id) REFERENCES cities(id)`
`);`

### Insert Sample Data

`INSERT INTO countries (name) VALUES ('Pakistan'), ('United Kingdom'),('United States');`

`INSERT INTO states (country_id, name) VALUES`
`(1, 'Punjab'),`
`(1, 'Sindh'),`
`(1, 'Khyber Pakhtunkhwa'),`
`(2, 'England'),`
`(2, 'Scotland'),`
`(2, 'Wales'),`
`(3, 'California'),`
`(3, 'Texas'),`
`(3, 'New York');`

`INSERT INTO cities (state_id, name) VALUES`
`(1, 'Lahore'),`
`(1, 'Rawalpindi'),`
`(2, 'Karachi'),`
`(2, 'Hyderabad'),`
`(3, 'Peshawar'),`
`(4, 'London'),`
`(4, 'Manchester'),`
`(5, 'Edinburgh'),`
`(6, 'Cardiff'),`
`(7, 'Los Angeles'),`
`(7, 'San Francisco'),`
`(8, 'Houston'),`
`(9, 'New York City');`

`INSERT INTO postal_codes (city_id, postal_code) VALUES`
`(1, '54000'),   -- Lahore`
`(2, '46000'),   -- Rawalpindi`
`(3, '74000'),   -- Karachi`
`(4, '71000'),   -- Hyderabad`
`(5, '25000'),   -- Peshawar`
`(6, 'EC1A 1BB'),  -- London`
`(7, 'M1 1AE'),    -- Manchester`
`(8, 'EH1 1YZ'),   -- Edinburgh`
`(9, 'CF10 1EP'),  -- Cardiff`
`(10, '90001'),   -- Los Angeles`
`(11, '94102'),   -- San Francisco`
`(12, '77001'),   -- Houston`
`(13, '10001');   -- New York City`



