# Project Coding Standards

## General Rules

- Use TypeScript strict mode for all files
- Follow ESLint recommended configuration
- Use Prettier with default settings
- All functions must have JSDoc comments
- Maximum line length: 100 characters

## API Conventions

- Use RESTful naming conventions
- All endpoints must validate input with Zod schemas
- Return consistent error response format
- Use HTTP status codes correctly

## Security Guidelines

- Always sanitize user input
- Use parameterized queries for database access
- Enable CORS only for known origins
- Use HTTPS for all external API calls

## Testing

- Minimum 80% code coverage
- Use vitest for unit tests
- Use playwright for e2e tests
- Mock external dependencies in unit tests

---

*Last updated: March 2026*
