# 💰 Expensync - Personal Finance Management App

A modern, full-stack personal finance management application built with React and Node.js. Track expenses, manage budgets, monitor debts, and visualize your financial data with beautiful charts and animations.

![Expensync Logo](public/animations/logo4.png)

## ✨ Features

### 📊 **Dashboard & Analytics**
- Real-time expense tracking and categorization
- Interactive charts and data visualization
- Net worth calculation and overview
- Monthly/yearly financial summaries

### 💳 **Transaction Management**
- Add, edit, and delete transactions
- Categorize expenses (Food, Transport, Entertainment, etc.)
- Search and filter transactions
- Transaction reminders and notifications

### 🎯 **Budget Management**
- Set monthly budget goals
- Category-wise budget tracking
- Budget progress indicators
- Overspending alerts

### 💸 **Debt Management**
- Track multiple debts and loans
- Debt payoff strategies
- Interest calculations
- Debt-free timeline visualization

### 🔐 **Authentication & Security**
- Secure user authentication with JWT
- Password hashing with bcrypt
- Rate limiting for API protection
- CORS configuration for security

## 🛠️ Technology Stack

### **Frontend**
- **React 18** - Modern UI library
- **Vite** - Fast build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **Framer Motion** - Smooth animations
- **Chart.js** - Data visualization
- **React Router DOM** - Client-side routing
- **Axios** - HTTP client
- **React Toastify** - Notifications
- **Lottie React** - Animated graphics
- **Lucide React** - Beautiful icons

### **Backend**
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **JWT** - JSON Web Tokens for authentication
- **bcryptjs** - Password hashing
- **CORS** - Cross-origin resource sharing
- **dotenv** - Environment variable management

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/erantianantha/expensesync.git
   cd Expensync
   ```

2. **Install server dependencies**
   ```bash
   cd server
   npm install
   ```

3. **Install client dependencies**
   ```bash
   cd ../client
   npm install
   ```

4. **Set up environment variables**
   
   Create a `.env` file in the `server` directory:
   ```env
   MONGO_URI=mongodb://localhost:27017/expensync
   JWT_SECRET=your_jwt_secret_key_here
   PORT=5001
   ```

   For MongoDB Atlas, use:
   ```env
   MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/expensync
   ```

5. **Start MongoDB**
   
   **Local MongoDB:**
   ```bash
   # Install MongoDB locally or use Docker
   docker run -d -p 27017:27017 --name mongodb mongo:latest
   ```

   **MongoDB Atlas:**
   - Create a free account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
   - Create a new cluster
   - Get your connection string

### Running the Application

1. **Start the backend server**
   ```bash
   cd server
   npm start
   # Server runs on http://localhost:5001
   ```

2. **Start the frontend development server**
   ```bash
   cd client
   npm run dev
   # Frontend runs on http://localhost:5173
   ```

3. **Open your browser**
   Navigate to `http://localhost:5173` to view the application.

## 📁 Project Structure

```
Expensync/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── pages/         # Page components
│   │   ├── context/       # React context providers
│   │   ├── api/           # API configuration
│   │   └── utils/         # Utility functions
│   ├── public/            # Static assets
│   └── package.json
├── server/                # Node.js backend
│   ├── controllers/       # Route controllers
│   ├── models/           # Database models
│   ├── routes/           # API routes
│   ├── middleware/       # Custom middleware
│   └── package.json
└── README.md
```

## 🔧 API Endpoints

### Authentication
- `POST /api/v1/auth/register` - User registration
- `POST /api/v1/auth/login` - User login
- `GET /api/v1/auth/profile` - Get user profile

### Transactions
- `GET /api/v1/transactions` - Get all transactions
- `POST /api/v1/transactions` - Create transaction
- `PUT /api/v1/transactions/:id` - Update transaction
- `DELETE /api/v1/transactions/:id` - Delete transaction

### Budgets
- `GET /api/v1/budgets` - Get budget data
- `POST /api/v1/budgets` - Create budget
- `PUT /api/v1/budgets/:id` - Update budget

### Debts
- `GET /api/v1/debts` - Get debt information
- `POST /api/v1/debts` - Add new debt
- `PUT /api/v1/debts/:id` - Update debt

## 🎨 UI Components

- **Dashboard** - Main overview with charts and stats
- **Transactions** - Transaction list and management
- **Budget** - Budget tracking and goals
- **Charts** - Data visualization
- **AddTransaction** - Transaction creation form
- **DebtOverview** - Debt management interface
- **NetWorthCard** - Net worth display
- **Loader** - Loading states
- **Navbar** - Navigation component

## 🔒 Security Features

- JWT-based authentication
- Password hashing with bcrypt
- Rate limiting on API endpoints
- CORS configuration
- Input validation and sanitization

## 📱 Responsive Design

The application is fully responsive and works seamlessly on:
- Desktop computers
- Tablets
- Mobile phones

## 🚀 Deployment

### Frontend (Vercel/Netlify)
```bash
cd client
npm run build
# Deploy the build folder
```

### Backend (Heroku/Railway)
```bash
cd server
# Add Procfile for Heroku
echo "web: node index.js" > Procfile
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- React team for the amazing framework
- MongoDB for the database solution
- Chart.js for beautiful data visualization
- Tailwind CSS for the utility-first CSS framework
- All open-source contributors

## 📞 Support

If you have any questions or need help, please open an issue in the repository.

---

**Made with ❤️ for better financial management**
