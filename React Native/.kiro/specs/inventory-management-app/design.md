# Design Document

## Overview

This document provides the technical design for an inventory management mobile application built with Expo React Native and Supabase. The application enables users to perform full CRUD operations on inventory items, including image management through Supabase Storage. The system uses TanStack Query for efficient data fetching and caching, with a focus on type safety through TypeScript and responsive error handling.

### Key Design Principles

1. **Separation of Concerns**: Clear boundaries between data access, business logic, and UI presentation layers
2. **Offline-First Experience**: TanStack Query caching ensures the app remains functional with stale data when offline
3. **Type Safety**: Strict TypeScript typing throughout the application to catch errors at compile time
4. **Error Resilience**: Comprehensive error handling with actionable user feedback for all failure scenarios
5. **Performance**: Optimistic updates and intelligent cache invalidation for responsive user experience

### Technology Stack

- **Frontend**: Expo SDK (React Native)
- **Backend**: Supabase (PostgreSQL database + Storage)
- **Data Management**: TanStack Query v5 for server state management
- **Type Safety**: TypeScript with strict mode enabled
- **Image Handling**: Expo ImagePicker for selection, Supabase Storage for persistence
- **State Persistence**: React Native AsyncStorage for TanStack Query persistence

## Architecture

### System Architecture

The application follows a three-tier architecture with clear separation between presentation, business logic, and data layers:

```mermaid
graph TD
    A[Mobile UI Layer] --> B[Business Logic Layer]
    B --> C[Data Access Layer]
    C --> D[TanStack Query Cache]
    C --> E[Supabase Client]
    E --> F[Supabase Database]
    E --> G[Supabase Storage]
    D --> H[AsyncStorage Persistence]
```

### Layer Responsibilities

**UI Layer (Screens & Components)**

- Renders React Native components
- Handles user input and validation
- Displays loading states and error messages
- Consumes data from TanStack Query hooks

**Business Logic Layer (Hooks & Utilities)**

- Custom hooks wrapping TanStack Query (useInventoryItems, useCreateItem, etc.)
- Client-side validation logic
- Image processing and validation
- Error transformation and formatting

**Data Access Layer (API Services)**

- Supabase client configuration
- CRUD operations for inventory items
- Image upload/delete operations to Supabase Storage
- Type-safe query and mutation functions

### Data Flow Patterns

**Read Operations**

1. Component mounts → TanStack Query checks cache
2. If stale or missing → fetch from Supabase Database
3. Update cache and return data to UI
4. On screen focus → refetch if stale (>60 seconds)

**Mutation Operations (Create/Update/Delete)**

1. User submits form → validation check
2. If valid → execute mutation (optimistic update optional)
3. On success → invalidate affected queries → automatic refetch
4. On failure → revert optimistic updates → display error message

**Image Operations**

1. User selects image → validate size and format
2. Generate unique filename (UUID + timestamp)
3. Upload to Supabase Storage bucket
4. Store public URL in database record
5. On update/delete → clean up old image from storage

## Components and Interfaces

### Core Components

**InventoryListScreen**

- Purpose: Display all inventory items in a scrollable list
- Key Features:
  - Pull-to-refresh functionality
  - Empty state message
  - Loading indicator
  - Error boundary with retry button
  - Navigation to create/edit screens
- TanStack Query Hook: `useInventoryItems()`

**InventoryFormScreen**

- Purpose: Create or edit inventory item (shared component)
- Props: `itemId?: string` (undefined for create, UUID for edit)
- Key Features:
  - Pre-populated form for edit mode
  - Real-time validation with visual feedback
  - Image picker with preview
  - Keyboard type optimization per field
  - Submit button with loading state
- TanStack Query Hooks: `useInventoryItem(itemId)`, `useCreateItem()`, `useUpdateItem()`

**InventoryCard**

- Purpose: Display single inventory item in list
- Props: `item: InventoryItem`, `onPress: () => void`, `onDelete: () => void`
- Key Features:
  - Image display with aspect ratio preservation
  - Formatted price and quantity
  - Delete button with confirmation
  - Touch target minimum 44x44 pixels

**ImagePicker**

- Purpose: Handle image selection and preview
- Props: `value: string | null`, `onChange: (uri: string) => void`, `error?: string`
- Key Features:
  - Camera and gallery access
  - Image preview with loading state
  - Size and format validation
  - Error display

