# Ships Management System - Frontend Components Documentation

## Overview

This document describes the frontend components, templates, and UI patterns used in the Ships Management System.

## Template Structure

### Base Template

**Location**: `templates/base.html`

The main layout template that provides the common structure for all pages.

**Key Features**:
- Bootstrap 5 framework
- Responsive navigation bar
- User authentication status
- Notification dropdown
- Sidebar navigation
- Footer

**Usage**:
```html
{% extends 'base.html' %}

{% block title %}Page Title{% endblock %}

{% block content %}
  <!-- Page content goes here -->
{% endblock %}
```

### Landing Page

**Location**: `templates/landing.html`

Public-facing landing page for non-authenticated users.

**Features**:
- Hero section with system overview
- Feature highlights
- Login/registration links
- Responsive design

### Error Pages

**Location**: `templates/`

Custom error pages for better user experience:

- `403.html` - Forbidden access
- `404.html` - Page not found  
- `500.html` - Server error

## App-Specific Templates

### ShipOps Templates

**Location**: `templates/ShipOps/`

#### Contract Templates

1. **Contract List** (`contracts/list.html`)
   - Displays contracts in a data table
   - Search and filter functionality
   - Pagination support
   - Action buttons (view, edit, delete)

2. **Contract Detail** (`contracts/detail.html`)
   - Comprehensive contract information
   - Associated invoice display
   - Status indicators
   - Action buttons based on permissions

3. **Contract Form** (`contracts/form.html`)
   - Create/edit contract form
   - Field validation
   - Dynamic form sections
   - File upload support

4. **Contract Delete** (`contracts/delete.html`)
   - Confirmation dialog
   - Warning messages
   - Cancel/confirm actions

#### Invoice Templates

1. **Invoice List** (`invoices/list.html`)
   - Invoice table with status indicators
   - Filtering by status and date
   - Quick actions
   - Print/export options

2. **Invoice Detail** (`invoices/detail.html`)
   - Invoice information display
   - Payment status
   - Associated contract link
   - Print button

3. **Invoice Form** (`invoices/form.html`)
   - Currency conversion fields
   - Auto-calculation features
   - Contract selection
   - Due date picker

4. **Invoice Report** (`invoices/report.html`)
   - Printable invoice format
   - Company branding
   - Payment terms
   - Professional layout

#### Vessel Templates

1. **Vessel List** (`vessels/list.html`)
   - Grid/list view toggle
   - Vessel cards with key information
   - Status badges
   - Search functionality

2. **Vessel Detail** (`vessels/detail.html`)
   - Vessel specifications
   - Document management section
   - Maintenance history
   - Timeline view

3. **Vessel Form** (`vessels/form.html`)
   - Comprehensive vessel form
   - Technical specifications
   - Image upload
   - Validation rules

#### Dashboard Templates

1. **Dashboard Home** (`dashboard/home.html`)
   - Summary widgets
   - Recent activity
   - Charts and graphs
   - Quick action buttons

2. **Analytics Views**
   - Contract analytics
   - Invoice reports
   - Vessel performance
   - Maintenance reports

#### Notification Templates

1. **Notification List** (`notifications/list.html`)
   - Notification feed
   - Read/unread indicators
   - Filter options
   - Mark as read actions

2. **Notification Detail** (`notifications/detail.html`)
   - Full notification content
   - Related object links
   - Action buttons

### ShipsAuth Templates

**Location**: `templates/ShipsAuth/`

#### User Management Templates

1. **User List** (`users/list.html`)
   - User table with roles
   - Status indicators
   - Search and filter
   - Bulk actions

2. **User Form** (`users/form.html`)
   - User creation/editing
   - Role assignment
   - Permission management
   - Profile image upload

3. **Login/Registration**
   - Clean, professional design
   - Form validation
   - Password strength indicators
   - Remember me option

## UI Components

### Navigation Components

#### Main Navigation Bar

