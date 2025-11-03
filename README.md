# API Testing Framework with Bruno

Automated API testing framework using Bruno for comprehensive API validation.

## Setup

1. Install Bruno CLI:
```bash
npm install -g @usebruno/cli
```

2. Clone this repository:
```bash
git clone https://github.com/YOUR-USERNAME/api-testing-framework.git
cd api-testing-framework
```

3. Configure environment variables in `bruno-collections/environments/`

## Running Tests
```bash
# Run all tests in dev environment
bru run bruno-collections --env dev

# Run specific folder
bru run bruno-collections/users --env dev
```

## Project Structure
api-testing-framework/
├── bruno-collections/      # Bruno test collections
│   ├── environments/       # Environment configurations
│   ├── auth/              # Authentication tests
│   ├── users/             # User API tests
│   └── common/            # Common tests (health checks)
├── scripts/               # Reusable scripts
├── test-data/             # Test data files
└── reports/               # Test reports output

## Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request
