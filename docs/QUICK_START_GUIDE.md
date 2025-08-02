# Ships Management System - Quick Start Guide

## Getting Started

This guide provides quick examples to help you get started with the Ships Management System APIs.

## Prerequisites

- Python 3.8+
- Django 4.0+
- Basic understanding of Django models and views

## Installation & Setup

1. **Clone the repository**:
```bash
git clone <repository-url>
cd ships-management-system
```

2. **Install dependencies**:
```bash
pip install -r requirements.txt
```

3. **Run migrations**:
```bash
python manage.py migrate
```

4. **Create superuser**:
```bash
python manage.py createsuperuser
```

5. **Start development server**:
```bash
python manage.py runserver
```

## Common Use Cases

### 1. Creating a Contract

```python
from ShipOps.models import Contract
from django.contrib.auth.models import User

# Create a new contract
contract = Contract.objects.create(
    charterer="ABC Shipping Co.",
    owner="XYZ Maritime Ltd.",
    vessel="MV Ocean Star",
    cargo="Crude Oil",
    quantity="50,000 MT",
    load_port="Ras Tanura",
    discharge_port="Rotterdam",
    freight="USD 25,000",
    contract_start="2024-01-15",
    contract_end="2024-02-15",
    status="draft",
    created_by=user
)

print(f"Contract created with ID: {contract.id}")
```

### 2. Creating an Invoice

```python
from ShipOps.models import Invoice, Contract

# Get the contract
contract = Contract.objects.get(id=1)

# Create invoice
invoice = Invoice.objects.create(
    contract=contract,
    price_usd=100000.00,
    price_usd_in_word="One Hundred Thousand USD",
    aed_price=367000.00,
    aed_price_in_word="Three Hundred Sixty Seven Thousand AED",
    status=Invoice.STATUS_PENDING,
    due_date="2024-02-01",
    created_by=user
)

print(f"Invoice created: {invoice}")
```

### 3. Managing Vessels

```python
from ShipOps.models import Vessel, VesselDocument, VesselMaintenance

# Create a vessel
vessel = Vessel.objects.create(
    name="MV Ocean Star",
    imo_number="1234567",
    vessel_type="Tanker",
    built_year=2020,
    flag="Panama",
    gross_tonnage=25000.00,
    status="operational"
)

# Add a document
document = VesselDocument.objects.create(
    vessel=vessel,
    document_type="safety",
    title="Safety Certificate",
    issue_date="2024-01-01",
    expiry_date="2025-01-01"
)

# Schedule maintenance
maintenance = VesselMaintenance.objects.create(
    vessel=vessel,
    maintenance_type="Engine Overhaul",
    description="Annual engine maintenance",
    scheduled_date="2024-03-15",
    status="scheduled"
)
```

### 4. Working with Notifications

```python
from ShipOps.utils import create_notification, check_approaching_deadlines

# Create a single notification
notification = create_notification(
    user=user,
    title="Contract Expiring Soon",
    message="Contract #123 expires in 7 days",
    notification_type="deadline",
    related_object_type="contract",
    related_object_id=123,
    send_email=True
)

# Check for approaching deadlines
summary = check_approaching_deadlines(days_threshold=7)
print(f"Created notifications: {summary}")

# Get user notifications
from ShipOps.utils import get_user_notifications
notifications = get_user_notifications(user, unread_only=True, limit=5)
```

### 5. User Management and Permissions

```python
from django.contrib.auth.models import User
from ShipsAuth.models import UserRole, UserPermissions

# Create a user with role
user = User.objects.create_user(
    username="john_doe",
    email="john@example.com",
    first_name="John",
    last_name="Doe"
)

# Assign role
role = UserRole.objects.get(name="operations_staff")
user_profile = UserProfile.objects.create(
    user=user,
    role=role,
    department="Operations"
)

# Set permissions
permissions = UserPermissions.objects.create(user=user)
role.set_default_permissions(permissions)
permissions.save()
```

