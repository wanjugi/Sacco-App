# ZED Capital - Sacco Management System

## Distinctiveness and Complexity

ZED Capital is a comprehensive financial technology application designed to digitize the operations of a Kenyan Savings and Credit Cooperative Organization (SACCO). Unlike standard web applications that focus on content management or social interaction, this project is built around institutional financial logic and Asset Liability Management (ALM). The distinctiveness of this project lies in its implementation of a "Dual-Account System" (FOSA and BOSA), which is a specific banking structure requiring separate ledgers for liquid cash (Savings) and non-withdrawable equity (Share Capital). This structure forces the application to handle transactions not just as simple updates, but as immutable ledger entries that must be aggregated dynamically to calculate user balances.

The complexity of the application is demonstrated through its sophisticated backend algorithms and reactive frontend architecture. On the backend, I implemented a "Waterfall Repayment Algorithm" for loan management. When a user makes a generic repayment, the system does not simply deduct a balance; it fetches all active loans, orders them by approval date, and distributes the payment sequentially—paying off the oldest debts first before carrying the remainder to newer loans. This ensures a seamless user experience while maintaining rigorous accounting standards. Additionally, the system overrides standard Django model methods to automate financial calculations, such as computing simple interest using Decimal precision. I chose to use the Decimal type specifically to prevent the floating-point errors inherent in standard Python floats, ensuring financial integrity to the last cent.

Furthermore, the project utilizes a hybrid architecture by integrating Vue.js directly into Django templates. Instead of relying on Django's server-side template rendering for all views, the dashboards utilize asynchronous API calls to fetch JSON data. This allows for real-time currency formatting and seamless pagination of transaction histories without page reloads. To satisfy the requirement for Mobile Responsiveness, I utilized a mobile-first design approach with Tailwind CSS. This was a significant technical challenge given the data-heavy nature of financial tables; I implemented responsive overflow containers and card-based layouts for mobile viewports to ensure that the SACCO’s complex ledger remains legible and functional on smartphones. The application also enforces strict Role-Based Access Control (RBAC), distinguishing between standard members and staff/admins who have a separate portal for simulating institutional investments into Government Bonds.

## What’s Contained in Each File

### Main Application Directory (`finance/`)

**models.py: Defines the core database schema.**

* **Transaction:** A polymorphic model tracking four financial event types. I chose a single-model approach with category flags to simplify the aggregation of a user’s "Total Value" via Django's Sum function.

* **Loan:** Manages the loan lifecycle. I implemented a custom save() method here to ensure interest is calculated server-side, preventing any client-side tampering with debt totals.

* **LoanRepayment:** A sub-ledger for auditability, ensuring every cent of a "Waterfall" payment is traceable to a specific loan ID.

**views.py: Contains the application controller logic and API endpoints.**

* **dashboard_api & transact_api:** JSON endpoints that power the Vue.js frontend. I used Django’s transaction.atomic blocks here to ensure that financial updates either succeed completely or roll back, preventing partial (corrupt) data entries.

* **transact_api:** Houses the Waterfall Algorithm. I chose this sequential logic to automate debt priority, removing the burden of manual loan selection from the user.

* **admin_dashboard_api:** Aggregates platform-wide capital for the super-admin view.

**urls.py: Defines URL routing.** * I explicitly separated template routes (e.g., /dashboard) from API data routes (e.g., /api/data/) to keep the frontend and backend concerns decoupled.

**tests.py: A suite of unit tests.** * A suite of unit tests. I focused specifically on "Edge Case" tests, such as verifying that the system prevents withdrawals that would result in a negative balance and ensuring the Waterfall Algorithm correctly handles payments exceeding the total debt.

### Templates (`finance/templates/finance/`)

* **layouts.html:** The base template. I used Tailwind CSS classes here to build a responsive "Hamburger" navigation menu, ensuring the site navigation remains accessible on mobile devices.

* **index.html (User Dashboard):** A hybrid template mounting a Vue.js application. I chose Vue.js for this view to provide an "App-like" feel, allowing users to switch between Savings and Shares views instantly without a browser refresh.

* **admin_dashboard.html:** A specialized interface for superusers to manage the "Share Capital Pool." It uses reactive components to show how Bond investments affect the Sacco’s total liquidity.

* **staff_dashboard.html:** Used by loan officers. I implemented asynchronous "Approve/Reject" buttons here so officers can process high volumes of applications without losing their scroll position on the page.

* **landing.html:** The public-facing page. I used CSS Flexbox and Grid to ensure the marketing "Hero" section scales beautifully from 4k monitors down to small mobile screens.

* **loan_apply.html:** A functional form with front-end validation to prevent invalid data (like negative loan terms) from ever hitting the server.

## Mobile Responsiveness

To satisfy the strict requirement for mobile-responsiveness, I utilized a mobile-first design approach using Tailwind CSS. Financial applications are notoriously difficult to display on small screens due to data-heavy tables. I solved this by implementing:

* **Responsive Overflows:** Ledgers and transaction histories utilize horizontal scroll containers and card-based layouts for mobile viewports.
* **Dynamic Navigation:** A responsive "Hamburger" menu was built into the `layouts.html` to ensure the dashboard remains accessible on smartphones.
* **Flexible Grids:** The landing page and dashboard cards use CSS Flexbox and Grid to scale beautifully from 4K monitors down to small mobile devices.

## How to Run the Application

1.  **Install Dependencies:**
    Navigate to the project directory and install the required packages.
    ```bash
    pip install -r requirements.txt
    ```

2.  **Apply Database Migrations:**
    Initialize the SQLite database schema.
    ```bash
    python manage.py makemigrations finance
    python manage.py migrate
    ```

3.  **Create a Superuser (Admin):**
    A superuser account is required to access the Staff and Admin portals.
    ```bash
    python manage.py createsuperuser
    ```

4.  **Run the Server:**
    Start the development server.
    ```bash
    python manage.py runserver
    ```

5.  **Access the Application:**
    * **User Portal:** Visit `http://127.0.0.1:8000/` to register and transact as a standard member.
    * **Admin Portal:** Login with your superuser credentials to be automatically redirected to the Admin Dashboard for capital management.