**ErrorDisplay**

- Purpose: Consistent error message display
- Props: `message: string`, `onRetry?: () => void`
- Key Features:
  - Actionable retry button
  - Clear error messaging
  - Consistent styling

### Service Interfaces

**SupabaseClient Configuration**

```typescript
import { createClient } from "@supabase/supabase-js";
import AsyncStorage from "@react-native-async-storage/async-storage";

const supabaseUrl = process.env.EXPO_PUBLIC_SUPABASE_URL;
const supabaseAnonKey = process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY;

export const supabase = createClient(supabaseUrl, supabaseAnonKey, {
  auth: {
    storage: AsyncStorage,
    autoRefreshToken: true,
    persistSession: true,
    detectSessionInUrl: false,
  },
});
```

**Inventory API Service**

```typescript
interface InventoryApiService {
  // Fetch operations
  getAllItems(): Promise<InventoryItem[]>;
  getItemById(id: string): Promise<InventoryItem | null>;

  // Mutation operations
  createItem(data: CreateItemInput): Promise<InventoryItem>;
  updateItem(id: string, data: UpdateItemInput): Promise<InventoryItem>;
  deleteItem(id: string): Promise<void>;

  // Image operations
  uploadImage(file: ImageFile): Promise<string>; // returns public URL
  deleteImage(imageUrl: string): Promise<void>;
}
```

**TanStack Query Configuration**

```typescript
import { QueryClient } from "@tanstack/react-query";
import { PersistQueryClientProvider } from "@tanstack/react-query-persist-client";
import { createAsyncStoragePersister } from "@tanstack/query-async-storage-persister";
import AsyncStorage from "@react-native-async-storage/async-storage";

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60 * 1000, // 60 seconds
      gcTime: 1000 * 60 * 60 * 24, // 24 hours
      retry: 1,
      refetchOnWindowFocus: true,
    },
    mutations: {
      retry: 0,
    },
  },
});

const asyncStoragePersister = createAsyncStoragePersister({
  storage: AsyncStorage,
});
```

### Custom Hooks

**useInventoryItems**

```typescript
function useInventoryItems() {
  return useQuery({
    queryKey: ["inventory-items"],
    queryFn: () => inventoryApi.getAllItems(),
    staleTime: 60 * 1000,
  });
}
```

**useInventoryItem**

```typescript
function useInventoryItem(id: string | undefined) {
  return useQuery({
    queryKey: ["inventory-item", id],
    queryFn: () => inventoryApi.getItemById(id!),
    enabled: !!id,
  });
}
```

**useCreateItem**

```typescript
function useCreateItem() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (data: CreateItemInput) => inventoryApi.createItem(data),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["inventory-items"] });
    },
  });
}
```

**useUpdateItem**

```typescript
function useUpdateItem() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: ({ id, data }: { id: string; data: UpdateItemInput }) =>
      inventoryApi.updateItem(id, data),
    onSuccess: (_, variables) => {
      queryClient.invalidateQueries({ queryKey: ["inventory-items"] });
      queryClient.invalidateQueries({
        queryKey: ["inventory-item", variables.id],
      });
    },
  });
}
```

**useDeleteItem**

```typescript
function useDeleteItem() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (id: string) => inventoryApi.deleteItem(id),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["inventory-items"] });
    },
  });
}
```

## Data Models

### TypeScript Interfaces

**InventoryItem** (matches database schema)

```typescript
interface InventoryItem {
  id: string; // UUID
  name: string; // max 200 characters
  description: string; // max 2000 characters
  quantity: number; // 0-999999
  price: number; // 0.01-999999.99, 2 decimal places
  image_url: string | null; // public URL or null
  created_at: string; // ISO 8601 timestamp
  updated_at: string; // ISO 8601 timestamp
}
```

**CreateItemInput**

```typescript
interface CreateItemInput {
  name: string;
  description: string;
  quantity: number;
  price: number;
  image_uri?: string; // local file URI from ImagePicker
}
```

**UpdateItemInput**

```typescript
interface UpdateItemInput {
  name?: string;
  description?: string;
  quantity?: number;
  price?: number;
  image_uri?: string; // new local file URI, or undefined to keep existing
}
```

**ImageFile** (from Expo ImagePicker)