## Working with Forms

### Contract Form Example

```python
from ShipOps.forms import ContractForm

# In a view
def create_contract_view(request):
    if request.method == 'POST':
        form = ContractForm(request.POST)
        if form.is_valid():
            contract = form.save(commit=False)
            contract.created_by = request.user
            contract.save()
            return redirect('contract_detail', contract_id=contract.id)
    else:
        form = ContractForm()
    
    return render(request, 'contracts/create.html', {'form': form})
```

### Invoice Form Example

```python
from ShipOps.forms import InvoiceForm

def create_invoice_view(request):
    if request.method == 'POST':
        form = InvoiceForm(request.POST)
        if form.is_valid():
            invoice = form.save(commit=False)
            invoice.created_by = request.user
            invoice.save()
            return redirect('invoice_detail', invoice_id=invoice.id)
    else:
        form = InvoiceForm()
    
    return render(request, 'invoices/create.html', {'form': form})
```

## API Endpoints Usage

### Using cURL Examples

#### Get all contracts:
```bash
curl -X GET http://localhost:8000/contract/ \
  -H "Content-Type: application/json" \
  -b cookies.txt
```

#### Create a new contract:
```bash
curl -X POST http://localhost:8000/contract/new/ \
  -H "Content-Type: application/json" \
  -d '{
    "charterer": "ABC Shipping",
    "vessel": "MV Example",
    "cargo": "Oil",
    "status": "draft"
  }' \
  -b cookies.txt
```

#### Update contract status:
```bash
curl -X POST http://localhost:8000/contract/123/change-state/ \
  -H "Content-Type: application/json" \
  -d '{"status": "active"}' \
  -b cookies.txt
```

### JavaScript/AJAX Examples

```javascript
// Get contracts list
fetch('/contract/')
  .then(response => response.json())
  .then(data => console.log(data));

// Create notification
fetch('/notifications/create/', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'X-CSRFToken': getCookie('csrftoken')
  },
  body: JSON.stringify({
    title: 'New Alert',
    message: 'This is a test notification',
    notification_type: 'system'
  })
});

// Mark notification as read
fetch('/notifications/123/read/', {
  method: 'POST',
  headers: {
    'X-CSRFToken': getCookie('csrftoken')
  }
});
```

## Permission Checking

### In Views

```python
from django.contrib.auth.decorators import login_required
from django.http import HttpResponseForbidden

@login_required
def contract_edit_view(request, contract_id):
    # Check permissions
    if not (hasattr(request.user, 'permissions') and 
            request.user.permissions.can_edit_contracts):
        return HttpResponseForbidden("You don't have permission to edit contracts")
    
    contract = get_object_or_404(Contract, id=contract_id)
    # ... rest of view logic
```

### In Templates

```html
{% if user.permissions.can_edit_contracts %}
  <a href="{% url 'contract_edit' contract.id %}" class="btn btn-primary">Edit</a>
{% endif %}

{% if user.permissions.can_delete_contracts %}
  <a href="{% url 'contract_delete' contract.id %}" class="btn btn-danger">Delete</a>
{% endif %}
```

## Common Patterns

### 1. Bulk Operations

```python
# Bulk create contracts
contracts_data = [
    {"charterer": "Company A", "vessel": "Ship 1"},
    {"charterer": "Company B", "vessel": "Ship 2"},
]

contracts = []
for data in contracts_data:
    contract = Contract(**data, created_by=user)
    contracts.append(contract)

Contract.objects.bulk_create(contracts)
```

### 2. Filtering and Searching

```python
from django.db.models import Q

# Filter contracts by status
active_contracts = Contract.objects.filter(status='active')

# Search contracts by vessel or charterer
search_term = "Ocean"
contracts = Contract.objects.filter(
    Q(vessel__icontains=search_term) | 
    Q(charterer__icontains=search_term)
)

# Get contracts expiring soon
from datetime import datetime, timedelta
expiring_soon = Contract.objects.filter(
    contract_end__lte=datetime.now() + timedelta(days=7)
)
```

