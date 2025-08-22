# Template Development Guidelines

This document provides comprehensive guidelines for creating high-quality templates that work well with AI coding assistants and follow modern development practices.

## 📋 Template Checklist

Before submitting a template, ensure it meets these requirements:

### ✅ Structure and Organization

- [ ] Clear directory structure that follows logical patterns
- [ ] Descriptive file and folder names
- [ ] Separation of concerns (config, source, tests, docs)
- [ ] Consistent naming conventions throughout
- [ ] No deeply nested directory structures (max 4-5 levels)

### ✅ Documentation

- [ ] Comprehensive README.md with:
  - [ ] Clear description and use case
  - [ ] Prerequisites and dependencies
  - [ ] Step-by-step setup instructions
  - [ ] Usage examples
  - [ ] Troubleshooting section
  - [ ] Contributing guidelines
- [ ] Inline code documentation
- [ ] Architecture overview (for complex templates)
- [ ] API documentation (if applicable)

### ✅ Security

- [ ] No hardcoded secrets or credentials
- [ ] Environment variables for sensitive configuration
- [ ] Proper input validation and sanitization
- [ ] Security best practices documented
- [ ] Dependency vulnerability scanning setup

### ✅ Configuration

- [ ] Environment-specific configuration files
- [ ] Clear parameter definitions
- [ ] Default values provided where appropriate
- [ ] Configuration validation
- [ ] Documentation for all configuration options

### ✅ Testing

- [ ] Unit tests for core functionality
- [ ] Integration tests for component interactions
- [ ] Test configuration and setup documented
- [ ] Continuous integration pipeline included
- [ ] Test data and fixtures properly organized

### ✅ AI-Friendly Features

- [ ] Clear function and variable names
- [ ] Comprehensive comments explaining business logic
- [ ] Type definitions (for typed languages)
- [ ] Examples and usage patterns documented
- [ ] Modular, single-responsibility components

## 🏗️ Template Structure Standards

### Recommended Directory Structure

```text
template-name/
├── README.md                 # Main documentation
├── .gitignore               # Version control exclusions
├── .env.example             # Environment variable template
├── LICENSE                  # License information
├── CHANGELOG.md             # Version history
├── src/                     # Source code
│   ├── main/               # Main application code
│   ├── utils/              # Utility functions
│   └── types/              # Type definitions
├── tests/                   # Test files
│   ├── unit/               # Unit tests
│   ├── integration/        # Integration tests
│   └── fixtures/           # Test data
├── docs/                    # Additional documentation
│   ├── ARCHITECTURE.md     # System architecture
│   ├── API.md              # API documentation
│   └── DEPLOYMENT.md       # Deployment guide
├── config/                  # Configuration files
│   ├── development.json    # Dev environment config
│   ├── production.json     # Prod environment config
│   └── test.json           # Test environment config
├── scripts/                 # Automation scripts
│   ├── setup.sh            # Initial setup
│   ├── build.sh            # Build script
│   └── deploy.sh           # Deployment script
└── examples/               # Usage examples
    ├── basic/              # Basic usage example
    └── advanced/           # Advanced usage example
```

### Language-Specific Additions

#### Node.js/TypeScript Templates

```text
├── package.json             # Dependencies and scripts
├── tsconfig.json           # TypeScript configuration
├── jest.config.js          # Test configuration
├── .eslintrc.js            # Linting rules
├── .prettierrc             # Code formatting
└── nodemon.json            # Development server config
```

#### Python Templates

```text
├── requirements.txt         # Dependencies
├── pyproject.toml          # Project configuration
├── setup.py                # Package setup
├── pytest.ini             # Test configuration
├── .python-version         # Python version
└── Pipfile                 # Pipenv configuration
```

#### Infrastructure Templates

```text
├── main.tf                 # Main Terraform configuration
├── variables.tf            # Input variables
├── outputs.tf              # Output values
├── versions.tf             # Provider versions
├── terraform.tfvars.example # Variable values example
└── modules/                # Reusable modules
```

## 📝 Documentation Standards

### README Template

```markdown
# Template Name

Brief description of what this template does and its primary use case.

## 🚀 Quick Start

Provide a simple, copy-paste example that gets users started immediately.

## 📋 Prerequisites

List all requirements:
- Software dependencies
- Account requirements
- Minimum versions
- Hardware requirements

## 🛠️ Installation

Step-by-step installation instructions:

1. Clone the repository
2. Install dependencies
3. Configure environment
4. Run initial setup

## ⚙️ Configuration

Explain configuration options:
- Environment variables
- Configuration files
- Runtime parameters

## 📖 Usage

Provide usage examples:
- Basic usage
- Advanced features
- Common scenarios

## 🏗️ Architecture

High-level architecture overview (for complex templates)

## 🧪 Testing

How to run tests:
- Unit tests
- Integration tests
- End-to-end tests

## 🚀 Deployment

Deployment instructions for different environments

## 🔧 Troubleshooting

Common issues and solutions

## 🤝 Contributing

How to contribute to the template

## 📄 License

License information
```

