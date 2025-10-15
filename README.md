# 💰 Expense Tracker App

A modern, feature-rich React-based expense tracking application that helps you manage your daily expenses, categorize spending, and stay within budget.

![Expense Tracker](https://img.shields.io/badge/React-18.x-blue) ![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue) ![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-3.x-blue)

## ✨ Features

### Core Features
- **Add & Edit Expenses**: Easily log expenses with description, amount, category, and date
- **Categorization**: Organize expenses into 9 predefined categories (Food, Transportation, Housing, Entertainment, Shopping, Utilities, Healthcare, Education, Other)
- **Expense List**: View all expenses in a clean, sortable table format
- **Edit & Delete**: Modify or remove expenses with intuitive controls
- **Responsive Design**: Fully responsive UI that works seamlessly on mobile and desktop devices

### Advanced Features
- **Date Range Filtering**: Filter expenses by custom date ranges
- **Category Filtering**: View expenses by specific categories with interactive chart selection
- **Visual Analytics**: Interactive bar charts showing spending breakdown by category
- **Summary Dashboard**: Real-time statistics including total spending, number of categories, and transaction count
- **Monthly Budget Tracking**: Set a monthly budget and get alerts when exceeded
- **Budget Alerts**: Visual warnings when spending exceeds your monthly budget
- **LocalStorage Persistence**: All data is automatically saved to browser storage
- **Progress Bars**: Visual representation of spending across categories

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. **Clone or navigate to the project directory**:
```bash
cd expense-tracker
```

2. **Install dependencies**:
```bash
npm install
```

3. **Start the development server**:
```bash
npm start
```

4. **Open your browser** and navigate to [http://localhost:3000](http://localhost:3000)

## 📦 Tech Stack

- **React 18** - UI framework
- **TypeScript** - Type safety and better developer experience
- **Tailwind CSS** - Utility-first CSS framework for styling
- **Recharts** - Charting library for data visualization
- **date-fns** - Modern JavaScript date utility library
- **Heroicons** - Beautiful hand-crafted SVG icons
- **LocalStorage API** - Client-side data persistence

## 🎯 Usage Guide

### Adding an Expense
1. Fill in the expense form on the left side
2. Enter description, amount, category, and date
3. Click "Add Expense" button
4. The expense will appear in the list and update all charts

### Editing an Expense
1. Click the pencil icon next to any expense in the list
2. The form will populate with the expense data
3. Make your changes and click "Update Expense"

### Deleting an Expense
1. Click the trash icon next to any expense
2. Confirm the deletion in the popup dialog

### Filtering Expenses
1. Use the date range picker to filter by date
2. Click on any bar in the chart to filter by category
3. Click "Reset Filters" to clear all filters

### Setting a Budget
1. Click "Set Monthly Budget" in the header
2. Enter your desired monthly budget
3. The app will track your spending against this budget
4. You'll receive alerts if you exceed your budget

## 📁 Project Structure

```
expense-tracker/
├── src/
│   ├── components/
│   │   ├── ExpenseForm.tsx      # Form for adding/editing expenses
│   │   ├── ExpenseList.tsx      # Table view of all expenses
│   │   └── Summary.tsx          # Charts and statistics
│   ├── types/
│   │   └── expense.ts           # TypeScript interfaces and types
│   ├── utils/
│   │   └── storage.ts           # LocalStorage utilities
│   ├── App.tsx                  # Main application component
│   ├── index.css                # Global styles with Tailwind
│   └── index.tsx                # Application entry point
├── public/
├── package.json
├── tailwind.config.js           # Tailwind configuration
├── postcss.config.js            # PostCSS configuration
└── tsconfig.json                # TypeScript configuration
```

## 🎨 Features in Detail

### Data Persistence
All expenses and budget settings are automatically saved to your browser's localStorage. Your data persists across sessions, so you never lose your expense history.

### Interactive Charts
- **Bar Chart**: Visual representation of spending by category
- **Click to Filter**: Click on any category bar to filter the expense list
- **Color-Coded**: Each category has a unique color for easy identification
- **Responsive**: Charts adapt to different screen sizes

### Budget Management
- Set a monthly budget limit
- Real-time tracking of spending vs. budget
- Visual alerts when budget is exceeded
- Percentage indicator showing budget utilization

### Responsive Design
- Mobile-first approach
- Adaptive layouts for tablets and desktops
- Touch-friendly controls
- Optimized for all screen sizes

## 🔧 Available Scripts

### `npm start`
Runs the app in development mode at [http://localhost:3000](http://localhost:3000)

### `npm test`
Launches the test runner in interactive watch mode

### `npm run build`
Builds the app for production to the `build` folder

### `npm run eject`
**Note: This is a one-way operation!** Ejects from Create React App for full configuration control

## 🌟 Future Enhancements

Potential features for future versions:
- Export data to CSV/PDF
- Multiple budget categories
- Recurring expenses
- Income tracking
- Multi-currency support
- Dark mode
- Cloud sync across devices
- Receipt photo uploads
- Expense tags and notes
- Custom categories

## 📝 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 👨‍💻 Author

Built with ❤️ using React and TypeScript

---

**Happy Expense Tracking! 💰📊**