```html
<nav class="navbar navbar-expand-lg navbar-dark bg-primary">
  <div class="container">
    <a class="navbar-brand" href="{% url 'home' %}">
      Ships Management
    </a>
    
    <!-- User menu -->
    <div class="navbar-nav ms-auto">
      {% if user.is_authenticated %}
        <div class="nav-item dropdown">
          <a class="nav-link dropdown-toggle" href="#" data-bs-toggle="dropdown">
            {{ user.get_full_name|default:user.username }}
          </a>
          <ul class="dropdown-menu">
            <li><a class="dropdown-item" href="{% url 'profile' %}">Profile</a></li>
            <li><a class="dropdown-item" href="{% url 'logout' %}">Logout</a></li>
          </ul>
        </div>
      {% else %}
        <a class="nav-link" href="{% url 'login' %}">Login</a>
      {% endif %}
    </div>
  </div>
</nav>
```

#### Sidebar Navigation

```html
<div class="sidebar">
  <nav class="nav flex-column">
    {% if user.permissions.can_view_contracts %}
      <a class="nav-link" href="{% url 'contract_list' %}">
        <i class="fas fa-file-contract"></i> Contracts
      </a>
    {% endif %}
    
    {% if user.permissions.can_view_invoices %}
      <a class="nav-link" href="{% url 'invoice_list' %}">
        <i class="fas fa-receipt"></i> Invoices
      </a>
    {% endif %}
    
    {% if user.permissions.can_view_vessels %}
      <a class="nav-link" href="{% url 'vessel_list' %}">
        <i class="fas fa-ship"></i> Vessels
      </a>
    {% endif %}
  </nav>
</div>
```

### Data Display Components

#### Data Tables

```html
<div class="table-responsive">
  <table class="table table-striped table-hover">
    <thead class="table-dark">
      <tr>
        <th>Contract ID</th>
        <th>Vessel</th>
        <th>Charterer</th>
        <th>Status</th>
        <th>Actions</th>
      </tr>
    </thead>
    <tbody>
      {% for contract in contracts %}
        <tr>
          <td>{{ contract.id }}</td>
          <td>{{ contract.vessel }}</td>
          <td>{{ contract.charterer }}</td>
          <td>
            <span class="badge bg-{{ contract.status|status_color }}">
              {{ contract.get_status_display }}
            </span>
          </td>
          <td>
            <div class="btn-group btn-group-sm">
              <a href="{% url 'contract_detail' contract.id %}" class="btn btn-outline-primary">
                <i class="fas fa-eye"></i>
              </a>
              {% if user.permissions.can_edit_contracts %}
                <a href="{% url 'contract_edit' contract.id %}" class="btn btn-outline-warning">
                  <i class="fas fa-edit"></i>
                </a>
              {% endif %}
              {% if user.permissions.can_delete_contracts %}
                <a href="{% url 'contract_delete' contract.id %}" class="btn btn-outline-danger">
                  <i class="fas fa-trash"></i>
                </a>
              {% endif %}
            </div>
          </td>
        </tr>
      {% empty %}
        <tr>
          <td colspan="5" class="text-center text-muted">No contracts found</td>
        </tr>
      {% endfor %}
    </tbody>
  </table>
</div>
```

#### Status Indicators

```html
<!-- Contract Status Badge -->
{% if contract.status == 'draft' %}
  <span class="badge bg-secondary">Draft</span>
{% elif contract.status == 'active' %}
  <span class="badge bg-success">Active</span>
{% elif contract.status == 'completed' %}
  <span class="badge bg-info">Completed</span>
{% elif contract.status == 'cancelled' %}
  <span class="badge bg-danger">Cancelled</span>
{% endif %}

<!-- Invoice Status with Icon -->
<span class="badge bg-{{ invoice.get_status_display_class }}">
  {% if invoice.status == invoice.STATUS_PAID %}
    <i class="fas fa-check-circle"></i>
  {% elif invoice.status == invoice.STATUS_OVERDUE %}
    <i class="fas fa-exclamation-triangle"></i>
  {% elif invoice.status == invoice.STATUS_PENDING %}
    <i class="fas fa-clock"></i>
  {% endif %}
  {{ invoice.get_status_display }}
</span>
```

