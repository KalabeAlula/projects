# Requirements Document

## Introduction

This document specifies requirements for an inventory management mobile application built with Expo React Native and Supabase. The application enables users to manage inventory items including creating, viewing, updating, and deleting items with associated images. The system does not require user authentication and focuses on efficient data management with proper error handling and responsive UI.

## Glossary

- **Inventory_System**: The complete mobile application built with Expo React Native
- **Database**: Supabase PostgreSQL database storing inventory item records
- **Storage_Service**: Supabase Storage bucket service for storing item images
- **Inventory_Item**: A record containing name, description, quantity, price, and image URL
- **Image_URL**: A reference path to an image file stored in Storage_Service
- **Data_Cache**: TanStack Query cache storing fetched inventory data
- **User**: A person operating the mobile application

## Requirements

### Requirement 1: Display Inventory Items

**User Story:** As a user, I want to view all inventory items in a list, so that I can see what items are currently in the system.

#### Acceptance Criteria

1. WHEN the inventory list screen loads, THE Inventory_System SHALL fetch all Inventory_Items from the Database within 2 seconds
2. WHEN the inventory list screen loads, THE Inventory_System SHALL display each Inventory_Item showing its image (100x100 pixels minimum), name, quantity formatted as integer, and price formatted as currency with 2 decimal places
3. WHEN the Database contains zero Inventory_Items, THE Inventory_System SHALL display the message "No inventory items found. Tap + to add your first item"
4. WHILE data is loading, THE Inventory_System SHALL display a loading indicator within 100 milliseconds of initiating the fetch
5. IF fetching Inventory_Items fails due to network error, THEN THE Inventory_System SHALL display the message "Unable to load inventory. Check your connection." with a "Retry" button
6. IF fetching Inventory_Items fails due to server error, THEN THE Inventory_System SHALL display the message "Server error. Please try again later." with a "Retry" button
7. IF the Database fetch exceeds 30 seconds without response, THEN THE Inventory_System SHALL display the message "Request timed out. Please try again." with a "Retry" button

### Requirement 2: Create Inventory Items

**User Story:** As a user, I want to create new inventory items with details and images, so that I can add items to the system.

#### Acceptance Criteria

1. THE Inventory_System SHALL provide a form with fields for name (maximum 200 characters), description (maximum 2000 characters), quantity (non-negative integer, maximum 999999), price (non-negative decimal with 2 decimal places, maximum 999999.99), and image (optional, JPEG or PNG format, maximum 5 MB)
2. WHEN the user submits the form with name field empty, THE Inventory_System SHALL display an error message indicating that name is required and prevent submission
3. WHEN the user submits the form with name exceeding 200 characters, THE Inventory_System SHALL display an error message indicating the character limit and prevent submission
4. WHEN the user submits the form with quantity that is negative or exceeds 999999, THE Inventory_System SHALL display an error message indicating valid range and prevent submission
5. WHEN the user submits the form with price that is negative or exceeds 999999.99 or has more than 2 decimal places, THE Inventory_System SHALL display an error message indicating valid format and prevent submission
6. WHEN the user submits the form with an image that exceeds 5 MB or is not JPEG or PNG format, THE Inventory_System SHALL display an error message indicating allowed formats and size limit and prevent submission
7. WHEN the user submits a valid Inventory_Item with an image, THE Inventory_System SHALL upload the image to Storage_Service
8. WHEN the image upload succeeds, THE Inventory_System SHALL save the Inventory_Item with the Image_URL to the Database
9. WHEN the Inventory_Item is saved successfully, THE Inventory_System SHALL invalidate the Data_Cache and navigate to the inventory list
10. IF the image upload fails, THEN THE Inventory_System SHALL display an error message indicating upload failure and prevent Database save
11. IF the Database save fails, THEN THE Inventory_System SHALL display an error message indicating save failure and retain the form data
12. WHILE the create operation is processing, THE Inventory_System SHALL display a loading indicator and disable the submit button

### Requirement 3: Update Inventory Items

**User Story:** As a user, I want to edit existing inventory items, so that I can keep item information current.

#### Acceptance Criteria

1. WHEN the user selects an Inventory_Item, THE Inventory_System SHALL display a form pre-populated with the item's current data within 500 milliseconds
2. WHEN the user edits name, description, quantity, price, or image fields, THE Inventory_System SHALL allow changes
3. WHEN the user submits updates with name exceeding 200 characters, THE Inventory_System SHALL display the error message "Name must not exceed 200 characters" and prevent submission
4. WHEN the user submits updates with quantity outside the range 0 to 999999, THE Inventory_System SHALL display the error message "Quantity must be between 0 and 999999" and prevent submission
5. WHEN the user submits updates with price outside the range 0.01 to 999999.99 or with more than 2 decimal places, THE Inventory_System SHALL display the error message "Price must be between 0.01 and 999999.99 with up to 2 decimal places" and prevent submission
6. WHEN the user submits updates with a new image exceeding 5 MB or not in JPEG/PNG format, THE Inventory_System SHALL display the error message "Image must be JPEG or PNG format and not exceed 5 MB" and prevent submission
7. WHEN the user updates an Inventory_Item with a new image, THE Inventory_System SHALL upload the new image to Storage_Service
8. WHEN the new image upload succeeds, THE Inventory_System SHALL delete the previous image from Storage_Service
9. WHEN the Inventory_Item update is saved, THE Inventory_System SHALL update the Database record with new values
10. WHEN the update succeeds, THE Inventory_System SHALL invalidate the Data_Cache and navigate to the inventory list
11. IF the selected Inventory_Item does not exist in the Database, THEN THE Inventory_System SHALL display the error message "Item not found. It may have been deleted." and navigate to the inventory list
12. IF the new image upload fails, THEN THE Inventory_System SHALL display the error message "Image upload failed. Please try again." and retain the existing Image_URL
13. IF the Database update fails, THEN THE Inventory_System SHALL display the error message "Failed to save changes. Please try again." and retain the form data
14. WHILE the update operation is processing, THE Inventory_System SHALL display a loading indicator and disable the submit button

