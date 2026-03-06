# A User Management Screen
# 1. Project
This project is a user management screen that allows administrators to view, create and manage system users.
Developers may use this documentation for reference when implementing the UI.

# 2. Team
Developed by the software development department at P.I Works

# 3. Layout
The page has a layout of the following components:
**Top Toolbar**: The bar contains "+ New User", "Hide Disabled User" buttons aligned to the left and a "Save User" button aligned to the right.

**Content Area**: Splits into two panels: left and right.

Left panel of XX width is a users list table.
Right panel of XX width is a form to fill in to populate new user data.


# 4. Top Toolbar
### 4.1 "+ New User" Button

| Type   | Label | Behavior | Style |
|----------|-----------|----------|----------|
| Action Button | + New User | Clicking the button clears the right panel, or empties it if already filled | Blue background and white text, aligned far left |

### 4.2 "Hide Disabled User" Button

| Type   | Label | Behavior | Default State | Style |
|----------|-----------|----------|----------|---------|
| Checkbox | Hide Disabled User | When checked, hides disabled users in the left panel; when unchecked, disabled users are shown | Checked | Toggle aligned far left, next to the New User button |


### 4.3 "Save User" Button

| Type   | Label | Behavior | Style |
|----------|-----------|----------|----------|
| Action Button | Save User | Validates the form in the right panel and submits the user data to the backend API. If successful, a new user is added and a success notification is shown; otherwise an error notification is shown. When the fields in the right panel are empty the button is grayed out and disabled | Blue background and white text, aligned far right |

---

## 5. User List Table (Left Panel)

### 5.1 Columns
| Column   | Data Type | Sortable | Filterable | Description                          |
|----------|-----------|----------|------------|--------------------------------------|
| ID       | Integer   | Yes      | Yes        | Auto-generated unique user ID       |
| User Name| String    | Yes      | Yes        | The display name of the user        |
| Email    | String    | Yes      | Yes        | The user's email address            |
| Enabled  | Boolean   | Yes      | Yes        | Whether the user account is active  |

### 5.2 Sort Order
- Sorted by ID on initial load and can be sorted by other columns.

### 5.3 Filtering
Columns include filter icons; when clicked, a filter bar appears where the appropriate data type can be entered to filter rows that match the input.

### 5.4 Pages
- If the table exceeds a set number of rows, pagination controls are shown and the extra rows appear on subsequent pages.

### 5.5 Empty State
- If no users match the current filter criteria, display a centered message: "No users found."

---
## 6. New User Form (Right Panel)

### 6.1 Form Heading
- Displays **"New User"** when the "+ New User" button has been clicked and **"Edit User"** when a user row is selected in the table.

### 6.2 Form Fields

| Field         | Type          | Editable (New) | Editable (Edit) | Description                                           |
|---------------|---------------|-----------------|------------------|-------------------------------------------------------|
| Username      | Text input    | Yes             | No (read-only)   | Unique login identifier |
| Display Name  | Text input    | Yes             | Yes              | Full name shown in the UI                            |
| Phone         | Text input    | Yes             | Yes              | Contact phone number                                 |
| Email         | Text input    | Yes             | Yes              | Must be a valid email format                          |
| User Roles    | Multi-select dropdown | Yes     | Yes              | Guest, Admin, SuperAdmin                             |
| Enabled       | Checkbox      | Yes             | Yes              | Whether the account is active. Default: unchecked (disabled) for new users. |


### 6.3 Validation Rules

| Field        | Rule                                                                 | Error Message                              |
|--------------|----------------------------------------------------------------------|--------------------------------------------|
| Username     | Required; minimum 3 characters and a maximum of 20 characters; alphanumeric and underscores only | "Username is required and must be between 3 and 20 alphanumeric characters." |
| Display Name | Required; minimum 2 characters                                      | "Display Name is required."                |
| Email        | Required; must match a valid email format                           | "A valid email address is required."       |
| User Roles   | At least one role must be selected                                  | "At least one user role must be selected." |
| Phone        | Optional; if provided, must contain only digits, spaces, dashes, parentheses, and an optional leading "+" | "Phone number format is invalid."          |

- Validation errors should be displayed under the relevant field in red text.

### 6.4 Form Behavior on User Selection
When the fields are filled and the Save User button is clicked, a new row is created in the user table.

## 7. Initial Page State
The user list table fetches and displays all enabled users. The table is sorted ascending by ID, the right panel form is empty, and the Save User button is disabled and grayed out.

## 8. API
| Method | Endpoint             | Description                          | Request Body                                      |
|--------|----------------------|--------------------------------------|---------------------------------------------------|
| GET    | `/api/users`         | Retrieve all users | — |
| GET    | `/api/users/{id}`    | Retrieve a single user by ID        | —                                                 |
| POST   | `/api/users`         | Create a new user                   | `{ username, displayName, phone, email, roles[], enabled }` |
| PUT    | `/api/users/{id}`    | Update an existing user             | `{ displayName, phone, email, roles[], enabled }` |
| GET    | `/api/roles`         | Retrieve available user roles       | —                                                 |
