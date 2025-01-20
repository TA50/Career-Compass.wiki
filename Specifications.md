# Goals
The primary goals of **Career Compass** are:
- **G1**: Provide a structured and user-friendly platform for organizing personal and professional achievements.
- **G2**: Enable users to document experiences in different formats, including but not limited to STAR (Situation, Task, Action, Result).
- **G3**: Offer tagging, categorization, and search features for easy retrieval of information.
- **G4**: Support export functionality to allow users to prepare for interviews offline.
- **G5**: Include functionality to manage interview question banks and project tracking as core features of the application.
- **G6**: Functionality to export/import questions banks to share among users.
---

# Domain Assumptions
- **DA1**: Tags are created by users and are not predefined by the system.
- **DA2**: Questions and answers in the question bank are solely added by users, who are responsible for their correctness.
- **DA3**: Users can export and import questions and answers to share with others.
- **DA4**: The application assumes users will utilize the provided tagging and categorization features to organize their scenarios.
- **DA5**: Users are expected to regularly maintain their data, including deleting or updating obsolete scenarios.
- **DA6**: The platform assumes users will primarily use it for personal or small-scale purposes, with moderate scalability planned.

---

# Requirements
## Functional Requirements
- **R1**: Users can create, edit, delete, and view scenarios in various formats.
- **R2**: Provide fields for flexible input that can adapt to different organizational methods (e.g., STAR format, free text).
- **R3**: Allow users to categorize and tag scenarios for better organization.
- **R4**: Implement robust search and filtering functionality.
- **R5**: Export selected scenarios to a PDF or text format.
- **R6**: Enable management of interview questions and answers.
- **R7**: Provide a section for documenting and tracking projects, including descriptions, technologies, and learnings.
- **R8**: Allow users to import and export questions, answers, and other data for sharing and backup purposes.

## Non-Functional Requirements
- **R9**: The interface should be responsive and user-friendly across devices.
- **R10**: Ensure data privacy and secure authentication for user accounts.
- **R11**: Provide fast and efficient search functionality for all stored scenarios.
- **R12**: Support scalability to accommodate additional users and data types in the future.


# Goals Validation

Goal | Domain Assumptions and Requirements
-- | --
G1 | DA4, DA5, R1, R2, R3, R9
G2 | DA4, R1, R2, R12
G3 | DA1, DA4, R3, R4, R11
G4 | DA3, R5
G5 | DA2, DA3, R6, R7, R8
G6 | R8



---

# Use Cases

## Adding a Scenario
**Actor**: User  
**Description**: The user adds a new scenario by filling in fields according to their preferred format (e.g., STAR, free text). They can also assign tags to the entry for categorization.  
**Steps**:
1. The user navigates to the "Add Scenario" page.
2. The user fills out the required fields.
3. User assigns relevant tags or categories.
4. The user clicks "Save" to store the entry.
5. The system validates and saves the scenario in the database.

## Viewing Scenarios
**Actor**: User  
**Description**: The user views a list of all scenarios or a specific scenario's details.  
**Steps**:
1. The user navigates to the "View Scenarios" page.
2. The system displays a list of scenarios with titles, tags, and dates.
3. The user clicks on an entry to view its full details.

## Searching and Filtering Scenarios
**Actor**: User  
**Description**: The user searches for scenarios using keywords or filters scenarios by tags or categories.  
**Steps**:
1. The user enters a keyword in the search bar or selects a filter.
2. The system processes the input and displays relevant results.

## Exporting Scenarios
**Actor**: User  
**Description**: The user selects one or more scenarios and exports them to a PDF or text format for offline use.  
**Steps**:
1. User selects scenarios to export.
2. The user clicks the "Export" button.
3. The system generates the export file and prompts the user to download it.

## Editing a Scenario
**Actor**: User  
**Description**: The user edits an existing scenario to update or refine its details.  
**Steps**:
1. The user navigates to the "Scenarios" page and selects a scenario.
2. The user clicks the "Edit" button.
3. The user updates the relevant fields and saves the changes.

### 2.6 Deleting a Scenario
**Actor**: User  
**Description**: The user deletes an existing scenario.  
**Steps**:
1. The user navigates to the "View Scenarios" page and selects a scenario.
2. The user clicks the "Delete" button.
3. The system prompts for confirmation.
4. The user confirms, and the system removes the scenario from the database.

---

