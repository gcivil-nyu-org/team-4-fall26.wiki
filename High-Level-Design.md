# Overview

StudySpot helps students discover study spaces and connect with other students. The High Level Design outlines the main system components and how they work together to support core features such as study space discovery, reviews, profiles, study groups, messaging, communities and moderation.


# High Level Design overview

The major areas of the system are:

* User and Profile Management - manages student accounts, profiles, preferences, and user information.
* Study Space Management - manages information about available study spaces, including location, amenities, and other relevant details.
* Search and Discovery - allows students to search, filter, and discover study spaces that match their needs.
* Reviews and Ratings - allows students to rate and review study spaces and view feedback from other students.
* Study Group Discovery - helps students discover other students with compatible study preferences or goals.
* Messaging - allows students to communicate with other students after choosing to connect.
* Communities and Public Board - provides spaces for students to participate in discussions, share information, and interact with the community.
* Moderation - supports reporting, reviewing, and managing inappropriate content or user behavior.

# System components

### User Interface

Provides the interface through which students, study space owners, and administrators interact with StudySpot.

Responsibilities include:

* Searching for study spaces
* Viewing study space information
* Managing profiles
* Writing and viewing reviews
* Finding study groups
* Messaging
* Participating in communities
* Managing or reporting content

### Application Services

Coordinates the major business functionality of StudySpot.

Responsibilities include:

* User and profile management
* Study-space management
* Search and discovery
* Reviews and ratings
* Study group discovery
* Messaging
* Communities and public board
* Moderation
* Validation and business rules

### Data Management

Stores and retrieves information required by the application.

Major information includes:

* Users and profiles
* Study spaces
* Amenities and space information
* Reviews and ratings
* Messages
* Communities
* Posts
* Reports and moderation information

### Search and Discovery Service

Supports efficient discovery of study spaces.

Responsibilities include:

* Searching study space information
* Applying filters
* Returning relevant results
* Supporting ranking and discovery

### External Data and Ingestion

StudySpot can use external public data to populate and maintain study space information. External data is processed before being incorporated into the application’s data and search services.

### Moderation

Supports the administration and safety of the platform by allowing inappropriate users or content to be reported and reviewed.


# Sequence diagram

The sequence diagram illustrates the Study Space Search and Discovery workflow, which represents one of the core user interactions in StudySpot.

<img width="3000" height="1800" alt="selected-epic-sequence-diagram" src="https://github.com/user-attachments/assets/fb2a1ce7-578b-4e94-9307-b10b269ee08b" />

The workflow is:

1. The student enters search criteria and optional filters.
2. The user interface sends the search request to the application.
3. The application validates the request.
4. The search service finds matching study spaces.
5. The application retrieves the required study space information.
6. The results are returned to the student.
7. The student selects a study space.
8. The application retrieves the selected study space details.
9. The details are displayed to the student.


# Sequence diagram (Data)

This diagram covers the flow our team is actively developing this sprint: pulling NYC Open Data records, normalizing them, and loading them into the serving database and search index.

```mermaid
sequenceDiagram
    participant Source as NYC Open Data
    participant Ingest as data/ingest.py
    participant File as spots.json
    participant DB as Turso DB
    participant Search as Meilisearch Index

    Source->>Ingest: Fetch raw place records (cafes, libraries)
    Ingest->>Ingest: Normalize fields (id, name, category, address, neighborhood, borough, lat/lng)
    Ingest->>Ingest: Validate against shared data contract
    Ingest->>File: Write normalized spots.json snapshot
    File->>DB: Load snapshot into Turso
    DB->>Search: Build/update search index from Turso records
    Search-->>DB: Index build complete
```

1. ingest.py is the only component allowed to write spots.json - this keeps the dataset reproducible and testable (test_ingest.py validates the mapping).
2. The backend (FastAPI) never writes to spots.json directly; it only reads from Turso once data has been loaded.
3. The search index is treated as derived data and can always be rebuilt from Turso.

# Deployment diagram

The deployment diagram represents the proposed deployment architecture for the StudySpot system. The architecture separates the user device, cloud-hosted application, persistent data, search functionality, and external data sources.

<img width="1000" height="900" alt="studyspot_deployment_diagram1" src="https://github.com/user-attachments/assets/6f1f6481-f86d-4101-9867-aaac426edc5c" />


The major deployment elements are:

* User Device - the student’s web browser used to access StudySpot.
* Cloud Platform - hosts the StudySpot web application and application services.
* Persistent Data - stores user, study space, review, messaging, community, and moderation information.
* Search Service - maintains searchable study space information and supports discovery and filtering.
* External Data Sources - provide public data that can be processed and incorporated into StudySpot.
* Data Ingestion - processes external information before it is stored and made available to the application.

# Groomed User Stories

The following stories are prioritized according to business value and the functionality required to establish the core StudySpot experience.

### 1. Search for Study Spaces

User Story:
As a student, I want to search for study spaces so that I can find a suitable place to study.

Business Value: Very High

Acceptance Criteria:

* The student can enter search criteria.
* The system returns matching study spaces.
* The student can view basic information about each result.
* The student can select a result to view additional information.
* The system handles searches that return no results.

### 2. Filter Study Spaces

User Story:
As a student, I want to filter study spaces based on my preferences so that I can quickly find spaces that meet my needs.

Business Value: Very High

Acceptance Criteria:

* The student can apply available filters.
* Results reflect the selected filters.
* The student can change or remove filters.
* The system displays an appropriate result when no spaces match the selected filters.

### 3. View Study Space Details

User Story:
As a student, I want to view detailed information about a study space so that I can decide whether it is appropriate for me.

Business Value: Very High

Acceptance Criteria:

* The student can select a study space from search results.
* The system displays relevant information about the space.
* The student can return to the search results.

### 4. Create and Manage a Profile

User Story:
As a student, I want to create and manage my profile so that I can personalize my StudySpot experience.

Business Value: High

Acceptance Criteria:

* A student can create an account.
* A student can provide profile information.
* A student can update profile information.
* The system maintains the student’s profile information.

### 5. Rate and Review a Study Space

User Story:
As a student, I want to rate and review a study space so that I can share my experience with other students.

Business Value: High

Acceptance Criteria:

* An eligible student can submit a rating.
* The student can provide written feedback.
* The review is associated with the correct study space.
* Other students can view submitted reviews.

### 6. Find Study Groups

User Story:
As a student, I want to find other students with similar study preferences so that I can connect with potential study groups.

Business Value: Medium-High

Acceptance Criteria:

* The student can specify relevant study preferences.
* The system can identify potential matches.
* Matching students can be displayed.
* A student can view another student’s available profile information.

# Definition of Done

A user story is considered Done when:

* All acceptance criteria have been satisfied.
* The functionality has been implemented.
* The functionality has been tested.
* No known blocking defects remain.
* The completed work has been reviewed by the team.
* The functionality is integrated into the current project.
* The completed functionality can be demonstrated during the Sprint Demo.