```typescript
interface ImageFile {
  uri: string; // local file URI
  type: string; // MIME type (image/jpeg, image/png, image/webp)
  fileName?: string; // original filename
  fileSize?: number; // size in bytes
  width?: number;
  height?: number;
}
```

**Validation Error Response**

```typescript
interface ValidationError {
  field: string;
  message: string;
}

interface FormErrors {
  name?: string;
  description?: string;
  quantity?: string;
  price?: string;
  image?: string;
}
```

### Database Schema (Supabase)

**inventory_items table**

```sql
CREATE TABLE inventory_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(200) NOT NULL,
  description TEXT,
  quantity INTEGER NOT NULL CHECK (quantity >= 0 AND quantity <= 999999),
  price NUMERIC(8,2) NOT NULL CHECK (price >= 0.01 AND price <= 999999.99),
  image_url TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Trigger to auto-update updated_at
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_inventory_items_updated_at
  BEFORE UPDATE ON inventory_items
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();
```

**Row Level Security (RLS) Policies**

```sql
-- Enable RLS
ALTER TABLE inventory_items ENABLE ROW LEVEL SECURITY;

-- Allow all operations without authentication (as per requirements)
CREATE POLICY "Allow public select" ON inventory_items
  FOR SELECT USING (true);

CREATE POLICY "Allow public insert" ON inventory_items
  FOR INSERT WITH CHECK (true);

CREATE POLICY "Allow public update" ON inventory_items
  FOR UPDATE USING (true);

CREATE POLICY "Allow public delete" ON inventory_items
  FOR DELETE USING (true);
```

**Storage Bucket Configuration**

```sql
-- Create public bucket for inventory images
INSERT INTO storage.buckets (id, name, public)
VALUES ('inventory-images', 'inventory-images', true);

-- Storage policy for public read
CREATE POLICY "Allow public read access"
ON storage.objects FOR SELECT
USING (bucket_id = 'inventory-images');

-- Storage policy for public upload (no auth required per requirements)
CREATE POLICY "Allow public upload"
ON storage.objects FOR INSERT
WITH CHECK (bucket_id = 'inventory-images');

-- Storage policy for public delete
CREATE POLICY "Allow public delete"
ON storage.objects FOR DELETE
USING (bucket_id = 'inventory-images');
```

### Validation Rules

**Name**

- Required: Yes
- Min length: 1 character
- Max length: 200 characters
- Error message: "Name is required" (empty), "Name must not exceed 200 characters" (too long)

**Description**

- Required: No
- Max length: 2000 characters
- Error message: "Description must not exceed 2000 characters"

**Quantity**

- Required: Yes
- Type: Integer
- Min value: 0
- Max value: 999999
- Error message: "Quantity must be between 0 and 999999"

**Price**

- Required: Yes
- Type: Decimal
- Min value: 0.01
- Max value: 999999.99
- Decimal places: 2
- Error message: "Price must be between 0.01 and 999999.99"

**Image**

- Required: No
- Formats: JPEG, PNG, WebP
- Max size: 10 MB (Requirements 5.4)
- Max images per item: 5 (Requirements 5.1) - Note: Current design supports 1 image per item
- Error messages:
  - "Only JPEG, PNG, and WebP image formats are supported"
  - "Image size must not exceed 10 MB"
  - "Upload timed out. Please try again with a smaller image or check your connection" (30s timeout)

## Correctness Properties

_A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees._

While this application is primarily CRUD-focused with heavy UI and integration concerns, several core validation and transformation functions benefit from property-based testing to ensure correctness across a wide range of inputs.

### Property 1: Price formatting preserves value semantics

_For any_ valid numeric price value (0.01 to 999999.99), formatting the price as currency and then parsing it back should preserve the original value within acceptable floating-point precision (0.01).

**Validates: Requirements 1.2**

**Rationale**: Price formatting is a pure transformation that must be correct for all valid prices. Property testing ensures the formatting function works correctly across the entire valid range, including boundary values and various decimal representations.

### Property 2: Quantity formatting is identity for integers

_For any_ valid integer quantity value (0 to 999999), formatting the quantity as an integer and parsing it back should return the exact original value.

**Validates: Requirements 1.2**

**Rationale**: Quantity formatting must not introduce rounding errors or precision loss. This property verifies that integer display is always exact.

### Property 3: Name length validation correctly classifies all strings

_For any_ string input, the name validation function should return:

