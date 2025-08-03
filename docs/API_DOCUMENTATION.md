# Ships Management System - API Documentation

## Table of Contents

1. [Overview](#overview)
2. [Data Models](#data-models)
3. [API Endpoints](#api-endpoints)
4. [Forms](#forms)
5. [Utility Functions](#utility-functions)
6. [Authentication & Permissions](#authentication--permissions)
7. [Usage Examples](#usage-examples)
8. [Error Handling](#error-handling)

## Overview

The Ships Management System is a comprehensive Django-based platform for managing ship contracts, invoices, vessels, and related operations. It features role-based access control, notification systems, and comprehensive vessel management capabilities.

### Key Features

- **Contract Management**: Create, edit, and track ship reservation contracts
- **Invoice System**: Generate and manage invoices with multi-currency support
- **Vessel Management**: Track vessels, documents, and maintenance schedules
- **Authentication System**: Role-based permissions and user management
- **Notification System**: Automated alerts and deadline monitoring
- **Audit Logging**: Track all user actions and changes

---

## Data Models

### ShipOps Models

#### Contact Model

**Location**: `ShipOps/models.py`

Stores bilingual contact information for users and clients.

```python
class Contact(models.Model):
    ar_name = models.CharField(max_length=200)  # Full Arabic name
    en_name = models.CharField(max_length=200, null=True, blank=True)  # Full English name
    ar_fname = models.CharField(max_length=100, null=True, blank=True)  # Arabic first name
    ar_lname = models.CharField(max_length=100, null=True, blank=True)  # Arabic last name
    en_fname = models.CharField(max_length=100, null=True, blank=True)  # English first name
    en_lname = models.CharField(max_length=100, null=True, blank=True)  # English last name
    phone_number = models.CharField(max_length=20, null=True, blank=True)  # Contact phone
    email = models.EmailField(unique=True, null=True, blank=True)  # Contact email
    created_at = models.DateTimeField(auto_now_add=True)  # Creation timestamp
```

**Methods**:
- `ar_full_name()`: Returns constructed full Arabic name
- `__str__()`: Returns Arabic name for string representation

#### Contract Model

**Location**: `ShipOps/models.py`

Represents ship reservation contracts with comprehensive tracking capabilities.

```python
class Contract(models.Model):
    # Charter Party Information
    charter_party_dated = models.DateTimeField(default=timezone.now)
    charterer = models.CharField(max_length=150, null=True, blank=True)
    owner = models.CharField(max_length=150, null=True, blank=True)
    charter_party_form = models.CharField(max_length=150, null=True, blank=True)
    vessel = models.CharField(max_length=150, null=True, blank=True)
    charter_party_speed = models.CharField(max_length=150, null=True, blank=True)
    
    # Cargo Information
    last_three_cargoes = models.CharField(max_length=150, null=True, blank=True)
    cargo = models.CharField(max_length=150, null=True, blank=True)
    quantity = models.CharField(max_length=150, null=True, blank=True)
    heating = models.CharField(max_length=150, null=True, blank=True)
    
    # Port Information
    load_port = models.CharField(max_length=150, null=True, blank=True)
    laycan = models.CharField(max_length=150, null=True, blank=True)
    discharge_port = models.CharField(max_length=150, null=True, blank=True)
    
    # Commercial Terms
    freight = models.CharField(max_length=150, null=True, blank=True)
    demurrage = models.CharField(max_length=150, null=True, blank=True)
    laytime = models.CharField(max_length=150, null=True, blank=True)
    payment_terms = models.CharField(max_length=150, null=True, blank=True)
    payment_to = models.CharField(max_length=150, null=True, blank=True)
    brokers = models.CharField(max_length=150, null=True, blank=True)
    commission = models.CharField(max_length=150, null=True, blank=True)
    
    # Status and Tracking
    state = models.IntegerField(default=0, null=True, blank=True)  # Legacy state field
    status = models.CharField(max_length=30, choices=[...], default='draft')
    contract_start = models.DateTimeField(default=timezone.now, null=True, blank=True)
    contract_end = models.DateTimeField(default=timezone.now, null=True, blank=True)
    
    # Metadata
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    created_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True, related_name='created_contracts')
    updated_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True, related_name='updated_contracts')
    
    # Additional Contract Information
    contract_number = models.CharField(max_length=50, unique=True, null=True, blank=True)
    contract_type = models.CharField(max_length=50, null=True, blank=True)
    category = models.CharField(max_length=50, null=True, blank=True)
    tags = models.JSONField(null=True, blank=True)
    risk_level = models.CharField(max_length=20, choices=[...], default='medium')
    reminder_days = models.IntegerField(default=7, help_text="Days before contract end to send reminder")
```

**Status Choices**:
- `draft`: Initial state
- `pending_approval`: Awaiting approval
- `approved`: Approved and ready
- `active`: Currently active
- `completed`: Finished
- `cancelled`: Cancelled
- `disputed`: Under dispute

**Properties**:
- `invoice`: Returns associated invoice object
- `invoices`: Returns all invoices for this contract
- `contract_value`: Returns contract value in USD
- `contract_value_aed`: Returns contract value in AED
- `contract_value_in_words`: Returns USD amount in words
- `contract_value_aed_in_words`: Returns AED amount in words

**Methods**:
- `__str__()`: Returns formatted contract identifier

#### Invoice Model

**Location**: `ShipOps/models.py`

Represents financial invoices associated with contracts.

```python
class Invoice(models.Model):
    # Status constants
    STATUS_PENDING = 0
    STATUS_PAID = 1
    STATUS_OVERDUE = 2
    STATUS_CANCELLED = 3
    
    # Price Information
    price_usd = models.FloatField(default=0.0, null=True, blank=True)
    price_usd_in_word = models.CharField(max_length=150, default="", null=True, blank=True)
    aed_price = models.FloatField(default=0.0, null=True, blank=True)
    aed_price_in_word = models.CharField(max_length=150, default="", null=True, blank=True)
    
    # Status and Dates
    status = models.IntegerField(choices=STATUS_CHOICES, default=STATUS_PENDING)
    due_date = models.DateField(null=True, blank=True)
    notes = models.TextField(blank=True, null=True)
    created_at = models.DateTimeField(auto_now_add=True, null=True, blank=True)
    
    # Relationships
    contract = models.OneToOneField(Contract, on_delete=models.CASCADE, related_name='invoice_obj')
    created_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True, related_name='created_invoices')
    updated_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True, related_name='updated_invoices')
```

**Methods**:
- `is_overdue()`: Checks if invoice is past due date
- `get_status_display_class()`: Returns Bootstrap CSS class for status
- `__str__()`: Returns formatted invoice identifier

#### Vessel Model

**Location**: `ShipOps/models.py`

Manages vessel information and specifications.

```python
class Vessel(models.Model):
    name = models.CharField(max_length=100)
    imo_number = models.CharField(max_length=20, unique=True)
    vessel_type = models.CharField(max_length=50)
    built_year = models.IntegerField(null=True, blank=True)
    flag = models.CharField(max_length=50, blank=True)
    gross_tonnage = models.DecimalField(max_digits=10, decimal_places=2, null=True, blank=True)
    net_tonnage = models.DecimalField(max_digits=10, decimal_places=2, null=True, blank=True)
    length_overall = models.DecimalField(max_digits=8, decimal_places=2, null=True, blank=True)
    breadth = models.DecimalField(max_digits=8, decimal_places=2, null=True, blank=True)
    draft = models.DecimalField(max_digits=8, decimal_places=2, null=True, blank=True)
    status = models.CharField(max_length=20, choices=[...], default='operational')
    owner = models.CharField(max_length=100, blank=True)
    operator = models.CharField(max_length=100, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```

**Status Choices**:
- `operational`: Currently operational
- `maintenance`: Under maintenance
- `repair`: Under repair
- `docked`: Docked
- `unavailable`: Unavailable

#### VesselDocument Model

**Location**: `ShipOps/models.py`

Manages vessel-related documents and certificates.

```python
class VesselDocument(models.Model):
    vessel = models.ForeignKey(Vessel, on_delete=models.CASCADE, related_name='documents')
    document_type = models.CharField(max_length=50, choices=[...])
    title = models.CharField(max_length=100)
    file = models.FileField(upload_to='vessel_documents/')
    issue_date = models.DateField()
    expiry_date = models.DateField(null=True, blank=True)
    notes = models.TextField(blank=True)
    uploaded_at = models.DateTimeField(auto_now_add=True)
```

**Document Types**:
- `registration`: Registration Certificate
- `insurance`: Insurance
- `classification`: Classification Certificate
- `safety`: Safety Certificate
- `inspection`: Inspection Report
- `other`: Other

#### VesselMaintenance Model

**Location**: `ShipOps/models.py`

Tracks vessel maintenance schedules and records.

```python
class VesselMaintenance(models.Model):
    vessel = models.ForeignKey(Vessel, on_delete=models.CASCADE, related_name='maintenance_records')
    maintenance_type = models.CharField(max_length=50)
    description = models.TextField()
    scheduled_date = models.DateField()
    completion_date = models.DateField(null=True, blank=True)
    status = models.CharField(max_length=20, choices=[...], default='scheduled')
    cost = models.DecimalField(max_digits=10, decimal_places=2, null=True, blank=True)
    vendor = models.CharField(max_length=100, blank=True)
    notes = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```

**Status Choices**:
- `scheduled`: Scheduled
- `in_progress`: In Progress
- `completed`: Completed
- `delayed`: Delayed
- `cancelled`: Cancelled

#### UserAction Model

**Location**: `ShipOps/models.py`

Logs user actions for audit trail.

```python
class UserAction(models.Model):
    ACTION_TYPES = [
        ('view', 'View'),
        ('create', 'Create'),
        ('update', 'Update'),
        ('delete', 'Delete'),
        ('login', 'Login'),
        ('logout', 'Logout'),
        ('export', 'Export'),
        ('import', 'Import'),
        ('other', 'Other'),
    ]

    user = models.ForeignKey(User, on_delete=models.CASCADE, related_name='actions')
    action_type = models.CharField(max_length=10, choices=ACTION_TYPES)
    model_name = models.CharField(max_length=50)
    object_id = models.CharField(max_length=50, null=True, blank=True)
    action_details = models.JSONField(default=dict)
    timestamp = models.DateTimeField(auto_now_add=True)
    ip_address = models.GenericIPAddressField(null=True, blank=True)
```

#### Notification Model

**Location**: `ShipOps/models.py`

Manages user notifications and alerts.

```python
class Notification(models.Model):
    NOTIFICATION_TYPES = [
        ('contract', 'Contract'),
        ('invoice', 'Invoice'),
        ('vessel', 'Vessel'),
        ('maintenance', 'Maintenance'),
        ('document', 'Document'),
        ('deadline', 'Deadline'),
        ('system', 'System'),
        ('alert', 'Alert'),
    ]
    
    user = models.ForeignKey(User, on_delete=models.CASCADE, related_name='notifications')
    title = models.CharField(max_length=255)
    message = models.TextField()
    notification_type = models.CharField(max_length=20, choices=NOTIFICATION_TYPES)
    related_object_type = models.CharField(max_length=50, null=True, blank=True)
    related_object_id = models.CharField(max_length=50, null=True, blank=True)
    is_read = models.BooleanField(default=False)
    is_email_sent = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
```

**Methods**:
- `mark_as_read()`: Marks notification as read
- `get_absolute_url()`: Returns URL to related object

### ShipsAuth Models

#### SystemPages Model

**Location**: `ShipsAuth/models.py`

Represents system pages for navigation and permissions.

```python
class SystemPages(models.Model):
    endpoint = models.CharField(max_length=255)  # URL endpoint
    rendered_name = models.CharField(max_length=255)  # Display name
    has_submenu = models.BooleanField(default=False)  # Has submenu items
    parent = models.ForeignKey('self', null=True, blank=True, on_delete=models.CASCADE, related_name='submenus')
    is_nav_item = models.BooleanField(default=False)  # Show in navigation
```

**Methods**:
- `get_submenu()`: Returns all submenu pages
- `has_permission(occupation_id, page_id)`: Checks occupation permissions

#### Occupation Model

**Location**: `ShipsAuth/models.py`

Represents user roles/occupations in the system.

```python
class Occupation(models.Model):
    ar_name = models.CharField(max_length=250, unique=True)  # Arabic name
    en_name = models.CharField(max_length=250, unique=True)  # English name
    power = models.IntegerField(unique=True)  # Authority level
```

#### Permission Model

**Location**: `ShipsAuth/models.py`

Links occupations to accessible system pages.

```python
class Permission(models.Model):
    page = models.ForeignKey(SystemPages, on_delete=models.CASCADE)
    occupation = models.ForeignKey(Occupation, on_delete=models.CASCADE)
```

**Methods**:
- `get_page_object()`: Returns associated page
- `get_occupation_object()`: Returns associated occupation

#### Profile Model

**Location**: `ShipsAuth/models.py`

Extends Django User model with additional profile information.

```python
class Profile(models.Model):
    user_obj = models.OneToOneField(User, on_delete=models.CASCADE, related_name='auth_profile')
    occupation = models.ForeignKey(Occupation, on_delete=models.CASCADE, null=True, blank=True)
    token = models.CharField(max_length=255, null=True, blank=True)
    profile_image = models.CharField(max_length=255, null=True, blank=True)
```

#### UserRole Model

**Location**: `ShipsAuth/models.py`

Defines system-wide user roles for workflow management.

```python
class UserRole(models.Model):
    ROLE_CHOICES = [
        ('system_admin', 'System Administrator'),
        ('operations_manager', 'Operations Manager'),
        ('finance_officer', 'Finance Officer'),
        ('operations_staff', 'Operations Staff'),
        ('viewer', 'Viewer'),
        ('support_staff', 'Support Staff'),
    ]
    
    name = models.CharField(max_length=50, choices=ROLE_CHOICES)
    description = models.TextField(null=True, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```

**Methods**:
- `set_default_permissions(user_permissions)`: Sets default permissions based on role

#### UserProfile Model

**Location**: `ShipsAuth/models.py`

Extended user profile with role-based permissions.

```python
class UserProfile(models.Model):
    user = models.OneToOneField('auth.User', on_delete=models.CASCADE, related_name='ops_profile')
    role = models.ForeignKey(UserRole, on_delete=models.SET_NULL, null=True, blank=True)
    department = models.CharField(max_length=100, null=True, blank=True)
    can_view_contracts = models.BooleanField(default=True)
    can_edit_contracts = models.BooleanField(default=False)
    can_view_invoices = models.BooleanField(default=True)
    can_edit_invoices = models.BooleanField(default=False)
```

**Properties**:
- `is_finance`: Checks if user has finance role
- `is_management`: Checks if user has management role
- `is_operations`: Checks if user has operations role

#### UserPermissions Model

**Location**: `ShipsAuth/models.py`

Comprehensive permission system for fine-grained access control.

```python
class UserPermissions(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE, related_name='permissions')
    
    # Contract Management Permissions
    can_view_contracts = models.BooleanField(default=False)
    can_create_contracts = models.BooleanField(default=False)
    can_edit_contracts = models.BooleanField(default=False)
    can_delete_contracts = models.BooleanField(default=False)
    can_approve_contracts = models.BooleanField(default=False)
    
    # Invoice Management Permissions
    can_view_invoices = models.BooleanField(default=False)
    can_create_invoices = models.BooleanField(default=False)
    can_edit_invoices = models.BooleanField(default=False)
    can_delete_invoices = models.BooleanField(default=False)
    can_approve_invoices = models.BooleanField(default=False)
    
    # [Additional permissions for vessels, ports, crew, cargo, reports, users, settings, audit logs, documents, maintenance, billing, compliance, and risk management]
```

**Methods**:
- `get_permission_groups()`: Returns organized permission groups for frontend

---

## API Endpoints

### ShipOps URLs

**Base URL**: `/`

#### Contract Management

| Method | Endpoint | View Function | Description |
|--------|----------|---------------|-------------|
| GET | `/contract/` | `contract_list` | List all contracts |
| GET | `/contract/new/` | `contract_new` | Show contract creation form |
| POST | `/contract/new/` | `contract_new` | Create new contract |
| GET | `/contract/<int:contract_id>/` | `contract_detail` | View contract details |
| GET | `/contract/edit/<int:contract_id>/` | `contract_edit` | Show contract edit form |
| POST | `/contract/edit/<int:contract_id>/` | `contract_edit` | Update contract |
| POST | `/contract/delete/<int:contract_id>/` | `contract_delete` | Delete contract |
| POST | `/contract/<int:contract_id>/change-state/` | `contract_change_state` | Change contract state |

#### Invoice Management

| Method | Endpoint | View Function | Description |
|--------|----------|---------------|-------------|
| GET | `/invoice/` | `invoice_list` | List all invoices |
| GET | `/invoice/new/` | `invoice_new` | Show invoice creation form |
| POST | `/invoice/new/` | `invoice_new` | Create new invoice |
| GET | `/invoice/<int:invoice_id>/` | `invoice_detail` | View invoice details |
| GET | `/invoice/edit/<int:invoice_id>/` | `invoice_edit` | Show invoice edit form |
| POST | `/invoice/edit/<int:invoice_id>/` | `invoice_edit` | Update invoice |
| POST | `/invoice/delete/<int:invoice_id>/` | `invoice_delete` | Delete invoice |
| GET | `/invoice/<int:invoice_id>/report/` | `invoice_report_view` | Generate invoice report |

#### Vessel Management

| Method | Endpoint | View Function | Description |
|--------|----------|---------------|-------------|
| GET | `/vessel/` | `vessel_list` | List all vessels |
| GET | `/vessel/new/` | `vessel_create` | Show vessel creation form |
| POST | `/vessel/new/` | `vessel_create` | Create new vessel |
| GET | `/vessel/<int:vessel_id>/` | `vessel_detail` | View vessel details |
| GET | `/vessel/edit/<int:vessel_id>/` | `vessel_edit` | Show vessel edit form |
| POST | `/vessel/edit/<int:vessel_id>/` | `vessel_edit` | Update vessel |
| POST | `/vessel/delete/<int:vessel_id>/` | `vessel_delete` | Delete vessel |

#### Document Management

| Method | Endpoint | View Function | Description |
|--------|----------|---------------|-------------|
| GET | `/vessel/<int:vessel_id>/document/new/` | `document_create` | Show document upload form |
| POST | `/vessel/<int:vessel_id>/document/new/` | `document_create` | Upload new document |
| POST | `/document/<int:document_id>/delete/` | `document_delete` | Delete document |

#### Maintenance Management

| Method | Endpoint | View Function | Description |
|--------|----------|---------------|-------------|
| GET | `/vessel/<int:vessel_id>/maintenance/new/` | `maintenance_create` | Show maintenance creation form |
| POST | `/vessel/<int:vessel_id>/maintenance/new/` | `maintenance_create` | Create maintenance record |
| GET | `/maintenance/<int:maintenance_id>/edit/` | `maintenance_edit` | Show maintenance edit form |
| POST | `/maintenance/<int:maintenance_id>/edit/` | `maintenance_edit` | Update maintenance record |
| POST | `/maintenance/<int:maintenance_id>/delete/` | `maintenance_delete` | Delete maintenance record |

#### Reports

| Method | Endpoint | View Function | Description |
|--------|----------|---------------|-------------|
| GET | `/reports/contract-analytics/` | `contract_analytics_view` | Contract analytics dashboard |
| GET | `/reports/invoice-reports/` | `invoice_reports_view` | Invoice reports dashboard |
| GET | `/reports/vessel-performance/` | `vessel_performance_view` | Vessel performance reports |
| GET | `/reports/maintenance-report/` | `maintenance_report_view` | Maintenance reports |

#### Notifications

| Method | Endpoint | View Function | Description |
|--------|----------|---------------|-------------|
| GET | `/notifications/` | `notifications_list` | List user notifications |
| GET | `/notifications/<int:notification_id>/` | `notification_detail` | View notification details |
| POST | `/notifications/<int:notification_id>/read/` | `mark_notification_read` | Mark notification as read |
| POST | `/notifications/mark-all-read/` | `mark_all_notifications_read` | Mark all notifications as read |
| GET | `/notifications/settings/` | `notification_settings` | Notification settings page |
| GET | `/notifications/check/` | `check_notifications` | Check for new notifications |
| POST | `/notifications/run-checks/` | `run_notification_checks` | Run notification checks |

#### Dashboard

| Method | Endpoint | View Function | Description |
|--------|----------|---------------|-------------|
| GET | `/` | `landing_page` | Landing page for non-authenticated users |
| GET | `/dashboard/` | `dashboard_home` | Main dashboard for authenticated users |

### ShipsAuth URLs

**Base URL**: `/auth/`

#### User Management

| Method | Endpoint | View Function | Description |
|--------|----------|---------------|-------------|
| GET | `/auth/users/` | `user_list` | List all users |
| GET | `/auth/users/<int:user_id>/edit/` | `edit_user_view` | Show user edit form |
| POST | `/auth/users/<int:user_id>/edit/` | `edit_user_view` | Update user |
| POST | `/auth/users/<int:user_id>/delete/` | `delete_user_view` | Delete user |
| POST | `/auth/users/<int:user_id>/reset-password/` | `reset_user_password_view` | Reset user password |
| POST | `/auth/users/<int:user_id>/deactivate/` | `deactivate_user_view` | Deactivate user |
| POST | `/auth/users/<int:user_id>/activate/` | `activate_user_view` | Activate user |

#### Role Management

| Method | Endpoint | View Function | Description |
|--------|----------|---------------|-------------|
| GET | `/auth/roles/` | `role_list` | List all roles |
| GET | `/auth/roles/<int:role_id>/users/` | `role_users_view` | View users in role |
| GET | `/auth/roles/<int:role_id>/edit/` | `edit_role_view` | Show role edit form |
| POST | `/auth/roles/<int:role_id>/edit/` | `edit_role_view` | Update role |
| POST | `/auth/roles/<int:role_id>/delete/` | `delete_role_view` | Delete role |

#### Permission Management

| Method | Endpoint | View Function | Description |
|--------|----------|---------------|-------------|
| GET | `/auth/permission-groups/` | `get_permission_groups` | Get permission groups |
| GET | `/auth/permissions/<int:user_id>/` | `get_user_permissions` | Get user permissions |
| POST | `/auth/permissions/<int:user_id>/update/` | `update_user_permissions` | Update user permissions |
| GET | `/auth/roles/<int:role_id>/permissions/` | `get_role_permissions` | Get role permissions |
| POST | `/auth/roles/<int:role_id>/permissions/update/` | `update_role_permissions` | Update role permissions |

#### Analytics

| Method | Endpoint | View Function | Description |
|--------|----------|---------------|-------------|
| GET | `/auth/analytics/` | `user_analytics` | User analytics dashboard |

### Main URLs

**Base URL**: `/`

#### Authentication

| Method | Endpoint | View Function | Description |
|--------|----------|---------------|-------------|
| GET | `/login/` | `login_view` | Show login form |
| POST | `/login/` | `login_view` | Process login |
| POST | `/logout/` | `logout_view` | Process logout |
| GET | `/users/` | `user_list` | List users (main) |

---

## Forms

### ShipOps Forms

#### ContractForm

**Location**: `ShipOps/forms.py`

Form for creating and updating contracts with comprehensive field validation.

```python
class ContractForm(forms.ModelForm):
    # Status choices
    STATUS_CHOICES = [
        ('draft', 'Draft'),
        ('pending_approval', 'Pending Approval'),
        ('approved', 'Approved'),
        ('active', 'Active'),
        ('completed', 'Completed'),
        ('cancelled', 'Cancelled'),
        ('disputed', 'Disputed')
    ]
    
    # Risk level choices
    RISK_LEVEL_CHOICES = [
        ('low', 'Low'),
        ('medium', 'Medium'),
        ('high', 'High')
    ]
    
    # Contract type choices
    CONTRACT_TYPE_CHOICES = [
        ('voyage_charter', 'Voyage Charter'),
        ('time_charter', 'Time Charter'),
        ('bareboat_charter', 'Bareboat Charter'),
        # ... additional types
    ]
```

**Fields**:
- Charter party information (dated, charterer, owner, form, vessel, speed)
- Cargo details (last cargoes, cargo, quantity, heating)
- Port information (load port, laycan, discharge port)
- Commercial terms (freight, demurrage, laytime, payment terms)
- Status and tracking (state, contract dates, status)
- Additional metadata (contract number, type, category, risk level, tags)

**Widgets**: All fields use Bootstrap classes for consistent styling

#### InvoiceForm

**Location**: `ShipOps/forms.py`

Form for creating and updating invoices with multi-currency support.

```python
class InvoiceForm(forms.ModelForm):
    price_usd = forms.DecimalField(
        max_digits=15,
        decimal_places=2,
        required=True,
        widget=forms.NumberInput(attrs={'class': 'form-control', 'step': '0.01'})
    )
    
    aed_price = forms.DecimalField(
        max_digits=15,
        decimal_places=2,
        required=True,
        widget=forms.NumberInput(attrs={'class': 'form-control', 'step': '0.01', 'readonly': 'readonly'})
    )
```

**Fields**:
- `contract`: Associated contract (dropdown)
- `price_usd`: USD amount with decimal precision
- `price_usd_in_word`: USD amount in words (auto-generated)
- `aed_price`: AED amount (auto-calculated)
- `aed_price_in_word`: AED amount in words (auto-generated)
- `status`: Invoice status
- `due_date`: Payment due date
- `notes`: Additional notes

### ShipsAuth Forms

#### OccupationForm

**Location**: `ShipsAuth/forms.py`

Form for creating and updating user occupations/roles.

```python
class OccupationForm(forms.ModelForm):
    class Meta:
        model = Occupation
        fields = ['ar_name', 'en_name', 'power']
```

**Fields**:
- `ar_name`: Arabic name of occupation (required, unique)
- `en_name`: English name of occupation (required, unique)
- `power`: Authority level integer (required, unique)

#### SystemPagesForm

**Location**: `ShipsAuth/forms.py`

Form for managing system pages and navigation structure.

```python
class SystemPagesForm(forms.ModelForm):
    class Meta:
        model = SystemPages
        fields = ['endpoint', 'rendered_name', 'has_submenu', 'parent', 'is_nav_item']
```

**Fields**:
- `endpoint`: URL endpoint for the page
- `rendered_name`: Display name in navigation
- `has_submenu`: Boolean for submenu presence
- `parent`: Parent page for hierarchical structure
- `is_nav_item`: Whether to show in navigation

#### PermissionForm

**Location**: `ShipsAuth/forms.py`

Form for linking occupations to accessible pages.

```python
class PermissionForm(forms.ModelForm):
    class Meta:
        model = Permission
        fields = ['page', 'occupation']
```

#### ProfileForm

**Location**: `ShipsAuth/forms.py`

Form for user profile management.

```python
class ProfileForm(forms.ModelForm):
    class Meta:
        model = Profile
        fields = ['user_obj', 'occupation', 'token', 'profile_image']
```

#### LoginForm

**Location**: `ShipsAuth/forms.py`

Simple login form with username and password.

```python
class LoginForm(forms.Form):
    username = forms.CharField(max_length=100)
    password = forms.CharField(widget=forms.PasswordInput)
```

#### RegisterForm

**Location**: `ShipsAuth/forms.py`

Comprehensive user registration form with validation.

```python
class RegisterForm(forms.ModelForm):
    password = forms.CharField(widget=forms.PasswordInput, required=False)
    confirm_password = forms.CharField(widget=forms.PasswordInput, required=False)
    profile_image = forms.ImageField(required=False)
    phone_number = forms.CharField(max_length=100, required=False)
    
    class Meta:
        model = User
        fields = ['username', 'email', 'first_name', 'last_name']
```

**Custom Validation**:
- `clean_username()`: Ensures username uniqueness
- `clean()`: Validates password confirmation
- `save()`: Handles password hashing and profile creation

---

## Utility Functions

### Notification Utilities

**Location**: `ShipOps/utils.py`

#### create_notification

Creates a single notification for a user.

```python
def create_notification(user, title, message, notification_type, 
                       related_object_type=None, related_object_id=None, send_email=False):
    """
    Create a notification for a user
    
    Args:
        user: User object or user ID
        title: Notification title
        message: Notification message
        notification_type: Type of notification ('contract', 'invoice', 'vessel', etc.)
        related_object_type: Type of related object (optional)
        related_object_id: ID of related object (optional)
        send_email: Whether to send an email notification
    
    Returns:
        Notification object
    """
```

**Usage Example**:
```python
# Create a contract deadline notification
notification = create_notification(
    user=request.user,
    title="Contract Ending Soon",
    message="Contract #123 expires in 7 days",
    notification_type='deadline',
    related_object_type='contract',
    related_object_id=123,
    send_email=True
)
```

#### create_notification_for_users

Creates the same notification for multiple users.

```python
def create_notification_for_users(users, title, message, notification_type, 
                                 related_object_type=None, related_object_id=None, send_email=False):
    """Create the same notification for multiple users"""
```

**Usage Example**:
```python
# Notify all finance team members
finance_users = User.objects.filter(groups__name='Finance')
notifications = create_notification_for_users(
    users=finance_users,
    title="Invoice Payment Due",
    message="Invoice #456 requires attention",
    notification_type='invoice',
    send_email=True
)
```

#### create_notification_for_group

Creates notifications for all users in a specific group.

```python
def create_notification_for_group(group_name, title, message, notification_type, 
                                 related_object_type=None, related_object_id=None, send_email=False):
    """Create notifications for all users in a group"""
```

**Usage Example**:
```python
# Notify entire maintenance team
notifications = create_notification_for_group(
    group_name='Maintenance',
    title="Urgent Maintenance Required",
    message="Vessel MV Example requires immediate attention",
    notification_type='maintenance',
    send_email=True
)
```

#### check_approaching_deadlines

Automated system for checking and creating deadline notifications.

```python
def check_approaching_deadlines(days_threshold=7):
    """
    Check for approaching deadlines and create notifications
    
    This function checks for:
    - Contracts about to expire
    - Documents about to expire
    - Upcoming maintenance tasks
    - Invoices near due date
    
    Returns:
        dict: Summary of notifications created
    """
```

**Checks Performed**:
1. **Contract Expiration**: Contracts ending within threshold
2. **Document Expiry**: Vessel documents expiring soon
3. **Maintenance Schedule**: Upcoming maintenance tasks
4. **Invoice Due Dates**: Payments approaching due date

**Usage Example**:
```python
# Run daily deadline checks
summary = check_approaching_deadlines(days_threshold=7)
print(f"Created {summary['contracts']} contract notifications")
print(f"Created {summary['documents']} document notifications")
print(f"Created {summary['maintenance']} maintenance notifications")
print(f"Created {summary['invoices']} invoice notifications")
```

#### get_user_notifications

Retrieves notifications for a specific user.

```python
def get_user_notifications(user, unread_only=False, limit=None):
    """
    Get notifications for a user
    
    Args:
        user: User object
        unread_only: If True, only return unread notifications
        limit: Maximum number of notifications to return
    
    Returns:
        QuerySet: Filtered notifications
    """
```

**Usage Example**:
```python
# Get recent unread notifications
recent_notifications = get_user_notifications(
    user=request.user,
    unread_only=True,
    limit=10
)

# Get all notifications for user
all_notifications = get_user_notifications(user=request.user)
```

#### mark_all_as_read

Marks all notifications as read for a user.

```python
def mark_all_as_read(user):
    """
    Mark all notifications as read for a user
    
    Args:
        user: User object
    
    Returns:
        bool: True if successful
    """
```

**Usage Example**:
```python
# Mark all notifications as read
success = mark_all_as_read(request.user)
if success:
    messages.success(request, "All notifications marked as read")
```

---

## Authentication & Permissions

### Role-Based Access Control

The system implements a comprehensive role-based access control (RBAC) system with multiple layers:

#### User Roles

1. **System Administrator**
   - Full system access
   - User management capabilities
   - System configuration

2. **Operations Manager**
   - Contract and vessel management
   - Report generation
   - Team oversight

3. **Finance Officer**
   - Invoice management
   - Financial reporting
   - Billing operations

4. **Operations Staff**
   - Contract creation
   - Basic vessel operations
   - Document management

5. **Viewer**
   - Read-only access
   - Report viewing
   - No modification rights

6. **Support Staff**
   - Limited operational access
   - Document uploading
   - Basic maintenance viewing

#### Permission Groups

The system organizes permissions into logical groups:

1. **Contract Management**
   - View, create, edit, delete, approve contracts

2. **Invoice Management**
   - View, create, edit, delete, approve invoices

3. **Vessel Management**
   - View, create, edit, delete vessels

4. **Document Management**
   - View, upload, delete documents

5. **Maintenance**
   - View, create, edit, delete maintenance records

6. **Reports**
   - View, generate, export reports

7. **User Management**
   - View, create, edit, delete users

8. **System Settings**
   - View, edit system configuration

#### Permission Checking

```python
# Check if user can edit contracts
if hasattr(user, 'permissions') and user.permissions.can_edit_contracts:
    # Allow contract editing
    pass

# Check role-based permissions
if user.ops_profile.role.name == 'operations_manager':
    # Allow manager-level operations
    pass

# Check occupation-based permissions
if SystemPages.has_permission(user.auth_profile.occupation.id, page_id):
    # Allow page access
    pass
```

### Authentication Flow

1. **Login**: Users authenticate via username/password
2. **Session Management**: Django session framework handles user sessions
3. **Permission Loading**: User permissions loaded on login
4. **Access Control**: Views check permissions before allowing access
5. **Audit Logging**: All actions logged for security audit

### Security Features

- **Password Hashing**: Django's built-in password hashing
- **Session Security**: Secure session management
- **CSRF Protection**: Cross-site request forgery protection
- **Permission Validation**: Multi-layer permission checking
- **Audit Trail**: Complete user action logging

---

## Usage Examples

### Contract Management Example

```python
# Create a new contract
from ShipOps.models import Contract
from ShipOps.forms import ContractForm

# Using the form
form_data = {
    'charterer': 'ABC Shipping Co.',
    'owner': 'XYZ Maritime Ltd.',
    'vessel': 'MV Example',
    'cargo': 'Crude Oil',
    'quantity': '50,000 MT',
    'load_port': 'Ras Tanura',
    'discharge_port': 'Rotterdam',
    'contract_start': '2024-01-15',
    'contract_end': '2024-02-15',
    'status': 'draft',
    'contract_type': 'voyage_charter',
    'risk_level': 'medium'
}

form = ContractForm(form_data)
if form.is_valid():
    contract = form.save(commit=False)
    contract.created_by = request.user
    contract.save()
```

### Invoice Creation Example

```python
# Create invoice for a contract
from ShipOps.models import Invoice, Contract

contract = Contract.objects.get(id=123)
invoice = Invoice.objects.create(
    contract=contract,
    price_usd=100000.00,
    price_usd_in_word="One Hundred Thousand USD",
    aed_price=367000.00,  # Assuming 3.67 exchange rate
    aed_price_in_word="Three Hundred Sixty Seven Thousand AED",
    status=Invoice.STATUS_PENDING,
    due_date='2024-02-01',
    created_by=request.user
)
```

### Vessel Management Example

```python
# Add a new vessel with document
from ShipOps.models import Vessel, VesselDocument

# Create vessel
vessel = Vessel.objects.create(
    name="MV Ocean Star",
    imo_number="1234567",
    vessel_type="Tanker",
    built_year=2020,
    flag="Panama",
    gross_tonnage=25000.00,
    status="operational",
    owner="Maritime Corp"
)

# Add vessel document
document = VesselDocument.objects.create(
    vessel=vessel,
    document_type="safety",
    title="Safety Certificate",
    issue_date="2024-01-01",
    expiry_date="2025-01-01",
    notes="Annual safety inspection passed"
)
```

### Notification System Example

```python
# Check for approaching deadlines and notify users
from ShipOps.utils import check_approaching_deadlines

# Run automated deadline check
summary = check_approaching_deadlines(days_threshold=7)

# Manual notification creation
from ShipOps.utils import create_notification

create_notification(
    user=contract.created_by,
    title="Contract Review Required",
    message=f"Contract {contract.id} needs review before expiration",
    notification_type='contract',
    related_object_type='contract',
    related_object_id=contract.id,
    send_email=True
)
```

### Permission Management Example

```python
# Set up user permissions
from ShipsAuth.models import UserPermissions, UserRole

# Create user role
role = UserRole.objects.create(
    name='operations_staff',
    description='Standard operations staff member'
)

# Create user permissions
permissions = UserPermissions.objects.create(user=user)
role.set_default_permissions(permissions)
permissions.save()

# Check permissions in views
def contract_edit_view(request, contract_id):
    if not (hasattr(request.user, 'permissions') and 
            request.user.permissions.can_edit_contracts):
        return HttpResponseForbidden()
    
    # Continue with edit logic
    contract = get_object_or_404(Contract, id=contract_id)
    # ...
```

### Report Generation Example

```python
# Generate contract analytics
from django.db.models import Count, Sum, Avg
from ShipOps.models import Contract, Invoice

# Contract statistics
stats = {
    'total_contracts': Contract.objects.count(),
    'active_contracts': Contract.objects.filter(status='active').count(),
    'draft_contracts': Contract.objects.filter(status='draft').count(),
    'total_value': Invoice.objects.aggregate(Sum('price_usd'))['price_usd__sum'] or 0,
    'average_value': Invoice.objects.aggregate(Avg('price_usd'))['price_usd__avg'] or 0,
}

# Monthly contract creation
monthly_contracts = Contract.objects.extra(
    select={'month': 'EXTRACT(month FROM created_at)'}
).values('month').annotate(count=Count('id'))
```

---

## Error Handling

### Common Error Responses

The system provides standardized error handling across all endpoints:

#### 400 Bad Request
- Invalid form data
- Missing required fields
- Validation errors

#### 401 Unauthorized
- User not authenticated
- Invalid credentials

#### 403 Forbidden
- Insufficient permissions
- Access denied to resource

#### 404 Not Found
- Resource does not exist
- Invalid URL endpoint

#### 500 Internal Server Error
- System error
- Database connection issues
- Unexpected exceptions

### Error Response Format

```json
{
    "error": true,
    "message": "Detailed error description",
    "code": "ERROR_CODE",
    "details": {
        "field_errors": {
            "field_name": ["Error message"]
        }
    }
}
```

### Custom Exception Handling

```python
# Custom exception handlers in views
try:
    contract = Contract.objects.get(id=contract_id)
except Contract.DoesNotExist:
    messages.error(request, "Contract not found")
    return redirect('contract_list')
except Exception as e:
    logger.error(f"Unexpected error in contract view: {e}")
    messages.error(request, "An unexpected error occurred")
    return redirect('dashboard')
```

### Logging

The system implements comprehensive logging for debugging and monitoring:

```python
import logging

logger = logging.getLogger(__name__)

# Log user actions
logger.info(f"User {user.username} created contract {contract.id}")

# Log errors
logger.error(f"Failed to send notification: {error}")

# Log security events
logger.warning(f"Unauthorized access attempt by {user.username}")
```

---

This documentation provides a comprehensive reference for all public APIs, functions, and components in the Ships Management System. For additional information or support, please refer to the inline code documentation or contact the development team.