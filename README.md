# HRIS Simulation Server

This is a simulation of the HRIS (Human Resource Information System) that provides JWT-based single sign-on (SSO) to the Payroll and TEV systems, along with REST API endpoints for employee and attendance data.

## Setup

1. Install dependencies:
```bash
cd HRIS
npm install
```

2. Start the HRIS server:
```bash
npm start
```

The server will run on `http://localhost:3001`

## Features

- **Employee Login**: Login with Employee ID (EMP001-EMP082) and password (pass123)
- **JWT Generation**: Generates signed JWT tokens for SSO
- **Navigation**: Links to Payroll and TEV systems
- **Dummy Data**: Includes 82 employees with full profiles and attendance records
- **REST API**: Provides employee and attendance data endpoints for integration
- **Dynamic Attendance**: Generates 15 months of attendance data (12 months back + 3 months forward)

## Usage

### Web Interface
1. Access the HRIS portal at `http://localhost:3001`
2. Login with any employee ID (e.g., EMP001) and password (pass123)
3. Click "Open Payroll" or "Open TEV" to navigate to the respective systems
4. The JWT token is passed via URL query parameter and validated by the Laravel application

### API Endpoints

#### Authentication & SSO
- `GET /` - Login page
- `POST /login` - Process login and show dashboard
- `GET /get-token/:employeeId` - Generate JWT token for debugging
- `GET /launch-payroll/:employeeId` - Redirect to Payroll with JWT
- `GET /launch-tev/:employeeId` - Redirect to TEV with JWT

#### Employee Data API
- `GET /api` - API information and endpoint list
- `GET /api/employees` - Returns all employees with optional filters:
  - `division_id` (optional) - Filter by division ID (1-4)
  - `employment_status` (optional) - Filter by status (Permanent, Casual, Contractual, Job Order)
  - `salary_grade` (optional) - Filter by salary grade (6-28)
- `GET /api/employees/:id` - Returns single employee profile
- `GET /api/attendance` - Returns attendance records with filters:
  - `employee_id` (optional) - Filter by specific employee
  - `cutoff_start` (optional) - Start date (YYYY-MM-DD)
  - `cutoff_end` (optional) - End date (YYYY-MM-DD)
  - `period` (optional) - Period filter (YYYY-MM format)
  - `cutoff` (optional) - Cutoff filter ('1st' or '2nd')
- `GET /api/divisions` - Returns division reference data

## API Response Formats

### Employees Endpoint
```json
{
  "total": 82,
  "data": [
    {
      "employee_id": "EMP001",
      "employee_no": "EMP-0001",
      "last_name": "SANTOS",
      "first_name": "MARIA",
      "middle_name": "REYES",
      "position_title": "Administrative Officer V",
      "plantilla_item_no": "PLTL-0123",
      "salary_grade": 18,
      "step": 3,
      "basic_monthly_salary": 52123,
      "division_id": 1,
      "division_name": "Office of the Regional Director",
      "division_code": "ORD",
      "employment_status": "Permanent",
      "official_station": "Davao City",
      "date_original_appointment": "2010-05-15",
      "last_promotion_date": "2022-01-10",
      "gsis_bp_no": "1234-123456-001",
      "gsis_crn": "1000001",
      "pagibig_mid_no": "123-456-789",
      "philhealth_no": "12-123456789-0",
      "tin": "123-456-789-123"
    }
  ]
}
```

### Attendance Endpoint
```json
[
  {
    "employee_id": "EMP001",
    "cutoff_start": "2024-01-01",
    "cutoff_end": "2024-01-15",
    "days_present": 10,
    "lwop_days": 1,
    "late_minutes": 45,
    "undertime_minutes": 30
  }
]
```

## JWT Configuration

The JWT configuration is in `config.js`:
- Secret: `dole-hris-payroll-shared-secret-2024`
- Expiration: 1 hour
- Issuer: `hris-system`
- Audience: `payroll-system`

### JWT Payload Structure
```json
{
  "sub": "EMP001",
  "iss": "hris-system",
  "aud": "payroll-system",
  "employeeId": "EMP001",
  "name": "MARIA SANTOS",
  "email": "maria.santos@dole.gov.ph",
  "department": "Office of the Regional Director",
  "fullProfile": { /* Complete employee data */ }
}
```

## Laravel Integration

The Laravel application receives the JWT token at:
- Payroll: `http://localhost:8000/hris-auth?token={jwt}`
- TEV: `http://localhost:8000/tev-hris-auth?token={jwt}`

The JWT middleware (`app/Http/Middleware/JwtAuth.php`) validates the token and stores user data in session.

## Data Structure

### Employee Database
- **Total Employees**: 82 (EMP001-EMP082)
- **Divisions**: 4 main divisions (ORD, IMSD, TSSD, LLCD)
- **Positions**: 23 different position titles (SG 6-28)
- **Employment Status**: Mix of Permanent, Casual, Contractual, Job Order
- **Salary Grades**: SG 6-28 with step increments (1-8)

### Attendance Records
- **Coverage**: 12 months historical + 3 months future
- **Cutoffs**: Semi-monthly (1-15, 16-end)
- **Fields**: days_present, lwop_days, late_minutes, undertime_minutes
- **Generation**: Seeded random data for consistency

## Demo Accounts

Key demo accounts (password: `pass123` for all):
- **EMP032** — Divina Torres. Corpuz (Payroll Officer)
- **EMP076** — Jose Torres. Torres (HRMO)
- **EMP052** — Ricardo Manalo. Macapagal (Accountant)
- **EMP077** — Teresita Aguilar. Tolentino (ARD)
- **EMP003** — Maricel Garcia. Ocampo (Cashier)

Any EMP001-EMP082 can be used for testing.

## Deployment

### Local Development
```bash
cd HRIS
npm install
npm start
```

### Render Deployment
1. Push the HRIS folder to GitHub
2. Create a new Web Service on Render
3. Connect your repository and select the HRIS folder
4. Render will auto-detect the `render.yaml` configuration
5. Deploy - the service will be available at your Render URL

### Environment Variables
- `PORT` - Server port (default: 3001, Render uses 10000)
- No other environment variables required for the unified service

### Deployment Notes
- The unified HRIS service includes both SSO functionality and REST API endpoints
- All data is generated dynamically, no database required
- Seeded random data ensures consistency across deployments
- Supports 15 months of attendance data (12 months historical + 3 months future)

## Migration Summary

This unified HRIS service now includes:
- ✅ JWT-based SSO authentication
- ✅ Employee data REST API
- ✅ Attendance data REST API  
- ✅ Division reference data
- ✅ 82 employees with complete profiles
- ✅ Dynamic attendance generation
- ✅ Deployment-ready configuration

The separate employee-api service is no longer needed - all functionality has been merged into this single service.