### Requirement 4: Delete Inventory Items

**User Story:** As a user, I want to delete inventory items, so that I can remove items that are no longer needed.

#### Acceptance Criteria

1. WHEN the user initiates deletion of an Inventory_Item, THE Inventory_System SHALL prompt for confirmation with the message "Are you sure you want to delete this item?" and provide "Cancel" and "Delete" buttons
2. WHEN the user confirms deletion, THE Inventory_System SHALL delete the Inventory_Item from the Database within 5 seconds
3. WHEN the Database deletion succeeds, THE Inventory_System SHALL delete the associated image from Storage_Service
4. WHEN both deletions succeed, THE Inventory_System SHALL invalidate the Data_Cache and display a success message "Item deleted successfully" for 2 seconds
5. WHEN the user cancels the deletion confirmation, THE Inventory_System SHALL close the confirmation prompt and retain the Inventory_Item
6. IF the Inventory_Item has no associated image in Storage_Service, THE Inventory_System SHALL complete the deletion after removing the Database record
7. IF the Database deletion fails, THEN THE Inventory_System SHALL display the error message "Failed to delete item. Please try again." and retain the Inventory_Item
8. IF the Storage_Service deletion fails after Database deletion succeeds, THEN THE Inventory_System SHALL complete the operation and invalidate the Data_Cache
9. WHILE the delete operation is processing, THE Inventory_System SHALL display a loading indicator

### Requirement 5: Image Upload and Display

**User Story:** As a user, I want to upload and view images for inventory items, so that I can visually identify items.

#### Acceptance Criteria

1. THE Inventory_System SHALL allow the user to select images from the device gallery or camera, with a maximum of 5 images per Inventory_Item
2. WHEN an image is selected, THE Inventory_System SHALL display a preview of the image within 500 milliseconds
3. WHEN the user selects an image file that is not JPEG, PNG, or WebP format, THE Inventory_System SHALL display the error message "Only JPEG, PNG, and WebP image formats are supported" and prevent selection
4. WHEN the user selects an image exceeding 10 MB, THE Inventory_System SHALL display the error message "Image size must not exceed 10 MB" and prevent selection
5. THE Inventory_System SHALL upload images to Storage_Service with unique filenames containing a UUID and timestamp
6. WHEN uploading an image to Storage_Service, IF the upload does not complete within 30 seconds, THEN THE Inventory_System SHALL display the error message "Upload timed out. Please try again with a smaller image or check your connection"
7. WHEN retrieving Inventory_Items, THE Inventory_System SHALL construct public URLs from Image_URLs using the Storage_Service public URL API
8. WHEN displaying an image, THE Inventory_System SHALL maintain the original aspect ratio and display a loading indicator while the image loads
9. IF an image does not load within 10 seconds, THEN THE Inventory_System SHALL display a placeholder image with a "broken image" icon
10. IF retrieving an image from Storage_Service fails with a 404 error, THEN THE Inventory_System SHALL display a placeholder image with a "broken image" icon

### Requirement 6: Database Schema and Storage Setup

**User Story:** As a developer, I want a properly configured Supabase backend, so that the application can store and retrieve data reliably.

#### Acceptance Criteria

1. THE Database SHALL contain an inventory_items table with columns: id (UUID primary key), name (VARCHAR 200 NOT NULL), description (TEXT up to 2000 characters), quantity (INTEGER CHECK >= 0 AND <= 999999), price (NUMERIC(8,2) CHECK >= 0.01 AND <= 999999.99), image_url (TEXT), created_at (TIMESTAMPTZ DEFAULT NOW()), and updated_at (TIMESTAMPTZ DEFAULT NOW())
2. THE Database SHALL enforce a unique identifier using the id column as the primary key for each Inventory_Item
3. THE Database SHALL automatically set created_at to the current timestamp when a new Inventory_Item is inserted
4. THE Database SHALL automatically update updated_at to the current timestamp when an Inventory_Item is modified
5. THE Storage_Service SHALL provide a public bucket named "inventory-images" with public read access and authenticated write access
6. THE Database SHALL enforce Row Level Security policies allowing SELECT, INSERT, UPDATE, and DELETE operations without authentication requirements
7. IF an INSERT or UPDATE operation attempts to set quantity to a negative value or greater than 999999, THEN THE Database SHALL reject the operation with a constraint violation error
8. IF an INSERT or UPDATE operation attempts to set price to a negative value, greater than 999999.99, or with more than 2 decimal places, THEN THE Database SHALL reject the operation with a constraint violation error

