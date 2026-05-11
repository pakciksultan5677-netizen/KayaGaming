# KayaGaming NetPlay - Real Gaming Platform

A complete gaming platform with user registration, wallet system, and point management.

## Features

### User System
- **User Registration**: Players and agents can create accounts
- **Admin Access**: System administration with full control
- **Role-Based Access**: Different features for each user type
- **Authentication**: Secure login with email/password

### Wallet System
- **Deposit Requests**: Players can request deposits
- **Withdrawal Requests**: Players can request withdrawals  
- **Balance Management**: Real-time balance updates
- **Transaction History**: Complete audit trail

### Point System
- **Point Earning**: Points from gaming activity
- **Point Redemption**: Convert points to wallet credits
- **Point History**: Track all point transactions
- **Conversion Rate**: 100 points = RM1

### Admin Panel
- User management and statistics
- Transaction monitoring
- Point system oversight
- Performance reports

### Agent Panel
- Player management
- Commission tracking
- Transfer operations
- Performance analytics

### Player Dashboard
- Wallet balance and operations
- Point balance and redemption
- Recent activity tracking
- Quick action buttons

## Getting Started

### Access the Platform
1. Open your browser and go to: `http://localhost:8000`
2. Create an account or login

### Default Admin Account
- **Email**: admin@kayagaming.com
- **Password**: admin123

### Account Types

#### Player Account
- Can register directly
- Start with RM 0 balance and 0 points
- Can deposit, withdraw, and redeem points
- Full gaming access

#### Agent Account  
- Can register directly
- Start with RM 1,000 balance
- Can create and manage players
- Earns commission from player activity
- Gets unique referral code

#### Admin Account
- Default admin account created automatically
- Full system access
- Can manage all users and transactions
- System configuration and reports

## Registration Process

### Player Registration
1. Click "Create Account"
2. Select "Player" as account type
3. Fill in name, email, password
4. Optionally enter agent referral code
5. Account created instantly

### Agent Registration
1. Click "Create Account"  
2. Select "Agent" as account type
3. Fill in name, email, password
4. Account created with RM 1,000 balance
5. Unique referral code generated

## Using the Platform

### For Players
1. **Login** with your credentials
2. **Deposit** funds to your wallet
3. **Play games** to earn points
4. **Redeem points** for wallet credits
5. **Withdraw** winnings

### For Agents
1. **Login** with agent credentials
2. **Create players** under your account
3. **Transfer credits** to your players
4. **Monitor activity** and earnings
5. **Track commission** payments

### For Admins
1. **Login** with admin credentials
2. **Monitor all user activity**
3. **Approve transactions**
4. **Manage user accounts**
5. **View system reports**

## Data Storage

The platform uses browser localStorage for:
- User accounts and profiles
- Transaction records
- Point transactions
- System settings

**Note**: In production, this should be replaced with a proper database.

## Security Features

- Password validation (minimum 6 characters)
- Email uniqueness verification
- Role-based access control
- Session management
- Account suspension capability

## Technical Details

### Frontend
- HTML5, CSS3, Vanilla JavaScript
- Responsive design for mobile/desktop
- Dark luxury theme with gold accents
- Toast notifications and modals

### Data Management
- LocalStorage for demo purposes
- JSON-based data structure
- Real-time updates across panels
- Transaction logging

### User Roles
- **Admin**: Full system access
- **Agent**: Player management and transfers
- **Player**: Gaming and wallet operations

## Browser Support
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Development Notes

### For Production Deployment
1. Replace localStorage with proper database
2. Implement proper password hashing
3. Add email verification
4. Implement proper session management
5. Add security headers and HTTPS
6. Implement proper audit logging

### Customization
- Edit CSS variables for theming
- Modify point conversion rates
- Customize user role permissions
- Add additional game categories

## Support

For issues or questions:
1. Check browser console for errors
2. Verify user credentials
3. Clear browser cache if needed
4. Ensure localStorage is enabled

---

**Built with vanilla JavaScript, HTML5, and CSS3**
