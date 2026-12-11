# Implementation Plan: Inventory Management Mobile Application

## Overview

This plan implements a full-featured inventory management mobile application using Expo React Native and Supabase. The implementation follows a layered architecture with clear separation between UI, business logic, and data access layers. The plan includes comprehensive validation, error handling, property-based testing for core functions, and integration with Supabase for database and storage operations.

## Tasks

- [x] 1. Set up project infrastructure and core dependencies
  - Initialize Expo project with TypeScript and strict mode enabled
  - Install and configure TanStack Query v5, Supabase client, AsyncStorage
  - Install fast-check for property-based testing
  - Configure TypeScript with strict: true in tsconfig.json
  - Set up environment variables for Supabase URL and anon key
  - _Requirements: 10.1_

- [x] 2. Configure Supabase backend (database and storage)
  - [x] 2.1 Create database schema and RLS policies
    - Create inventory_items table with all columns (id, name, description, quantity, price, image_url, created_at, updated_at)
    - Add database constraints for quantity (0-999999) and price (0.01-999999.99, 2 decimal places)
    - Create trigger for auto-updating updated_at column
    - Enable Row Level Security with public policies for SELECT, INSERT, UPDATE, DELETE
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.6, 6.7, 6.8_

  - [x] 2.2 Configure storage bucket for images
    - Create public storage bucket named "inventory-images"
    - Set up storage policies for public read, insert, and delete access
    - _Requirements: 6.5_

- [x] 3. Create TypeScript interfaces and data models
  - Define InventoryItem interface matching database schema
  - Define CreateItemInput and UpdateItemInput interfaces
  - Define ImageFile interface for Expo ImagePicker
  - Define ValidationError and FormErrors interfaces
  - _Requirements: 10.2, 10.3_

- [ ] 4. Implement validation utility functions
  - [x] 4.1 Create name validation function
    - Implement validateName function with length checks (1-200 characters)
    - Return appropriate error messages for empty or too-long names
    - _Requirements: 2.2, 2.3, 10.4, 10.7_

  - [ ]\* 4.2 Write property test for name validation
    - **Property 3: Name length validation correctly classifies all strings**
    - **Validates: Requirements 2.2, 2.3, 10.4, 10.7**

  - [x] 4.3 Create quantity validation function
    - Implement validateQuantity function with range checks (0-999999)
    - Return appropriate error message for out-of-range values
    - _Requirements: 2.4, 10.5_

  - [ ]\* 4.4 Write property test for quantity validation
    - **Property 4: Quantity range validation enforces boundaries**
    - **Validates: Requirements 2.4, 10.5**

  - [x] 4.5 Create price validation function
    - Implement validatePrice function with range (0.01-999999.99) and decimal place checks (max 2)
    - Return appropriate error message for invalid prices
    - _Requirements: 2.5, 10.6_

  - [ ]\* 4.6 Write property test for price validation
    - **Property 5: Price validation enforces range and decimal constraints**
    - **Validates: Requirements 2.5, 10.6**

  - [x] 4.7 Create description validation function
    - Implement validateDescription function with length check (max 2000 characters)
    - _Requirements: 10.8_

  - [x] 4.8 Create image validation function
    - Implement validateImage function checking format (JPEG, PNG, WebP) and size (max 10 MB)
    - Return appropriate error messages
    - _Requirements: 5.3, 5.4_

- [ ] 5. Implement formatting utility functions
  - [x] 5.1 Create price formatting function
    - Implement formatPrice function to display prices as currency with 2 decimal places
    - _Requirements: 1.2_

  - [ ]\* 5.2 Write property test for price formatting
    - **Property 1: Price formatting preserves value semantics**
    - **Validates: Requirements 1.2**

  - [x] 5.3 Create quantity formatting function
    - Implement formatQuantity function to display quantities as integers
    - _Requirements: 1.2_

  - [ ]\* 5.4 Write property test for quantity formatting
    - **Property 2: Quantity formatting is identity for integers**
    - **Validates: Requirements 1.2**