### Requirement 7: Data Fetching and Caching

**User Story:** As a user, I want the app to load data efficiently and update immediately after changes, so that I have a responsive experience.

#### Acceptance Criteria

1. WHEN the Inventory_System fetches Inventory_Items from the Database, THE fetch operation SHALL complete within 2 seconds under normal network conditions
2. WHEN an Inventory_Item fetch operation succeeds, THE Inventory_System SHALL update the UI with the fetched data within 500 milliseconds
3. WHEN a create, update, or delete operation succeeds, THE Inventory_System SHALL refresh the inventory list within 500 milliseconds
4. WHEN the Inventory_System is offline, THE Inventory_System SHALL display cached data if available and show an indicator that the data may be stale
5. IF a fetch operation fails due to network error, THEN THE Inventory_System SHALL display the error message "Unable to fetch data. Check your connection." and provide a "Retry" button
6. IF a mutation (create, update, delete) fails, THEN THE Inventory_System SHALL revert any optimistic UI updates and display an error message indicating the failure
7. THE Inventory_System SHALL mark cached inventory data as stale after 60 seconds and automatically refetch when the screen regains focus

### Requirement 8: Error Handling and User Feedback

**User Story:** As a user, I want clear feedback on all operations, so that I understand what is happening and can respond to errors.

#### Acceptance Criteria

1. WHEN any operation begins processing, THE Inventory_System SHALL display a loading indicator within 100 milliseconds
2. WHEN an operation succeeds, THE Inventory_System SHALL display a success indicator for 2 seconds
3. IF any operation exceeds 30 seconds without completion, THEN THE Inventory_System SHALL display the error message "Operation timed out. Please try again."
4. IF a network error occurs during any operation, THEN THE Inventory_System SHALL display an error message containing the text "network" or "connection" and provide a "Retry" button
5. IF a validation error occurs, THEN THE Inventory_System SHALL display an error message indicating which field failed validation and the expected format
6. IF a server error (5xx status code) occurs, THEN THE Inventory_System SHALL display the error message "Server error. Please try again later."
7. WHEN any error occurs, THE Inventory_System SHALL provide a "Retry" button or other actionable next step within the error message display

### Requirement 9: User Interface Design

**User Story:** As a user, I want a clean and intuitive interface, so that I can efficiently manage inventory.

#### Acceptance Criteria

1. THE Inventory_System SHALL use the same color palette, typography, and spacing values across all screens (list, create, edit)
2. THE Inventory_System SHALL render readable layouts on screen widths from 320 pixels to 1920 pixels
3. THE Inventory_System SHALL provide navigation buttons or links labeled "Add Item", "Edit", "Delete", and "Back" to move between list, create, and edit screens
4. THE Inventory_System SHALL use numeric keyboards for quantity and price fields, text keyboards for name and description fields, and image pickers for image fields
5. WHEN a form field contains invalid input, THE Inventory_System SHALL display an error message below the field within 100 milliseconds of validation
6. WHEN a form field contains valid input after being invalid, THE Inventory_System SHALL display a success indicator (such as a green checkmark) within 100 milliseconds
7. THE Inventory_System SHALL ensure all touch targets (buttons, input fields, interactive elements) are at least 44 pixels by 44 pixels
8. THE Inventory_System SHALL use heading text at least 18 pixels in size, body text at least 14 pixels in size, and maintain clear visual separation between sections using spacing or dividers

### Requirement 10: Type Safety and Code Quality

**User Story:** As a developer, I want type-safe code with proper structure, so that the application is maintainable and reliable.

#### Acceptance Criteria

1. THE Inventory_System SHALL use TypeScript with strict mode enabled (strict: true in tsconfig.json) for all application code
2. THE Inventory_System SHALL define a TypeScript interface named InventoryItem with properties: id (string), name (string), description (string), quantity (number), price (number), image_url (string | null), created_at (string), updated_at (string)
3. THE Inventory_System SHALL define TypeScript types or interfaces for all Supabase query results, mutation parameters, and error responses
4. WHEN the user submits a form with name field empty, THE Inventory_System SHALL validate and reject with error message "Name is required"
5. WHEN the user submits a form with quantity less than 0 or greater than 999999, THE Inventory_System SHALL validate and reject with error message "Quantity must be between 0 and 999999"
6. WHEN the user submits a form with price less than 0.01 or greater than 999999.99, THE Inventory_System SHALL validate and reject with error message "Price must be between 0.01 and 999999.99"
7. WHEN the user submits a form with name exceeding 200 characters, THE Inventory_System SHALL validate and reject with error message "Name must not exceed 200 characters"
8. WHEN the user submits a form with description exceeding 2000 characters, THE Inventory_System SHALL validate and reject with error message "Description must not exceed 2000 characters"
