# 🚀 Rigsense Project Workflow

This document outlines the functional workflow of the Rigsense application, detailing how a user interacts with the system and how data flows between the frontend, backend, and database.

## 1. User Journey (End-to-End Workflow)

This flow describes the steps a user takes to generate a PC build.

```mermaid
graph TD
    A[User Visits Website] --> B[Landing Page];
    B -->|Click 'Start Building'| C[Builder Page];
    C --> D{Input Preferences};
    D -->|Set Budget| E[Budget Slider];
    D -->|Select Use Case| F[Gaming / Programming / Editing];
    D -->|Click 'Generate Build'| G[Submit Request];
    G --> H[Loading Animation];
    H --> I[View Generated Build];
    I --> J[See Component List & Total Price];
```

## 2. Technical Data Flow

How the system processes the user's request behind the scenes.

```mermaid
sequenceDiagram
    participant User
    participant Frontend (React)
    participant Backend (Express)
    participant Database (MongoDB)

    User->>Frontend: Click "Generate Build"
    Frontend->>Backend: POST /api/build { budget: 100000, useCase: "Gaming" }
    Backend->>Database: Fetch All Components
    Database-->>Backend: Return Component List [CPU, GPU, RAM...]
    Backend->>Backend: Filter & Optimize (Knapsack/Heuristic Logic)
    Backend-->>Frontend: Return JSON { cpu: "Ryzen 7", gpu: "RTX 4070"... }
    Frontend->>User: Display "Build Result" Card
```

## 3. Detailed Process Steps

### Step 1: User Input (Frontend)
- The user interacts with the **Builder Page** (`src/pages/Builder.jsx`).
- Inputs:
  - **Budget**: Numerical value (e.g., ₹80,000).
  - **Use Case**: Enum (Gaming, Programming, Video Editing, General Use).
- Action: Clicking "Generate" triggers the `generateBuild` function in `src/utils/builderLogic.js`.

### Step 2: API Request
- The frontend sends a JSON payload to the backend:
  ```json
  {
    "budget": 80000,
    "useCase": "Gaming"
  }
  ```

### Step 3: Backend Processing (`buildController.js`)
1.  **Validation**: Checks if budget and use case are provided.
2.  **Data Retrieval**: Fetches all available hardware components from MongoDB.
3.  **Filtration**: Matches components based on compatibility (e.g., AM5 CPU requires AM5 Motherboard).
4.  **Allocation**: Splits the budget based on the Use Case (e.g., Gaming allocates 45% budget to GPU, while Programming allocates more to CPU/RAM).
5.  **Selection**: Picks the best performing part within each allocated budget slice.

### Step 4: Response & Rendering
- The backend returns a structured JSON object containing the selected parts.
- The Frontend receives this data and renders the **BuildResult** component.
- **Visuals**: A fade-in animation reveals the PC specifications to the user.

## 4. Development Workflow

To make changes to this workflow:
1.  **Frontend**: Modify `src/pages/Builder.jsx` for UI changes or `src/utils/builderLogic.js` for API call structure.
2.  **Backend Logic**: Edit `controllers/buildController.js` to change how parts are selected.
3.  **Data**: Update `data/components.csv` and run `npm run seed` to change available hardware.