- [x] 6. Implement image utility functions
  - [x] 6.1 Create image filename generation function
    - Implement generateUniqueFilename function using UUID and timestamp
    - Preserve file extension from original image
    - _Requirements: 5.5_

  - [ ]\* 6.2 Write property test for filename generation
    - **Property 6: Image filename generation produces unique valid filenames**
    - **Validates: Requirements 5.5**

  - [x] 6.3 Create storage URL construction function
    - Implement constructPublicUrl function to build public URLs from storage paths
    - Include Supabase URL, bucket name, and path
    - _Requirements: 5.7_

  - [ ]\* 6.4 Write property test for URL construction
    - **Property 7: Storage URL construction produces valid public URLs**
    - **Validates: Requirements 5.7**

- [x] 7. Configure Supabase client and TanStack Query
  - Create Supabase client with AsyncStorage for session persistence
  - Create QueryClient with proper defaults (60s staleTime, 24h gcTime, refetch on focus)
  - Set up AsyncStorage persister for query cache
  - Configure PersistQueryClientProvider wrapper
  - _Requirements: 7.1, 7.4, 7.7_

- [ ] 8. Checkpoint - Verify foundation
  - Ensure all tests pass, ask the user if questions arise.

- [x] 9. Implement inventory API service layer
  - [x] 9.1 Create getAllItems function
    - Query inventory_items table from Supabase
    - Handle errors and return typed InventoryItem array
    - Implement 30-second timeout with appropriate error message
    - _Requirements: 1.1, 7.1, 8.3_

  - [x] 9.2 Create getItemById function
    - Query single inventory_item by id from Supabase
    - Return InventoryItem or null if not found
    - _Requirements: 3.1, 3.11_

  - [x] 9.3 Create createItem function
    - Accept CreateItemInput, handle optional image upload first
    - If image provided, call uploadImage and get URL
    - Insert item into database with image URL
    - Return created InventoryItem
    - Roll back if image upload succeeds but database insert fails
    - _Requirements: 2.7, 2.8, 2.9, 2.10, 2.11_

  - [x] 9.4 Create updateItem function
    - Accept item id and UpdateItemInput
    - If new image provided, upload new image then delete old image
    - Update database record with new values
    - Return updated InventoryItem
    - _Requirements: 3.2, 3.7, 3.8, 3.9, 3.12, 3.13_

  - [x] 9.5 Create deleteItem function
    - Delete item from database first
    - If database deletion succeeds, delete associated image from storage
    - Handle case where image doesn't exist gracefully
    - _Requirements: 4.2, 4.3, 4.6, 4.8_

  - [x] 9.6 Create uploadImage function
    - Generate unique filename using UUID and timestamp
    - Upload image file to "inventory-images" bucket
    - Implement 30-second timeout
    - Return public URL on success
    - _Requirements: 2.7, 5.5, 5.6, 5.7_

  - [x] 9.7 Create deleteImage function
    - Extract storage path from image URL
    - Delete image from "inventory-images" bucket
    - Handle 404 errors gracefully
    - _Requirements: 3.8, 4.3_

- [x] 10. Implement custom TanStack Query hooks
  - [x] 10.1 Create useInventoryItems hook
    - Use useQuery with "inventory-items" key
    - Call getAllItems from API service
    - Set staleTime to 60 seconds
    - Enable refetch on window focus
    - _Requirements: 1.1, 7.1, 7.7_

  - [x] 10.2 Create useInventoryItem hook
    - Use useQuery with ["inventory-item", id] key
    - Call getItemById from API service
    - Enable query only when id is provided
    - _Requirements: 3.1_

  - [x] 10.3 Create useCreateItem hook
    - Use useMutation with createItem function
    - Invalidate "inventory-items" query on success
    - _Requirements: 2.8, 2.9, 7.3_

  - [x] 10.4 Create useUpdateItem hook
    - Use useMutation with updateItem function
    - Invalidate both "inventory-items" and specific "inventory-item" queries on success
    - _Requirements: 3.9, 3.10, 7.3_

  - [x] 10.5 Create useDeleteItem hook
    - Use useMutation with deleteItem function
    - Invalidate "inventory-items" query on success
    - _Requirements: 4.3, 4.4, 7.3_

- [x] 11. Checkpoint - Verify data layer
  - Ensure all tests pass, ask the user if questions arise.