#### Cards and Widgets

```html
<!-- Summary Card -->
<div class="card">
  <div class="card-body">
    <div class="d-flex justify-content-between">
      <div>
        <h5 class="card-title">Total Contracts</h5>
        <h2 class="text-primary">{{ total_contracts }}</h2>
      </div>
      <div class="align-self-center">
        <i class="fas fa-file-contract fa-2x text-primary"></i>
      </div>
    </div>
  </div>
</div>

<!-- Vessel Card -->
<div class="card vessel-card">
  <div class="card-header d-flex justify-content-between align-items-center">
    <h6 class="card-title mb-0">{{ vessel.name }}</h6>
    <span class="badge bg-{{ vessel.status|vessel_status_color }}">
      {{ vessel.get_status_display }}
    </span>
  </div>
  <div class="card-body">
    <div class="row">
      <div class="col-sm-6">
        <small class="text-muted">IMO Number</small>
        <div>{{ vessel.imo_number }}</div>
      </div>
      <div class="col-sm-6">
        <small class="text-muted">Type</small>
        <div>{{ vessel.vessel_type }}</div>
      </div>
    </div>
  </div>
  <div class="card-footer">
    <a href="{% url 'vessel_detail' vessel.id %}" class="btn btn-sm btn-outline-primary">
      View Details
    </a>
  </div>
</div>
```

### Form Components

#### Form Layout

```html
<form method="post" enctype="multipart/form-data">
  {% csrf_token %}
  
  <div class="row">
    <div class="col-md-6">
      <div class="mb-3">
        <label for="{{ form.charterer.id_for_label }}" class="form-label">
          {{ form.charterer.label }}
        </label>
        {{ form.charterer }}
        {% if form.charterer.errors %}
          <div class="invalid-feedback d-block">
            {{ form.charterer.errors.0 }}
          </div>
        {% endif %}
      </div>
    </div>
    
    <div class="col-md-6">
      <div class="mb-3">
        <label for="{{ form.vessel.id_for_label }}" class="form-label">
          {{ form.vessel.label }}
        </label>
        {{ form.vessel }}
        {% if form.vessel.errors %}
          <div class="invalid-feedback d-block">
            {{ form.vessel.errors.0 }}
          </div>
        {% endif %}
      </div>
    </div>
  </div>
  
  <div class="d-flex justify-content-end">
    <a href="{% url 'contract_list' %}" class="btn btn-secondary me-2">Cancel</a>
    <button type="submit" class="btn btn-primary">Save Contract</button>
  </div>
</form>
```

#### Date/Time Pickers

```html
<div class="mb-3">
  <label for="{{ form.contract_start.id_for_label }}" class="form-label">
    Contract Start Date
  </label>
  <input type="datetime-local" 
         id="{{ form.contract_start.id_for_label }}"
         name="{{ form.contract_start.name }}"
         class="form-control"
         value="{{ form.contract_start.value|date:'Y-m-d\TH:i' }}">
</div>
```

#### Multi-Select Tags

```html
<div class="mb-3">
  <label for="{{ form.tags.id_for_label }}" class="form-label">Tags</label>
  <select multiple id="{{ form.tags.id_for_label }}" 
          name="{{ form.tags.name }}" 
          class="form-select" 
          size="5">
    {% for value, label in form.tags.field.choices %}
      <option value="{{ value }}" 
              {% if value in form.tags.value %}selected{% endif %}>
        {{ label }}
      </option>
    {% endfor %}
  </select>
</div>
```

### Notification Components

#### Notification Bell