- Error "Name is required" if the string is empty
- Error "Name must not exceed 200 characters" if the string length > 200
- Success if 1 <= string length <= 200

**Validates: Requirements 2.2, 2.3, 10.4, 10.7**

**Rationale**: Name validation must work correctly for all possible string inputs, including empty strings, single characters, boundary values (exactly 200), and strings exceeding the limit.

### Property 4: Quantity range validation enforces boundaries

_For any_ numeric input, the quantity validation function should return:

- Error "Quantity must be between 0 and 999999" if value < 0 or value > 999999
- Success if 0 <= value <= 999999

**Validates: Requirements 2.4, 10.5**

**Rationale**: Range validation must correctly accept all valid quantities and reject all invalid ones, including negative numbers, zero (valid edge), maximum value (999999), and values exceeding the maximum.

### Property 5: Price validation enforces range and decimal constraints

_For any_ numeric input, the price validation function should return:

- Error "Price must be between 0.01 and 999999.99" if value < 0.01 or value > 999999.99 or decimal places > 2
- Success if 0.01 <= value <= 999999.99 and decimal places <= 2

**Validates: Requirements 2.5, 10.6**

**Rationale**: Price validation must enforce multiple constraints (minimum value, maximum value, decimal precision) correctly across all numeric inputs, including edge cases like 0.01, 0.00, values with 3+ decimal places, and large numbers.

### Property 6: Image filename generation produces unique valid filenames

_For any_ image file input, the filename generation function should produce a string that:

- Matches the pattern `{UUID}-{timestamp}.{extension}`
- Contains a valid UUID v4 format in the first segment
- Contains a numeric timestamp in the second segment
- Preserves the original file extension
- Is unique for different timestamps (no collisions within the same millisecond assumed for testing)

**Validates: Requirements 5.5**

**Rationale**: Filename generation must produce valid, unique filenames for all image uploads to prevent collisions in storage. Property testing verifies the format is always correct and predictable.

### Property 7: Storage URL construction produces valid public URLs

_For any_ valid storage path string, the URL construction function should produce a string that:

- Starts with the Supabase storage public URL base
- Contains the bucket name "inventory-images"
- Appends the storage path correctly
- Results in a valid URL format (parseable by URL constructor)

**Validates: Requirements 5.7**

**Rationale**: URL construction must work correctly for all storage paths to ensure images are accessible. Property testing verifies the URL format is always valid and follows the expected pattern.

## Error Handling

### Error Categories and Handling Strategies

**Network Errors**

- Detection: Fetch failures, timeout errors, offline state
- User Message: "Unable to load inventory. Check your connection." or "Unable to fetch data. Check your connection."
- Recovery: Provide "Retry" button to re-attempt operation
- Fallback: Display cached data if available with stale indicator

**Server Errors (5xx)**

- Detection: HTTP status codes 500-599 from Supabase
- User Message: "Server error. Please try again later."
- Recovery: Provide "Retry" button
- Logging: Log error details for debugging (error code, message, stack trace)

**Validation Errors**

- Detection: Client-side validation failures before submission
- User Message: Field-specific error messages (e.g., "Name must not exceed 200 characters")
- Display: Show inline error message below the invalid field
- Recovery: Allow user to correct input; show success indicator when valid

**Timeout Errors**

- Detection: Operations exceeding 30 seconds (general), 10 seconds (image load)
- User Message: "Operation timed out. Please try again." or "Upload timed out. Please try again with a smaller image or check your connection."
- Recovery: Provide "Retry" button or allow user to select different image

**Resource Not Found (404)**

- Detection: Database returns null for item lookup, Storage returns 404 for images
- User Message: "Item not found. It may have been deleted." (for items) or display placeholder (for images)
- Recovery: Navigate back to list (for items), show broken image placeholder (for images)

**Upload Failures**

- Detection: Storage upload returns error
- User Message: "Image upload failed. Please try again." or "Upload failed. Please try again."
- Recovery: Retain form data, allow user to retry or select different image
- Rollback: Do not save item to database if image upload fails (maintain data consistency)

**Mutation Failures**

- Detection: Database INSERT/UPDATE/DELETE operations fail
- User Message: "Failed to save changes. Please try again." or "Failed to delete item. Please try again."
- Recovery: Provide "Retry" button, retain form data
- Rollback: Revert optimistic UI updates if used

