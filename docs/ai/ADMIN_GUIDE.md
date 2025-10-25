# Admin User Management Guide

This Laravel application includes a comprehensive admin panel for managing users and their roles.

## Features

### User Management
- **View Users**: List all users with their details, roles, and status
- **Create Users**: Add new users with email, password, and role assignments
- **Edit Users**: Update user information and role assignments
- **Delete Users**: Remove users from the system (with protection against self-deletion)
- **Search Users**: Find users by name or email
- **Role Management**: Assign and manage user roles

### Security Features
- **Admin Middleware**: Only users with 'admin' role can access admin functions
- **Self-Protection**: Admins cannot delete their own accounts
- **Role-Based Access**: Different permissions for different user types

## Setup Instructions

### 1. Database Setup
The application uses Spatie Laravel Permission package for role and permission management.

```bash
# Run migrations and seeders
php artisan migrate:fresh --seed
```

This will create:
- Admin role with full permissions
- User role with basic permissions
- Admin user: `admin@example.com` / `password`
- Regular user: `user@example.com` / `password`

### 2. Access Admin Panel
1. Login with admin credentials: `admin@example.com` / `password`
2. Navigate to `/admin/users` to access the user management interface

### 3. Admin Interface
The admin interface provides:
- **User List**: Paginated table showing all users
- **Search**: Real-time search by name or email
- **Create User**: Modal form to add new users
- **Edit User**: Modal form to update user information
- **Delete User**: Confirmation dialog for user deletion
- **Role Assignment**: Checkbox interface for role management

## API Endpoints

### Admin Routes (Protected by admin middleware)
- `GET /admin` - Admin dashboard (redirects to users)
- `GET /admin/users` - List users
- `POST /admin/users` - Create user
- `GET /admin/users/{user}` - Show user
- `GET /admin/users/{user}/edit` - Edit user form
- `PUT /admin/users/{user}` - Update user
- `DELETE /admin/users/{user}` - Delete user

## User Roles

### Admin Role
- Full access to user management
- Can create, read, update, and delete users
- Can assign roles to users
- Cannot delete their own account

### User Role
- Basic user permissions
- No admin access

## Security Considerations

1. **Role Protection**: Only users with 'admin' role can access admin functions
2. **Self-Protection**: Admins cannot delete their own accounts
3. **Password Security**: Passwords are hashed using Laravel's built-in hashing
4. **CSRF Protection**: All forms include CSRF tokens
5. **Input Validation**: All inputs are validated on both frontend and backend

## Customization

### Adding New Roles
1. Create role in database: `Role::create(['name' => 'moderator'])`
2. Create permissions: `Permission::create(['name' => 'moderate content'])`
3. Assign permissions to role: `$role->givePermissionTo('moderate content')`

### Adding New Permissions
1. Create permission: `Permission::create(['name' => 'manage posts'])`
2. Assign to roles as needed
3. Check permissions in middleware or controllers

## Testing

The application includes comprehensive tests for admin functionality:

```bash
# Run admin tests
php artisan test tests/Feature/Admin/UserManagementTest.php

# Run all tests
php artisan test
```

## Troubleshooting

### Common Issues
1. **403 Forbidden**: User doesn't have admin role
2. **Cannot delete user**: Trying to delete own account
3. **Permission denied**: User lacks required permissions

### Debug Steps
1. Check user roles: `$user->roles`
2. Check permissions: `$user->permissions`
3. Verify middleware: Check `AdminMiddleware` is applied
4. Check database: Verify roles and permissions exist

## Development

### Adding New Admin Features
1. Create controller in `app/Http/Controllers/Admin/`
2. Add routes in `routes/admin.php`
3. Apply `admin` middleware
4. Create Vue components in `resources/js/pages/admin/`
5. Add tests in `tests/Feature/Admin/`

### Frontend Development
- Vue.js components with TypeScript
- Inertia.js for SPA-like experience
- Tailwind CSS for styling
- Dark mode support
- Responsive design