### 3. Generating Reports

```python
from django.db.models import Count, Sum, Avg

# Contract statistics
stats = {
    'total_contracts': Contract.objects.count(),
    'active_contracts': Contract.objects.filter(status='active').count(),
    'total_value': Invoice.objects.aggregate(Sum('price_usd'))['price_usd__sum'] or 0,
    'avg_value': Invoice.objects.aggregate(Avg('price_usd'))['price_usd__avg'] or 0,
}

# Monthly contract creation
monthly_stats = Contract.objects.extra(
    select={'month': 'EXTRACT(month FROM created_at)'}
).values('month').annotate(count=Count('id'))
```

## Error Handling

### Try-Catch Patterns

```python
try:
    contract = Contract.objects.get(id=contract_id)
except Contract.DoesNotExist:
    messages.error(request, "Contract not found")
    return redirect('contract_list')
except Exception as e:
    logger.error(f"Error retrieving contract: {e}")
    messages.error(request, "An unexpected error occurred")
    return redirect('dashboard')
```

### Form Validation

```python
def process_contract_form(request):
    form = ContractForm(request.POST)
    if form.is_valid():
        try:
            contract = form.save(commit=False)
            contract.created_by = request.user
            contract.save()
            messages.success(request, "Contract created successfully")
            return redirect('contract_detail', contract_id=contract.id)
        except Exception as e:
            messages.error(request, f"Failed to save contract: {e}")
    else:
        for field, errors in form.errors.items():
            for error in errors:
                messages.error(request, f"{field}: {error}")
    
    return render(request, 'contracts/create.html', {'form': form})
```

## Testing

### Model Tests

```python
from django.test import TestCase
from ShipOps.models import Contract, Invoice

class ContractModelTest(TestCase):
    def setUp(self):
        self.contract = Contract.objects.create(
            charterer="Test Charterer",
            vessel="Test Vessel",
            status="draft"
        )
    
    def test_contract_creation(self):
        self.assertEqual(self.contract.charterer, "Test Charterer")
        self.assertEqual(self.contract.status, "draft")
    
    def test_contract_str(self):
        expected = f"Contract #{self.contract.id} for vessel {self.contract.vessel}"
        self.assertEqual(str(self.contract), expected)
```

### View Tests

```python
from django.test import TestCase, Client
from django.contrib.auth.models import User
from django.urls import reverse

class ContractViewTest(TestCase):
    def setUp(self):
        self.client = Client()
        self.user = User.objects.create_user(
            username='testuser',
            password='testpass'
        )
        self.client.login(username='testuser', password='testpass')
    
    def test_contract_list_view(self):
        response = self.client.get(reverse('contract_list'))
        self.assertEqual(response.status_code, 200)
    
    def test_contract_create_view(self):
        response = self.client.post(reverse('contract_new'), {
            'charterer': 'Test Charterer',
            'vessel': 'Test Vessel',
            'status': 'draft'
        })
        self.assertEqual(response.status_code, 302)  # Redirect after creation
```

## Tips and Best Practices

1. **Always check permissions** before allowing users to perform actions
2. **Use transactions** for operations that involve multiple model changes
3. **Validate input** both on the frontend and backend
4. **Log important actions** for audit trails
5. **Handle exceptions gracefully** and provide user-friendly error messages
6. **Use notifications** to keep users informed about important events
7. **Test your code** thoroughly, especially permission checks
8. **Follow Django conventions** for URL patterns and view names

## Next Steps

- Read the full [API Documentation](API_DOCUMENTATION.md) for detailed information
- Check out the [Frontend Documentation](FRONTEND_COMPONENTS.md) for UI components
- Review the [Deployment Guide](DEPLOYMENT_GUIDE.md) for production setup
- See [Contributing Guidelines](CONTRIBUTING.md) for development workflow