### Code Documentation Standards

#### Function Documentation

```typescript
/**
 * Calculates the total cost including tax for a given item
 * 
 * @param price - The base price of the item (must be positive)
 * @param taxRate - The tax rate as a decimal (e.g., 0.08 for 8%)
 * @param discountPercent - Optional discount percentage (0-100)
 * @returns The total cost including tax after discount
 * 
 * @throws {Error} When price is negative or tax rate is invalid
 * 
 * @example
 * ```typescript
 * const total = calculateTotalCost(100, 0.08, 10);
 * console.log(total); // 97.2 (100 - 10% discount + 8% tax)
 * ```
 */
function calculateTotalCost(
  price: number,
  taxRate: number,
  discountPercent: number = 0
): number {
  // Implementation
}
```

#### Class Documentation

```typescript
/**
 * Service for handling user authentication and authorization
 * 
 * Provides methods for login, logout, token validation, and user session management.
 * Integrates with external identity providers and maintains security best practices.
 * 
 * @example
 * ```typescript
 * const authService = new AuthenticationService({
 *   provider: 'azure-ad',
 *   clientId: 'your-client-id'
 * });
 * 
 * const user = await authService.login(credentials);
 * ```
 */
class AuthenticationService {
  // Implementation
}
```

## 🔒 Security Guidelines

### Environment Variables

Always use environment variables for sensitive data:

```typescript
// ❌ Bad - hardcoded secrets
const apiKey = "sk-1234567890abcdef";

// ✅ Good - environment variables
const apiKey = process.env.API_KEY;
if (!apiKey) {
  throw new Error('API_KEY environment variable is required');
}
```

### Input Validation

Validate all user inputs:

```typescript
import { z } from 'zod';

const userSchema = z.object({
  email: z.string().email(),
  age: z.number().min(0).max(120),
  name: z.string().min(1).max(100)
});

function createUser(userData: unknown) {
  const validatedData = userSchema.parse(userData);
  // Safe to use validatedData
}
```

### Secrets Management

Provide clear guidance on secrets management:

```markdown
## 🔐 Secrets Management

This template requires the following environment variables:

- `API_KEY` - Your service API key
- `DATABASE_URL` - Database connection string
- `JWT_SECRET` - Secret for JWT token signing

### Local Development

1. Copy `.env.example` to `.env`
2. Fill in your local values
3. Never commit `.env` to version control

### Production

Use your platform's secrets management:
- Azure: Key Vault
- AWS: Systems Manager Parameter Store
- Kubernetes: Secrets
```

## ⚡ Performance Best Practices

### Code Optimization

- Use appropriate data structures
- Implement proper caching strategies
- Optimize database queries
- Handle errors gracefully
- Implement proper logging

### Resource Management

- Clean up resources properly
- Use connection pooling
- Implement proper timeout handling
- Monitor resource usage
- Plan for scalability

## 🧪 Testing Standards

### Test Structure

```text
tests/
├── unit/
│   ├── services/
│   ├── utils/
│   └── components/
├── integration/
│   ├── api/
│   └── database/
├── e2e/
│   ├── user-flows/
│   └── critical-paths/
└── fixtures/
    ├── data/
    └── mocks/
```

### Test Naming Conventions

```typescript
describe('UserService', () => {
  describe('createUser', () => {
    it('should create user with valid data', () => {});
    it('should throw error when email is invalid', () => {});
    it('should hash password before saving', () => {});
  });
});
```

## 🔄 Continuous Integration

Include CI/CD configuration:

```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install dependencies
        run: npm ci
      - name: Run linting
        run: npm run lint
      - name: Run tests
        run: npm run test:coverage
      - name: Security audit
        run: npm audit
```

## 📊 Quality Metrics

Track and maintain quality metrics:

- Code coverage > 80%
- No high-severity security vulnerabilities
- Linting compliance
- Documentation coverage
- Performance benchmarks

## 🚀 Deployment Considerations

### Environment Parity

Ensure consistency across environments:
- Use containerization (Docker)
- Infrastructure as Code
- Environment-specific configurations
- Automated deployments

### Monitoring and Observability

Include monitoring setup:
- Application logging
- Performance metrics
- Error tracking
- Health checks
- Alerting configuration

Remember: A good template should make it easy for developers to get started while following best practices and being maintainable in the long term.