```html
<div class="nav-item dropdown">
  <a class="nav-link position-relative" href="#" data-bs-toggle="dropdown">
    <i class="fas fa-bell"></i>
    {% if unread_notifications_count > 0 %}
      <span class="position-absolute top-0 start-100 translate-middle badge rounded-pill bg-danger">
        {{ unread_notifications_count }}
      </span>
    {% endif %}
  </a>
  
  <div class="dropdown-menu dropdown-menu-end notification-dropdown">
    <h6 class="dropdown-header">Notifications</h6>
    
    {% for notification in recent_notifications %}
      <a class="dropdown-item {% if not notification.is_read %}bg-light{% endif %}" 
         href="{% url 'notification_detail' notification.id %}">
        <div class="d-flex">
          <div class="flex-shrink-0">
            <i class="fas fa-{{ notification.notification_type|notification_icon }}"></i>
          </div>
          <div class="flex-grow-1 ms-2">
            <div class="fw-bold">{{ notification.title }}</div>
            <small class="text-muted">{{ notification.created_at|timesince }} ago</small>
          </div>
        </div>
      </a>
    {% empty %}
      <div class="dropdown-item text-center text-muted">
        No notifications
      </div>
    {% endfor %}
    
    <div class="dropdown-divider"></div>
    <a class="dropdown-item text-center" href="{% url 'notifications_list' %}">
      View All Notifications
    </a>
  </div>
</div>
```

#### Alert Messages

```html
{% if messages %}
  <div class="container mt-3">
    {% for message in messages %}
      <div class="alert alert-{{ message.tags }} alert-dismissible fade show" role="alert">
        <i class="fas fa-{{ message.tags|message_icon }}"></i>
        {{ message }}
        <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
      </div>
    {% endfor %}
  </div>
{% endif %}
```

### Search and Filter Components

#### Search Bar

```html
<div class="row mb-3">
  <div class="col-md-8">
    <form method="get" class="d-flex">
      <input type="text" 
             name="search" 
             class="form-control" 
             placeholder="Search contracts..." 
             value="{{ request.GET.search }}">
      <button type="submit" class="btn btn-outline-secondary ms-2">
        <i class="fas fa-search"></i>
      </button>
    </form>
  </div>
  
  <div class="col-md-4 text-end">
    {% if user.permissions.can_create_contracts %}
      <a href="{% url 'contract_new' %}" class="btn btn-primary">
        <i class="fas fa-plus"></i> New Contract
      </a>
    {% endif %}
  </div>
</div>
```

#### Filter Sidebar

```html
<div class="col-md-3">
  <div class="card">
    <div class="card-header">
      <h6 class="card-title mb-0">Filters</h6>
    </div>
    <div class="card-body">
      <form method="get">
        <div class="mb-3">
          <label class="form-label">Status</label>
          <select name="status" class="form-select">
            <option value="">All Statuses</option>
            <option value="draft" {% if request.GET.status == 'draft' %}selected{% endif %}>
              Draft
            </option>
            <option value="active" {% if request.GET.status == 'active' %}selected{% endif %}>
              Active
            </option>
            <option value="completed" {% if request.GET.status == 'completed' %}selected{% endif %}>
              Completed
            </option>
          </select>
        </div>
        
        <div class="mb-3">
          <label class="form-label">Date Range</label>
          <input type="date" name="date_from" class="form-control mb-2" 
                 value="{{ request.GET.date_from }}">
          <input type="date" name="date_to" class="form-control" 
                 value="{{ request.GET.date_to }}">
        </div>
        
        <button type="submit" class="btn btn-primary w-100">Apply Filters</button>
      </form>
    </div>
  </div>
</div>
```

### Pagination Component

