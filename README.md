# BNA - National Agricultural Bank Website

A modern, responsive website for the National Agricultural Bank (BNA) built with React, TypeScript, and Tailwind CSS.

## Features

### 🏦 Banking Features
- **User Authentication**: Secure login and signup system
- **Role-based Access**: Separate interfaces for admin and regular users
- **User Dashboard**: Account overview, transactions, loans, and documents
- **Admin Dashboard**: User management, loan applications, analytics
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile

### 🎨 Design & UX
- **Modern UI**: Clean, professional design with Tailwind CSS
- **Interactive Components**: Smooth animations and transitions
- **Accessibility**: WCAG compliant design
- **Mobile-First**: Optimized for all screen sizes

### 🔧 Technical Features
- **React 18**: Latest React features and hooks
- **TypeScript**: Type-safe development
- **React Router**: Client-side routing
- **Tailwind CSS**: Utility-first CSS framework
- **Lucide Icons**: Beautiful, customizable icons

## Pages & Components

### Public Pages
- **Home**: Landing page with hero section and features
- **Services**: Detailed information about banking services
- **About**: Company history, mission, and values
- **Contact**: Contact form and information

### Authentication
- **Login**: User authentication with demo credentials
- **Signup**: New user registration

### User Dashboard
- **Overview**: Account balance, recent transactions
- **Transactions**: Complete transaction history
- **Loans**: Active loan information
- **Documents**: Account statements and documents

### Admin Dashboard
- **Overview**: System statistics and recent activity
- **Users**: User management and status
- **Loans**: Loan application management
- **Analytics**: System analytics and charts

## Demo Credentials

### Admin Access
- **Email**: admin@bna.com
- **Password**: admin123

### User Access
- **Email**: user@bna.com
- **Password**: user123

## Getting Started

### Prerequisites
- Node.js (version 16 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd bna-website
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Open your browser**
   Navigate to `http://localhost:3000`

### Available Scripts

- `npm start` - Runs the app in development mode
- `npm build` - Builds the app for production
- `npm test` - Launches the test runner
- `npm eject` - Ejects from Create React App (not recommended)

## Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── Navbar.tsx     # Navigation component
│   └── Footer.tsx     # Footer component
├── pages/             # Page components
│   ├── Home.tsx       # Landing page
│   ├── Login.tsx      # Login page
│   ├── Signup.tsx     # Registration page
│   ├── UserDashboard.tsx    # User dashboard
│   ├── AdminDashboard.tsx   # Admin dashboard
│   ├── Services.tsx   # Services page
│   ├── About.tsx      # About page
│   └── Contact.tsx    # Contact page
├── App.tsx            # Main app component
├── index.tsx          # App entry point
└── index.css          # Global styles
```

## Technologies Used

- **React 18**: UI library
- **TypeScript**: Type safety
- **React Router**: Navigation
- **Tailwind CSS**: Styling
- **Lucide React**: Icons
- **Create React App**: Build tool

## Customization

### Colors
The primary color scheme can be customized in `tailwind.config.js`:

```javascript
colors: {
  primary: {
    50: '#f0f9ff',
    100: '#e0f2fe',
    // ... more shades
  }
}
```

### Styling
Global styles and component classes are defined in `src/index.css` using Tailwind's `@layer` directive.

## Deployment

### Build for Production
```bash
npm run build
```

### Deploy to Netlify
1. Build the project: `npm run build`
2. Upload the `build` folder to Netlify
3. Configure environment variables if needed

### Deploy to Vercel
1. Connect your GitHub repository to Vercel
2. Vercel will automatically detect and deploy the React app

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Commit your changes: `git commit -m 'Add feature'`
4. Push to the branch: `git push origin feature-name`
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support or questions, please contact:
- Email: support@bna-bank.com
- Phone: +1 234 567 8900

---

**BNA - National Agricultural Bank**  
*Your trusted partner in agricultural banking* 