- [x] 12. Create error handling utilities
  - Implement formatErrorMessage function to transform errors into user-friendly messages
  - Implement isNetworkError function to detect network failures
  - Implement isServerError function to detect 5xx errors
  - Implement TimeoutError class
  - Implement fetchWithTimeout wrapper function for timeout handling
  - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.5, 8.6, 8.7_

- [x] 13. Create reusable UI components
  - [x] 13.1 Create ErrorDisplay component
    - Display error message with consistent styling
    - Show optional "Retry" button when onRetry callback provided
    - Ensure minimum touch target size (44x44 pixels)
    - _Requirements: 8.4, 8.6, 8.7, 9.3, 9.7_

  - [x] 13.2 Create LoadingIndicator component
    - Display loading spinner with consistent styling
    - Show within 100ms of data fetch initiation
    - _Requirements: 1.4, 8.1_

  - [x] 13.3 Create ImagePicker component
    - Provide buttons to select from gallery or camera
    - Display image preview with aspect ratio preservation
    - Show loading indicator while image loads
    - Display validation errors inline
    - Validate image format and size before acceptance
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 9.4, 9.5_

  - [x] 13.4 Create InventoryCard component
    - Display item image (100x100 minimum), name, formatted quantity, and formatted price
    - Include delete button with minimum 44x44 touch target
    - Handle onPress and onDelete callbacks
    - Display placeholder for broken/missing images
    - _Requirements: 1.2, 5.8, 5.9, 5.10, 9.7_

- [x] 14. Implement InventoryListScreen
  - [x] 14.1 Create screen component and fetch logic
    - Use useInventoryItems hook to fetch data
    - Display LoadingIndicator while fetching
    - Display empty state message when no items exist
    - Render list of InventoryCard components
    - Implement pull-to-refresh functionality
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 7.1, 7.2, 7.3_

  - [x] 14.2 Add error handling and navigation
    - Display ErrorDisplay component with retry button on fetch failure
    - Show specific error messages for network, server, and timeout errors
    - Add navigation button to create screen
    - Handle item press to navigate to edit screen
    - _Requirements: 1.5, 1.6, 1.7, 8.3, 8.4, 8.5, 8.6, 9.3_

  - [x] 14.3 Implement delete functionality with confirmation
    - Show confirmation dialog when delete button pressed
    - Display "Are you sure you want to delete this item?" message
    - Provide "Cancel" and "Delete" buttons
    - Call useDeleteItem mutation on confirmation
    - Show success message for 2 seconds after deletion
    - Handle delete errors appropriately
    - _Requirements: 4.1, 4.2, 4.4, 4.5, 4.7, 4.9_

  - [ ]\* 14.4 Write unit tests for InventoryListScreen
    - Test empty state display
    - Test loading indicator display
    - Test error display with retry button
    - Test item list rendering
    - Test delete confirmation flow

- [x] 15. Implement InventoryFormScreen (shared for create and edit)
  - [x] 15.1 Create form structure and validation
    - Accept optional itemId prop (undefined for create, UUID for edit)
    - Use useInventoryItem hook to fetch existing data when editing
    - Pre-populate form fields with existing data in edit mode
    - Create form fields for name, description, quantity, price, and image
    - Use appropriate keyboard types (text, numeric) for each field
    - Implement real-time validation using validation utility functions
    - Display inline error messages below invalid fields
    - Display success indicators (checkmark) for valid fields
    - Ensure all touch targets are minimum 44x44 pixels
    - _Requirements: 2.1, 3.1, 3.2, 9.4, 9.5, 9.6_

  - [x] 15.2 Implement form submission logic
    - Validate all fields before submission
    - Show field-specific error messages for validation failures
    - Use useCreateItem or useUpdateItem hook based on mode
    - Display loading indicator and disable submit button while processing
    - Handle image upload timing (upload before database save)
    - Navigate to list screen on success
    - Invalidate queries on success
    - _Requirements: 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8, 2.9, 2.12, 3.3, 3.4, 3.5, 3.6, 3.7, 3.9, 3.10, 3.14_

  - [x] 15.3 Add error handling for mutations
    - Display error messages for upload failures (retain form data)
    - Display error messages for database save failures (retain form data)
    - Handle "item not found" error in edit mode (navigate to list)
    - Show specific messages for network, server, and timeout errors
    - Provide actionable next steps in error messages
    - _Requirements: 2.10, 2.11, 3.11, 3.12, 3.13, 8.3, 8.4, 8.5, 8.6, 8.7_

  - [ ]\* 15.4 Write unit tests for InventoryFormScreen
    - Test validation error display for empty name
    - Test validation error display for invalid quantity
    - Test validation error display for invalid price
    - Test submit button disabled state during mutation
    - Test form pre-population in edit mode
    - Test error handling for save failures