### Error Handling Implementation Patterns

**TanStack Query Error Handling**

```typescript
const { data, error, isError, refetch } = useInventoryItems();

if (isError) {
  return (
    <ErrorDisplay
      message={formatErrorMessage(error)}
      onRetry={refetch}
    />
  );
}
```

**Mutation Error Handling**

```typescript
const mutation = useCreateItem();

const handleSubmit = async (data: CreateItemInput) => {
  try {
    await mutation.mutateAsync(data);
    // Success handling
  } catch (error) {
    if (isNetworkError(error)) {
      setError("Unable to save. Check your connection.");
    } else if (isServerError(error)) {
      setError("Server error. Please try again later.");
    } else {
      setError("Failed to save item. Please try again.");
    }
  }
};
```

**Image Upload Error Handling**

```typescript
async function uploadImage(file: ImageFile): Promise<string> {
  const filename = generateUniqueFilename(file);

  const { data, error } = await supabase.storage
    .from("inventory-images")
    .upload(filename, file, {
      upsert: false,
      contentType: file.type,
    });

  if (error) {
    if (error.message.includes("timeout")) {
      throw new ImageUploadError(
        "Upload timed out. Please try again with a smaller image or check your connection.",
      );
    }
    throw new ImageUploadError("Image upload failed. Please try again.");
  }

  return constructPublicUrl(data.path);
}
```

**Timeout Implementation**

```typescript
async function fetchWithTimeout<T>(
  promise: Promise<T>,
  timeoutMs: number,
  timeoutMessage: string,
): Promise<T> {
  const timeoutPromise = new Promise<never>((_, reject) =>
    setTimeout(() => reject(new TimeoutError(timeoutMessage)), timeoutMs),
  );

  return Promise.race([promise, timeoutPromise]);
}

// Usage
const items = await fetchWithTimeout(
  inventoryApi.getAllItems(),
  30000,
  "Request timed out. Please try again.",
);
```

### Error Logging and Monitoring

**Development Environment**

- Log all errors to console with full stack traces
- Include error context (operation type, user input, API response)

**Production Environment**

- Log errors to a monitoring service (e.g., Sentry, LogRocket)
- Sanitize sensitive data before logging
- Track error frequency and patterns for reliability monitoring

## Testing Strategy

### Testing Approach Overview

This application requires a dual testing strategy combining property-based tests for pure validation/transformation logic with example-based tests for UI, integration points, and specific scenarios.

**Testing Pyramid:**

- **Property-Based Tests**: Validation functions, formatting functions, filename generation, URL construction (7 properties)
- **Unit Tests (Example-Based)**: React components, custom hooks, error handling, UI state transitions (~30-40 tests)
- **Integration Tests**: Supabase database operations, Storage operations, TanStack Query cache behavior (~15-20 tests)
- **End-to-End Tests**: Complete user workflows (create, edit, delete items) (~5-8 tests)

### Property-Based Testing

**Library**: Use `fast-check` for TypeScript/JavaScript property-based testing

**Configuration**: Each property test must run minimum 100 iterations due to randomization

**Tagging**: Each property test must reference its design document property using a comment tag:

```typescript
// Feature: inventory-management-app, Property 3: Name length validation correctly classifies all strings
```

**Property Test Examples:**

