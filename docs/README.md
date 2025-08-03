# Ships Management System - Documentation

Welcome to the comprehensive documentation for the Ships Management System. This documentation suite provides detailed information about all public APIs, functions, components, and deployment procedures.

## 📚 Documentation Overview

This documentation covers every aspect of the Ships Management System, from basic setup to advanced deployment scenarios. Whether you're a developer integrating with the API, a system administrator deploying the application, or a frontend developer working with the UI components, you'll find the information you need here.

## 📖 Documentation Structure

### 🚀 [Quick Start Guide](QUICK_START_GUIDE.md)
**Perfect for: New developers and quick implementation**

Get up and running quickly with the Ships Management System. This guide provides:
- Installation and setup instructions
- Common use cases with code examples
- Basic API usage patterns
- Form handling examples
- Permission checking
- Testing guidance

### 📋 [Complete API Documentation](API_DOCUMENTATION.md)
**Perfect for: Developers integrating with the system**

Comprehensive reference for all APIs, models, and functions:
- **Data Models**: All 15+ models with field descriptions, methods, and relationships
- **API Endpoints**: 50+ endpoints with request/response formats
- **Forms**: All form classes with validation rules
- **Utility Functions**: Complete utility library documentation
- **Authentication & Permissions**: Role-based access control system
- **Usage Examples**: Real-world implementation examples
- **Error Handling**: Standardized error responses

### 🎨 [Frontend Components Documentation](FRONTEND_COMPONENTS.md)
**Perfect for: Frontend developers and UI/UX designers**

Complete frontend development guide covering:
- **Template Structure**: Base templates and layout patterns
- **UI Components**: Navigation, forms, data tables, status indicators
- **JavaScript Components**: AJAX handling, real-time notifications, data tables
- **CSS Customizations**: Responsive design and styling patterns
- **Template Tags**: Custom Django template tags and filters
- **Performance Optimization**: Caching, lazy loading, and optimization techniques

### 🚀 [Deployment Guide](DEPLOYMENT_GUIDE.md)
**Perfect for: System administrators and DevOps engineers**

Production-ready deployment instructions:
- **System Requirements**: Hardware and software specifications
- **Server Setup**: PostgreSQL, Redis, Nginx configuration
- **Security Hardening**: SSL, firewall, Fail2Ban setup
- **Monitoring & Logging**: Health checks, log rotation, system monitoring
- **Backup Strategy**: Automated backups and restoration procedures
- **Performance Optimization**: Database tuning and caching strategies
- **Troubleshooting**: Common issues and solutions

## 🏗️ System Architecture

### Core Components

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   ShipOps App   │    │  ShipsAuth App  │    │  Frontend UI    │
├─────────────────┤    ├─────────────────┤    ├─────────────────┤
│ • Contracts     │    │ • Users         │    │ • Bootstrap 5   │
│ • Invoices      │    │ • Roles         │    │ • Responsive    │
│ • Vessels       │    │ • Permissions   │    │ • Interactive   │
│ • Documents     │    │ • Profiles      │    │ • Real-time     │
│ • Maintenance   │    │ • Groups        │    │ • Mobile-ready  │
│ • Notifications │    │ • Authentication│    │ • Accessible    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
            ┌─────────────────────────────────────┐
            │           Django Backend            │
            ├─────────────────────────────────────┤
            │ • RESTful APIs                      │
            │ • Role-based Access Control         │
            │ • Automated Notifications           │
            │ • Audit Logging                     │
            │ • Multi-currency Support            │
            │ • Document Management               │
            └─────────────────────────────────────┘
                                 │
      ┌──────────────┬───────────┼───────────┬──────────────┐
      │              │           │           │              │
