# Drupal Module Development

This repository contains custom Drupal modules I developed from scratch during my internship at Etiya, with guidance from Etiya developers. The project focuses on data integration, content importing, and event management on the Drupal CMS.

These modules fetch news content from an external service and handle event registration on the Drupal CMS.

## Developed Modules

The project consists of three custom modules:

### 1. Custom Phone Importer (`custom_phone_importer`)
A data integration module that fetches phone and contact information from external services and securely integrates it into the Drupal system. It ensures that data coming from external sources is processed and stored systematically.

### 2. News Importer (`news_importer`)
An integration module that periodically retrieves news content from various external sources or APIs and automatically maps and imports them into the corresponding content types within Drupal.

### 3. Event Registration (`event_registration`)
A module dedicated to managing the end-to-end event registration workflow. It provides a registration form that validates phone number (11 digits), email, and first/last name, and stores registrations for listing and editing. There is no quota or capacity check.

## Key Features
* **External Service Integration:** Secure data communication and retrieval from external APIs and RESTful services.
* **Automated Content Import:** Processing raw data and converting it into Drupal nodes and entities for seamless integration.
* **Custom Registration Workflows:** Dynamic event-based registration forms and comprehensive attendee management.

## Technologies & Environment
* **Platform:** Drupal CMS
* **Language:** PHP
* **Core APIs:** REST API, Drupal Entity API, Form API

## Installation and Usage

1. Clone this repository:
   ```
   git clone https://github.com/mehmetgokgul/Drupal-Module-Development.git
   ```
2. Move the module folders (custom_phone_importer, news_importer, event_registration) to the web/modules/custom directory of your Drupal project.

3. Enable the modules via the Drupal administrative interface (Admin -> Extend) or by using Drush:
   ```
   drush en custom_phone_importer news_importer event_registration -y
   ```
4. Configure the necessary service endpoints and settings through the Drupal configuration interface.

## Developers
Developed by Mehmet Gökgül during the Etiya internship program, with guidance from Etiya developers.