```typescript
import fc from "fast-check";

// Feature: inventory-management-app, Property 3: Name length validation correctly classifies all strings
describe("Name Validation Property Tests", () => {
  test("validates name length correctly for all strings", () => {
    fc.assert(
      fc.property(fc.string(), (name) => {
        const result = validateName(name);

        if (name.length === 0) {
          expect(result.isValid).toBe(false);
          expect(result.error).toBe("Name is required");
        } else if (name.length > 200) {
          expect(result.isValid).toBe(false);
          expect(result.error).toBe("Name must not exceed 200 characters");
        } else {
          expect(result.isValid).toBe(true);
          expect(result.error).toBeUndefined();
        }
      }),
      { numRuns: 100 },
    );
  });
});

// Feature: inventory-management-app, Property 4: Quantity range validation enforces boundaries
describe("Quantity Validation Property Tests", () => {
  test("validates quantity range correctly for all numbers", () => {
    fc.assert(
      fc.property(fc.integer(), (quantity) => {
        const result = validateQuantity(quantity);

        if (quantity < 0 || quantity > 999999) {
          expect(result.isValid).toBe(false);
          expect(result.error).toBe("Quantity must be between 0 and 999999");
        } else {
          expect(result.isValid).toBe(true);
          expect(result.error).toBeUndefined();
        }
      }),
      { numRuns: 100 },
    );
  });
});

// Feature: inventory-management-app, Property 5: Price validation enforces range and decimal constraints
describe("Price Validation Property Tests", () => {
  test("validates price range and decimals correctly for all numbers", () => {
    fc.assert(
      fc.property(fc.double(), (price) => {
        const result = validatePrice(price);
        const decimalPlaces = (price.toString().split(".")[1] || "").length;

        if (price < 0.01 || price > 999999.99 || decimalPlaces > 2) {
          expect(result.isValid).toBe(false);
          expect(result.error).toBe("Price must be between 0.01 and 999999.99");
        } else {
          expect(result.isValid).toBe(true);
          expect(result.error).toBeUndefined();
        }
      }),
      { numRuns: 100 },
    );
  });
});

// Feature: inventory-management-app, Property 6: Image filename generation produces unique valid filenames
describe("Filename Generation Property Tests", () => {
  test("generates valid filename format for all image inputs", () => {
    fc.assert(
      fc.property(
        fc.record({
          uri: fc.string(),
          type: fc.constantFrom("image/jpeg", "image/png", "image/webp"),
          fileName: fc.string(),
        }),
        (file) => {
          const filename = generateUniqueFilename(file);

          // Check format: UUID-timestamp.extension
          const parts = filename.split("-");
          expect(parts.length).toBeGreaterThanOrEqual(2);

          // Check UUID format (first part)
          const uuidRegex =
            /^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i;
          expect(parts[0]).toMatch(uuidRegex);

          // Check timestamp exists (second part before extension)
          const timestampPart = parts[parts.length - 1].split(".")[0];
          expect(Number(timestampPart)).toBeGreaterThan(0);

          // Check extension is preserved
          const extension = filename.split(".").pop();
          expect(["jpeg", "jpg", "png", "webp"]).toContain(extension);
        },
      ),
      { numRuns: 100 },
    );
  });
});

// Feature: inventory-management-app, Property 7: Storage URL construction produces valid public URLs
describe("URL Construction Property Tests", () => {
  test("constructs valid public URLs for all storage paths", () => {
    fc.assert(
      fc.property(fc.string({ minLength: 1 }), (storagePath) => {
        const url = constructPublicUrl(storagePath);

        // Check URL is valid
        expect(() => new URL(url)).not.toThrow();

        // Check URL contains expected components
        expect(url).toContain(process.env.EXPO_PUBLIC_SUPABASE_URL);
        expect(url).toContain("inventory-images");
        expect(url).toContain(storagePath);

        // Check URL format
        const urlObj = new URL(url);
        expect(urlObj.protocol).toBe("https:");
      }),
      { numRuns: 100 },
    );
  });
});
```

### Unit Testing (Example-Based)

**Framework**: Jest + React Native Testing Library

**Focus Areas:**

- Component rendering and user interactions
- Custom hook behavior
- Error message formatting
- Form submission flows
- Loading and success state transitions

**Example Unit Tests:**

```typescript
describe('InventoryListScreen', () => {
  test('displays empty state when no items exist', () => {
    const { getByText } = render(<InventoryListScreen />, {
      wrapper: createQueryWrapper([]),
    });

    expect(getByText('No inventory items found. Tap + to add your first item')).toBeTruthy();
  });

  test('displays loading indicator while fetching', () => {
    const { getByTestId } = render(<InventoryListScreen />, {
      wrapper: createQueryWrapper(undefined, true),
    });

    expect(getByTestId('loading-indicator')).toBeTruthy();
  });

  test('displays error message with retry button on fetch failure', () => {
    const { getByText } = render(<InventoryListScreen />, {
      wrapper: createQueryWrapper(null, false, new Error('Network error')),
    });

    expect(getByText(/Check your connection/i)).toBeTruthy();
    expect(getByText('Retry')).toBeTruthy();
  });
});

describe('InventoryFormScreen', () => {
  test('shows validation error for empty name field', async () => {
    const { getByTestId, getByText } = render(<InventoryFormScreen />);

    const submitButton = getByTestId('submit-button');
    fireEvent.press(submitButton);

    await waitFor(() => {
      expect(getByText('Name is required')).toBeTruthy();
    });
  });

  test('disables submit button while mutation is in progress', async () => {
    const { getByTestId } = render(<InventoryFormScreen />);

    // Fill form and submit
    fireEvent.changeText(getByTestId('name-input'), 'Test Item');
    fireEvent.press(getByTestId('submit-button'));

    await waitFor(() => {
      expect(getByTestId('submit-button')).toBeDisabled();
    });
  });
});
```