- [x] 16. Checkpoint - Verify UI layer
  - Ensure all tests pass, ask the user if questions arise.

- [x] 17. Implement app-wide styling and theming
  - Create consistent color palette, typography, and spacing constants
  - Apply styles across all screens (list, create, edit)
  - Ensure responsive layouts for screen widths 320-1920 pixels
  - Verify heading text is at least 18 pixels, body text at least 14 pixels
  - Add visual separation between sections using spacing or dividers
  - _Requirements: 9.1, 9.2, 9.8_

- [x] 18. Set up navigation structure
  - Configure React Navigation with stack navigator
  - Create routes for list, create, and edit screens
  - Implement navigation buttons labeled "Add Item", "Edit", "Delete", "Back"
  - Pass itemId parameter to edit screen
  - _Requirements: 9.3_

- [x] 19. Implement offline support and cache management
  - Configure TanStack Query to display cached data when offline
  - Show stale data indicator when offline
  - Handle offline state for mutations (display appropriate errors)
  - Implement automatic refetch on screen focus when data is stale
  - _Requirements: 7.4, 7.5, 7.6, 7.7_

- [x] 20. Wire all components together in App.tsx
  - Set up PersistQueryClientProvider with AsyncStorage persister
  - Wrap app with navigation container
  - Configure initial route to InventoryListScreen
  - Verify all screens are properly integrated
  - _Requirements: All_

- [x] 21. Final checkpoint - Integration testing
  - Test complete create flow (form → validation → submission → list refresh)
  - Test complete edit flow (select item → pre-populate → update → list refresh)
  - Test complete delete flow (select → confirm → delete → list refresh)
  - Test image upload and display across all flows
  - Test error handling for network failures
  - Test offline behavior with cached data
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional property-based tests that can be skipped for faster MVP delivery
- Each task references specific requirements for full traceability
- Checkpoints ensure incremental validation and provide opportunities for user feedback
- Property tests validate universal correctness properties from the design document
- The implementation uses TypeScript with strict mode throughout
- All validation and formatting functions are pure and testable in isolation
- TanStack Query handles caching, refetching, and cache invalidation automatically
- Image operations are transactional: upload before database save, cleanup on delete
- Error handling provides specific, actionable feedback for all failure scenarios

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1"] },
    { "id": 1, "tasks": ["2.1", "2.2", "3"] },
    {
      "id": 2,
      "tasks": [
        "4.1",
        "4.3",
        "4.5",
        "4.7",
        "4.8",
        "5.1",
        "5.3",
        "6.1",
        "6.3",
        "7"
      ]
    },
    {
      "id": 3,
      "tasks": ["4.2", "4.4", "4.6", "5.2", "5.4", "6.2", "6.4", "9.1", "9.2"]
    },
    { "id": 4, "tasks": ["9.6", "9.7"] },
    { "id": 5, "tasks": ["9.3", "9.4", "9.5"] },
    { "id": 6, "tasks": ["10.1", "10.2", "10.3", "10.4", "10.5", "12"] },
    { "id": 7, "tasks": ["13.1", "13.2", "13.3", "13.4"] },
    { "id": 8, "tasks": ["14.1", "14.2", "15.1"] },
    { "id": 9, "tasks": ["14.3", "15.2"] },
    { "id": 10, "tasks": ["14.4", "15.3", "15.4", "17", "18"] },
    { "id": 11, "tasks": ["19"] },
    { "id": 12, "tasks": ["20"] }
  ]
}
```