```html
{% if is_paginated %}
  <nav aria-label="Page navigation">
    <ul class="pagination justify-content-center">
      {% if page_obj.has_previous %}
        <li class="page-item">
          <a class="page-link" href="?page=1{% if request.GET.search %}&search={{ request.GET.search }}{% endif %}">
            First
          </a>
        </li>
        <li class="page-item">
          <a class="page-link" href="?page={{ page_obj.previous_page_number }}{% if request.GET.search %}&search={{ request.GET.search }}{% endif %}">
            Previous
          </a>
        </li>
      {% endif %}
      
      <li class="page-item active">
        <span class="page-link">
          Page {{ page_obj.number }} of {{ page_obj.paginator.num_pages }}
        </span>
      </li>
      
      {% if page_obj.has_next %}
        <li class="page-item">
          <a class="page-link" href="?page={{ page_obj.next_page_number }}{% if request.GET.search %}&search={{ request.GET.search }}{% endif %}">
            Next
          </a>
        </li>
        <li class="page-item">
          <a class="page-link" href="?page={{ page_obj.paginator.num_pages }}{% if request.GET.search %}&search={{ request.GET.search }}{% endif %}">
            Last
          </a>
        </li>
      {% endif %}
    </ul>
  </nav>
{% endif %}
```

## JavaScript Components

### AJAX Form Submission

```javascript
// Generic AJAX form handler
function handleAjaxForm(formSelector, successCallback) {
    $(formSelector).on('submit', function(e) {
        e.preventDefault();
        
        const form = $(this);
        const formData = new FormData(this);
        
        $.ajax({
            url: form.attr('action'),
            type: 'POST',
            data: formData,
            processData: false,
            contentType: false,
            success: function(response) {
                if (response.success) {
                    successCallback(response);
                } else {
                    showErrors(response.errors);
                }
            },
            error: function(xhr, status, error) {
                showAlert('error', 'An error occurred. Please try again.');
            }
        });
    });
}

// Show notification alerts
function showAlert(type, message) {
    const alertHtml = `
        <div class="alert alert-${type} alert-dismissible fade show" role="alert">
            ${message}
            <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
        </div>
    `;
    $('.alert-container').html(alertHtml);
}
```

### Real-time Notifications

```javascript
// Check for new notifications
function checkNotifications() {
    $.get('/notifications/check/', function(data) {
        if (data.new_notifications > 0) {
            updateNotificationBadge(data.unread_count);
            showToast('You have new notifications!');
        }
    });
}

// Update notification badge
function updateNotificationBadge(count) {
    const badge = $('.notification-badge');
    if (count > 0) {
        badge.text(count).show();
    } else {
        badge.hide();
    }
}

// Check every 30 seconds
setInterval(checkNotifications, 30000);
```

### Data Tables Enhancement

```javascript
// Initialize DataTables
$(document).ready(function() {
    $('.data-table').DataTable({
        responsive: true,
        order: [[0, 'desc']],
        pageLength: 25,
        dom: 'Bfrtip',
        buttons: [
            'copy', 'csv', 'excel', 'pdf', 'print'
        ]
    });
});

// Bulk actions
$('.select-all').change(function() {
    $('.row-select').prop('checked', $(this).is(':checked'));
    updateBulkActions();
});

$('.row-select').change(function() {
    updateBulkActions();
});

function updateBulkActions() {
    const selectedCount = $('.row-select:checked').length;
    if (selectedCount > 0) {
        $('.bulk-actions').show();
        $('.selected-count').text(selectedCount);
    } else {
        $('.bulk-actions').hide();
    }
}
```

## CSS Customizations

### Custom Styles

```css
/* Custom color scheme */
:root {
    --primary-color: #0066cc;
    --secondary-color: #6c757d;
    --success-color: #28a745;
    --warning-color: #ffc107;
    --danger-color: #dc3545;
}

/* Sidebar styles */
.sidebar {
    min-height: calc(100vh - 56px);
    background-color: #f8f9fa;
    border-right: 1px solid #dee2e6;
}

.sidebar .nav-link {
    color: #333;
    padding: 0.75rem 1rem;
}

.sidebar .nav-link:hover {
    background-color: #e9ecef;
}

.sidebar .nav-link.active {
    background-color: var(--primary-color);
    color: white;
}

/* Status badges */
.badge-status-draft { background-color: #6c757d; }
.badge-status-active { background-color: #28a745; }
.badge-status-completed { background-color: #17a2b8; }
.badge-status-cancelled { background-color: #dc3545; }

/* Card enhancements */
.card-hover:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    transition: all 0.3s ease;
}

/* Form styles */
.form-floating > .form-select {
    padding-top: 1.625rem;
    padding-bottom: 0.625rem;
}

/* Loading spinner */
.spinner-border-sm {
    width: 1rem;
    height: 1rem;
}

/* Notification dropdown */
.notification-dropdown {
    width: 300px;
    max-height: 400px;
    overflow-y: auto;
}

.notification-dropdown .dropdown-item {
    white-space: normal;
    padding: 0.75rem;
}
```