┌───────────┐ ┌─────────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────┐
│PostgreSQL │ │    Redis    │ │  Nginx  │ │Gunicorn │ │ File Storage│
│Database   │ │   Cache     │ │Webserver│ │App Server│ │   System    │
└───────────┘ └─────────────┘ └─────────┘ └─────────┘ └─────────────┘
```

### Key Features

- **🔒 Security**: Role-based permissions, secure authentication, audit logging
- **📊 Multi-currency**: USD/AED support with automatic conversion
- **🔔 Notifications**: Real-time alerts and deadline monitoring
- **📱 Responsive**: Mobile-friendly UI with modern design
- **⚡ Performance**: Redis caching, optimized queries, efficient pagination
- **🌐 Internationalization**: Arabic/English bilingual support
- **📈 Analytics**: Comprehensive reporting and dashboard views
- **🔧 Maintenance**: Vessel tracking, document management, maintenance scheduling

## 🛠️ Technologies Used

### Backend
- **Django 4.x**: Web framework
- **PostgreSQL**: Primary database
- **Redis**: Caching and sessions
- **Gunicorn**: WSGI application server
- **Celery**: Background task processing (if applicable)

### Frontend
- **Bootstrap 5**: CSS framework
- **jQuery**: JavaScript library
- **FontAwesome**: Icons
- **DataTables**: Enhanced table functionality
- **Chart.js**: Data visualization (if applicable)

### Infrastructure
- **Nginx**: Web server and reverse proxy
- **Supervisor**: Process management
- **Let's Encrypt**: SSL certificates
- **Ubuntu/CentOS**: Linux distribution

## 📊 Data Models Overview

### ShipOps Models
- **Contract**: Ship reservation contracts with comprehensive tracking
- **Invoice**: Financial invoices with multi-currency support
- **Vessel**: Ship information and specifications
- **VesselDocument**: Document management for vessels
- **VesselMaintenance**: Maintenance scheduling and records
- **Contact**: Bilingual contact information
- **Notification**: User notification system
- **UserAction**: Audit trail for user actions

### ShipsAuth Models
- **SystemPages**: Navigation and permission structure
- **Occupation**: User roles and authority levels
- **Permission**: Page access permissions
- **Profile**: Extended user profile information
- **UserRole**: Workflow-based user roles
- **UserProfile**: Role-based user profiles
- **UserPermissions**: Fine-grained permission system

## 🔗 API Endpoints Summary

### Contract Management
- `GET /contract/` - List contracts
- `POST /contract/new/` - Create contract
- `GET /contract/<id>/` - View contract details
- `PUT /contract/edit/<id>/` - Update contract
- `DELETE /contract/delete/<id>/` - Delete contract

### Invoice Management
- `GET /invoice/` - List invoices
- `POST /invoice/new/` - Create invoice
- `GET /invoice/<id>/` - View invoice details
- `PUT /invoice/edit/<id>/` - Update invoice
- `GET /invoice/<id>/report/` - Generate invoice report

### Vessel Management
- `GET /vessel/` - List vessels
- `POST /vessel/new/` - Create vessel
- `GET /vessel/<id>/` - View vessel details
- `PUT /vessel/edit/<id>/` - Update vessel

### User Management
- `GET /auth/users/` - List users
- `POST /auth/users/<id>/edit/` - Update user
- `GET /auth/permissions/<id>/` - Get user permissions
- `POST /auth/permissions/<id>/update/` - Update permissions

## 🔧 Utility Functions

### Notification System
- `create_notification()` - Create single notification
- `create_notification_for_users()` - Bulk user notifications
- `create_notification_for_group()` - Group notifications
- `check_approaching_deadlines()` - Automated deadline checks
- `get_user_notifications()` - Retrieve user notifications
- `mark_all_as_read()` - Mark notifications as read

## 🎯 Getting Started

1. **For Developers**: Start with the [Quick Start Guide](QUICK_START_GUIDE.md)
2. **For API Integration**: Review the [API Documentation](API_DOCUMENTATION.md)
3. **For Frontend Work**: Check the [Frontend Components Guide](FRONTEND_COMPONENTS.md)
4. **For Deployment**: Follow the [Deployment Guide](DEPLOYMENT_GUIDE.md)

## 📝 Code Examples

### Creating a Contract
```python
from ShipOps.models import Contract

contract = Contract.objects.create(
    charterer="ABC Shipping Co.",
    vessel="MV Ocean Star",
    cargo="Crude Oil",
    status="draft",
    created_by=user
)
```

### Permission Checking
```python
if user.permissions.can_edit_contracts:
    # Allow contract editing
    pass
```

### Creating Notifications
```python
from ShipOps.utils import create_notification

create_notification(
    user=user,
    title="Contract Expiring",
    message="Contract expires in 7 days",
    notification_type="deadline",
    send_email=True
)
```

## 🔍 Search and Navigation

### Finding Information Quickly

- **Models**: Search for "Model" in API Documentation
- **Endpoints**: Look for specific HTTP methods (GET, POST, PUT, DELETE)
- **Forms**: Find form classes in the Forms section
- **Utilities**: Check the Utility Functions section
- **Frontend**: Look for component names or UI patterns
- **Deployment**: Search for service names (nginx, postgresql, etc.)

### Cross-References

All documentation files are interconnected with links and references to help you navigate between related topics efficiently.

## 🤝 Contributing

When contributing to the system:

1. Follow the patterns established in this documentation
2. Update relevant documentation when adding new features
3. Include examples and usage instructions
4. Test all code examples before submitting
5. Maintain consistent formatting and style

## 📞 Support

For questions about the system:

1. Check the appropriate documentation section first
2. Look for similar examples in the usage sections
3. Review the troubleshooting guides in the deployment documentation
4. Refer to the error handling sections for common issues

---

**Last Updated**: January 2024  
**Documentation Version**: 1.0  
**System Version**: Compatible with Ships Management System v1.x