### Integration Testing

**Focus Areas:**

- Supabase database CRUD operations
- Supabase Storage upload/delete operations
- TanStack Query cache invalidation
- Network error handling
- Timeout behavior

**Approach**: Use Supabase local development instance or mocked Supabase client

**Example Integration Tests:**

```typescript
describe("Inventory API Integration", () => {
  test("creates item in database with correct data", async () => {
    const itemData: CreateItemInput = {
      name: "Test Item",
      description: "Test Description",
      quantity: 10,
      price: 19.99,
    };

    const result = await inventoryApi.createItem(itemData);

    expect(result.id).toBeDefined();
    expect(result.name).toBe(itemData.name);
    expect(result.quantity).toBe(itemData.quantity);
    expect(result.price).toBe(itemData.price);
  });

  test("enforces quantity constraint at database level", async () => {
    const itemData: CreateItemInput = {
      name: "Invalid Item",
      description: "Test",
      quantity: -1, // Invalid
      price: 10.0,
    };

    await expect(inventoryApi.createItem(itemData)).rejects.toThrow();
  });

  test("uploads image to storage and returns public URL", async () => {
    const mockFile: ImageFile = {
      uri: "file:///path/to/image.jpg",
      type: "image/jpeg",
      fileName: "image.jpg",
    };

    const url = await inventoryApi.uploadImage(mockFile);

    expect(url).toContain("inventory-images");
    expect(url).toMatch(/https:\/\//);
  });
});

describe("TanStack Query Cache Behavior", () => {
  test("invalidates cache after successful create mutation", async () => {
    const queryClient = new QueryClient();
    const { result } = renderHook(() => useCreateItem(), {
      wrapper: createQueryClientWrapper(queryClient),
    });

    await act(async () => {
      await result.current.mutateAsync(mockItemData);
    });

    // Verify cache was invalidated
    const cacheState = queryClient.getQueryState(["inventory-items"]);
    expect(cacheState?.isInvalidated).toBe(true);
  });
});
```

### End-to-End Testing

**Framework**: Detox or Maestro for React Native

**Focus Areas:**

- Complete user workflows
- Cross-screen navigation
- Data persistence across app restarts
- Real device interactions (camera, gallery)

**Example E2E Tests:**

```typescript
describe("Inventory Management E2E", () => {
  test("user can create, view, edit, and delete an item", async () => {
    // Create item
    await element(by.id("add-button")).tap();
    await element(by.id("name-input")).typeText("Test Item");
    await element(by.id("quantity-input")).typeText("5");
    await element(by.id("price-input")).typeText("29.99");
    await element(by.id("submit-button")).tap();

    // Verify item appears in list
    await expect(element(by.text("Test Item"))).toBeVisible();

    // Edit item
    await element(by.text("Test Item")).tap();
    await element(by.id("quantity-input")).clearText();
    await element(by.id("quantity-input")).typeText("10");
    await element(by.id("submit-button")).tap();

    // Verify update
    await expect(element(by.text("10"))).toBeVisible();

    // Delete item
    await element(by.id("delete-button")).tap();
    await element(by.text("Delete")).tap();

    // Verify item removed
    await expect(element(by.text("Test Item"))).not.toBeVisible();
  });
});
```

### Test Coverage Goals

- **Validation Functions**: 100% coverage via property-based tests
- **React Components**: 80%+ coverage via unit tests
- **Custom Hooks**: 90%+ coverage via unit tests
- **API Services**: 80%+ coverage via integration tests
- **Critical User Paths**: 100% coverage via E2E tests

### Continuous Integration

- Run all unit and integration tests on every commit
- Run property-based tests with 100 iterations in CI
- Run E2E tests on PR creation and before merge
- Generate coverage reports and enforce minimum thresholds
- Fail builds if any property-based test fails
