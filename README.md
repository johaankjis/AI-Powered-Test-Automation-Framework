# AI-Powered Test Automation Framework

A modern, enterprise-grade QA analytics dashboard that combines AI-powered test automation with real-time monitoring and model evaluation metrics. Built with Next.js 15, TypeScript, and Tailwind CSS.

## 🚀 Features

### Real-Time Analytics Dashboard
- **QA Analytics Overview**: Comprehensive dashboard displaying key testing metrics
- **Test Coverage Visualization**: Interactive charts showing coverage across different test categories
- **Model Evaluation Metrics**: AI/LLM performance indicators including accuracy, toxicity rate, and response time
- **Test Execution Trends**: Historical data visualization of pass/fail rates over time
- **CI/CD Pipeline Integration**: Real-time status of deployment pipelines

### Key Metrics Tracked
- **Test Coverage**: Monitor coverage across unit, integration, E2E, and AI feature tests
- **Flake Rate**: Track and reduce test flakiness
- **Model Accuracy**: Evaluate AI model performance
- **Failed Tests**: Real-time tracking of test failures
- **Response Time**: Monitor AI model response times
- **Toxicity & Refusal Rates**: Safety metrics for AI models

### Modern UI Components
- Dark/Light theme support
- Responsive design for all screen sizes
- Built with shadcn/ui components
- Interactive charts using Recharts
- Accessible and performant UI elements

## 🛠️ Technology Stack

### Frontend Framework
- **Next.js 15.2.4**: React-based framework with App Router
- **React 19**: Latest React with Server Components
- **TypeScript 5**: Type-safe development

### UI & Styling
- **Tailwind CSS 4.1.9**: Utility-first CSS framework
- **shadcn/ui**: High-quality component library
- **Radix UI**: Accessible component primitives
- **Lucide React**: Modern icon library

### Data Visualization
- **Recharts**: Composable charting library for React
- **Charts**: Bar charts, line charts, and progress indicators

### Forms & Validation
- **React Hook Form 7.60.0**: Performant form handling
- **Zod 3.25.76**: TypeScript-first schema validation
- **@hookform/resolvers**: Form validation resolvers

### Additional Libraries
- **next-themes**: Theme management
- **date-fns**: Modern date utility library
- **cmdk**: Command menu component
- **sonner**: Toast notifications
- **embla-carousel**: Carousel functionality

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js**: Version 18.x or higher
- **pnpm**: Package manager (recommended) or npm/yarn
- **Git**: For version control

## 🔧 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/johaankjis/AI-Powered-Test-Automation-Framework.git
   cd AI-Powered-Test-Automation-Framework
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   # or
   npm install
   # or
   yarn install
   ```

3. **Run the development server**
   ```bash
   pnpm dev
   # or
   npm run dev
   # or
   yarn dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000) to see the application.

## 🚀 Available Scripts

- **`pnpm dev`**: Start the development server on port 3000
- **`pnpm build`**: Build the production-ready application
- **`pnpm start`**: Start the production server
- **`pnpm lint`**: Run ESLint to check code quality

## 📁 Project Structure

```
AI-Powered-Test-Automation-Framework/
├── app/                          # Next.js App Router
│   ├── layout.tsx               # Root layout with theme provider
│   ├── page.tsx                 # Main dashboard page
│   └── globals.css              # Global styles and Tailwind imports
├── components/                   # React components
│   ├── ui/                      # shadcn/ui components
│   ├── header.tsx               # Application header with theme toggle
│   ├── stats-overview.tsx       # Key metrics overview cards
│   ├── test-coverage-chart.tsx  # Test coverage bar chart
│   ├── model-evaluation-metrics.tsx  # AI model metrics
│   ├── test-trends-chart.tsx    # Historical trends line chart
│   ├── recent-test-runs.tsx     # Recent test execution results
│   ├── ci-pipeline-status.tsx   # CI/CD pipeline status
│   └── theme-provider.tsx       # Theme context provider
├── lib/                         # Utility functions
│   └── utils.ts                 # Helper utilities
├── hooks/                       # Custom React hooks
├── public/                      # Static assets
├── styles/                      # Additional styles
├── next.config.mjs             # Next.js configuration
├── tsconfig.json               # TypeScript configuration
├── components.json             # shadcn/ui configuration
├── package.json                # Project dependencies
└── README.md                   # This file
```

## 🎨 Component Overview

### Dashboard Components

#### Header
Navigation bar with branding, documentation links, settings, and theme toggle.

#### StatsOverview
Displays four key metrics:
- Test Coverage (%)
- Flake Rate (%)
- Model Accuracy (%)
- Failed Tests count

#### TestCoverageChart
Bar chart showing coverage percentages across:
- Unit Tests
- Integration Tests
- E2E Tests
- AI Features
- Regression Tests

#### ModelEvaluationMetrics
Progress bars for AI/LLM metrics:
- Accuracy
- Toxicity Rate
- Refusal Rate
- Response Time

#### TestTrendsChart
Line chart tracking trends over time:
- Passed tests
- Failed tests
- Flaky tests

#### RecentTestRuns
List of recent test executions with:
- Test suite name
- Status (passed/failed)
- Duration
- Test counts

#### CIPipelineStatus
Real-time CI/CD pipeline status showing:
- Branch name
- Commit message
- Pipeline stage
- Status

## 🎯 Use Cases

This framework is ideal for:

1. **QA Teams**: Monitor test automation metrics and identify trends
2. **DevOps Engineers**: Track CI/CD pipeline health and deployment status
3. **AI/ML Teams**: Evaluate model performance and safety metrics
4. **Engineering Managers**: Get high-level overview of testing health
5. **Development Teams**: Identify flaky tests and improve test reliability

## 🔐 Configuration

### Theme Configuration
The application supports dark and light themes. Theme preference is stored in localStorage and can be toggled via the header.

### Chart Customization
Charts can be customized by modifying the data structures in respective component files. All charts use Recharts and support:
- Custom colors via CSS variables
- Responsive sizing
- Interactive tooltips
- Legend customization

### TypeScript Configuration
The project uses strict TypeScript mode. Configuration can be adjusted in `tsconfig.json`.

## 🌐 Deployment

### Vercel (Recommended)
1. Push your code to GitHub
2. Import the repository in Vercel
3. Deploy with zero configuration

### Other Platforms
Build the production application:
```bash
pnpm build
```

Start the production server:
```bash
pnpm start
```

The application will be available on port 3000.

## 🧪 Testing

This project is designed to showcase test automation metrics. To integrate with your actual test framework:

1. Replace mock data in components with real API calls
2. Set up API routes in `app/api/` directory
3. Connect to your test execution platform (e.g., Jenkins, GitHub Actions, TestRail)
4. Update data models to match your test data structure

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines
- Follow the existing code style
- Use TypeScript for type safety
- Write meaningful commit messages
- Test your changes thoroughly
- Update documentation as needed

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/) - The React Framework
- [shadcn/ui](https://ui.shadcn.com/) - Component library
- [Tailwind CSS](https://tailwindcss.com/) - CSS framework
- [Recharts](https://recharts.org/) - Charting library
- [Radix UI](https://www.radix-ui.com/) - Accessible components
- [Lucide](https://lucide.dev/) - Icon library

## 📧 Contact

For questions or support, please open an issue in the GitHub repository.

---

**Built with ❤️ for the QA and Testing Community**