## Template Tags and Filters

### Custom Template Tags

```python
# templatetags/ships_tags.py
from django import template

register = template.Library()

@register.filter
def status_color(status):
    """Return Bootstrap color class for status"""
    colors = {
        'draft': 'secondary',
        'active': 'success', 
        'completed': 'info',
        'cancelled': 'danger'
    }
    return colors.get(status, 'secondary')

@register.filter
def vessel_status_color(status):
    """Return color class for vessel status"""
    colors = {
        'operational': 'success',
        'maintenance': 'warning',
        'repair': 'danger',
        'docked': 'info'
    }
    return colors.get(status, 'secondary')

@register.inclusion_tag('components/status_badge.html')
def status_badge(obj, field='status'):
    """Render status badge component"""
    return {
        'status': getattr(obj, field),
        'display': obj.get_status_display() if hasattr(obj, 'get_status_display') else getattr(obj, field)
    }
```

### Usage in Templates

```html
{% load ships_tags %}

<!-- Status badge -->
<span class="badge bg-{{ contract.status|status_color }}">
    {{ contract.get_status_display }}
</span>

<!-- Using inclusion tag -->
{% status_badge contract %}

<!-- Vessel status -->
<span class="badge bg-{{ vessel.status|vessel_status_color }}">
    {{ vessel.get_status_display }}
</span>
```

## Responsive Design

### Mobile Optimization

```css
/* Mobile-first responsive design */
@media (max-width: 768px) {
    .sidebar {
        transform: translateX(-100%);
        transition: transform 0.3s ease;
    }
    
    .sidebar.show {
        transform: translateX(0);
    }
    
    .table-responsive {
        font-size: 0.875rem;
    }
    
    .btn-group-vertical {
        width: 100%;
    }
    
    .card {
        margin-bottom: 1rem;
    }
}

@media (max-width: 576px) {
    .container {
        padding-left: 10px;
        padding-right: 10px;
    }
    
    .btn-group .btn {
        padding: 0.25rem 0.5rem;
        font-size: 0.875rem;
    }
}
```

### Touch-Friendly Elements

```css
/* Larger touch targets */
@media (max-width: 768px) {
    .btn {
        min-height: 44px;
        min-width: 44px;
    }
    
    .nav-link {
        padding: 1rem;
    }
    
    .dropdown-item {
        padding: 0.75rem 1rem;
    }
}
```

## Performance Optimization

### Lazy Loading

```javascript
// Lazy load images
const images = document.querySelectorAll('img[data-src]');
const imageObserver = new IntersectionObserver((entries, observer) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            const img = entry.target;
            img.src = img.dataset.src;
            img.classList.remove('lazy');
            imageObserver.unobserve(img);
        }
    });
});

images.forEach(img => imageObserver.observe(img));
```

### Caching Strategies

```html
<!-- Template fragment caching -->
{% load cache %}

{% cache 300 vessel_list user.id %}
    <!-- Vessel list content -->
{% endcache %}

<!-- Static file versioning -->
{% load static %}
<link rel="stylesheet" href="{% static 'css/styles.css' %}?v={{ STATIC_VERSION }}">
```

This documentation provides a comprehensive overview of the frontend components and templates used in the Ships Management System. It includes examples of common UI patterns, JavaScript functionality, and responsive design considerations.